# TiDB Ngram LIKE/ILIKE 索引：替代 PostgreSQL pg_trgm + GIN 的最小交付方案

- 日期：2026-11-24
- 状态：落地设计草案；功能、性能和客户兼容性尚未验收
- 目标架构：经典 TiDB + TiKV + TiFlash，首版以非分离式 TiFlash 部署为验收环境
- 评估基线：TiFlash `feature/release-8.5-fts` @ `00e3eeb3f8d477229d6db6210a3e6c0f79b52a81`；TiDB `release-8.5` @ `e7663f4a00692e7b60a8acd080296fe88e7e50b5`，均于 2026-11-24 核对远端。TiDB 的“v8.5”按维护分支解释，不是 `v8.5.0` 标签。
- Discussion PR / Tracking Issue：尚未创建
- 范围：实现方案、必须补齐的能力、暂不支持项、实施顺序与验收标准；第 12 节补充无排名、无短语 FTS 的增量评估

## 1. 产品定义（Introduction）

客户需求是：**“All they need is a replacement for Postgres’ GIN for like / ilike searches.”** 本方案将其具体化为：

> 为现有 SQL 的 LIKE/ILIKE 提供事务快照一致的 ngram 索引加速。在约定的字符匹配语义和查询范围内，以倒排索引召回候选行，再对原文执行完整谓词。以客户当前 PostgreSQL pg_trgm + GIN 查询的结果、延迟和资源成本作为迁移验收依据。

“替代”针对客户实际使用的 `gin_trgm_ops` 查询，不表示复刻 GIN 的全部 operator class，也不表示全面兼容 PostgreSQL SQL、locale 或全文检索。本文中的“必须”是交付要求，不代表当前代码已经支持。

交付判定分两层：

1. **功能正确：**开启索引与关闭索引的 TiDB 查询，在同一快照上返回完全相同的结果。
2. **迁移可用：**客户真实 SQL 在声明支持的 PG 版本、locale、数据和负载下，结果兼容并达到冻结的性能目标。只通过第一层，不能宣布已替代客户的 PG 用法。

## 2. 背景与设计选择（Motivation）

[既有路线讨论的第二项](https://pingcap.feishu.cn/docx/QIvUduEKfom0tFxILvacAte6nge)指出：经典架构按主键范围组织数据，搜索需要按词项召回；Region/file fanout、重复索引访问和文件重组成本会影响通用 FTS 的收益。将范围收敛到 LIKE/ILIKE 后，可以去掉语言分析、BM25、全局词频统计和相关性 TopK，但这些物理访问成本仍需验证。

本方案把索引放入 TiFlash 普通扫描路径，直接减少候选行、原文解码和 LIKE 计算。原始 SQL 谓词保留；未覆盖索引的数据继续扫描。无需先建立一套独立搜索服务。

PG 的参照实现本身也使用 trigram 提取与候选复核。没有可提取 trigram 时会退化扫描；它对 LIKE 的支持并不等于短词、常见词或所有 pattern 都能高效查询。[pg_trgm 文档](https://www.postgresql.org/docs/18/pgtrgm.html)、[GIN recheck 实现](https://github.com/postgres/postgres/blob/REL_18_STABLE/contrib/pg_trgm/trgm_gin.c)

| 决策 | 首版方案 | 原因 |
|---|---|---|
| 物理索引 | 文件局部的行级倒排索引 | 返回 docID 候选，便于接入现有扫描和 MVCC |
| gram | 固定 CHAR 3-gram，以 Unicode scalar 为边界 | 与目标 trigram 用法接近；避免多长度发词带来的额外成本 |
| 字符范围 | 有效 UTF-8 的 VARCHAR/TEXT；保留空格、标点和跨词边界 | 覆盖路径、标识符、中英文混合的任意子串 |
| 大小写 | 固定归一化规则的一份索引，查询级选择最终 CI/CS 语义 | 两种查询共用候选索引，无需切换时重建 |
| postings | 每个 gram 对应去重 docID；不存词频、位置、fieldnorms | LIKE 只需要布尔过滤，最后复核位置、顺序与边界 |
| SQL 接口 | 沿用 LIKE/ILIKE，新增独立 ngram 索引类型和生命周期管理 | 不要求应用改成 MATCH、score 或搜索 API |
| 执行 | 候选位图进入普通 scan，保留完整残余谓词 | 不沿用按分数预先截断的 FTS TopK 路径 |

选择 fixed3 是本次 PG 替代目标下的首版决定。若客户高频依赖双字中文子串，fixed2 可作为后续方案或交付前的明确范围变更，需重新测索引成本与候选率。首版不提供 `min_gram..max_gram` 的参数组合。

## 3. 兼容性契约：CI/CS 与 PG ILIKE

### 3.1 首个支持的匹配配置

首版实现基线定义为 `ASCII_FOLD_V1`：

- 索引文本和查询字面量都只将 ASCII `A-Z` 映射为 `a-z`；其他 Unicode 字符原样保留。
- CS 查询：原文使用 `utf8mb4_bin` 的 LIKE 语义。
- CI 查询：原文使用 TiDB 当前 ILIKE 的 ASCII 大小写不敏感语义。
- 文本可以包含中文、emoji 和非 ASCII 字母；后者不会因为“CI”而自动进行 Unicode 大小写等价匹配。
- 显式 CI collation 的 `LIKE` 只有通过对应归一化兼容性验证后才能用索引；不能把所有 `_ci` collation 自动映射到此配置。

PG `ILIKE` 根据 active locale 匹配，而基线 TiFlash ILIKE 只折叠 ASCII；测试明确包含 `ü ILIKE Ü = false`。因此首个 PG 兼容配置应选择并验证客户的 C/POSIX 语义，不能把 C.UTF-8、en_US 或 ICU locale 视为同一配置。PG C/POSIX 的大小写转换使用 ASCII 路径，但完整查询兼容性仍须差分验证。[PG 匹配规则](https://www.postgresql.org/docs/18/functions-matching.html)、[PG 大小写转换实现](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/utils/adt/formatting.c)、[基线 TiFlash ILIKE 实现](https://github.com/pingcap/tiflash/blob/00e3eeb3f8d477229d6db6210a3e6c0f79b52a81/dbms/src/Functions/FunctionsStringSearch.h#L39)、[基线测试](https://github.com/pingcap/tiflash/blob/00e3eeb3f8d477229d6db6210a3e6c0f79b52a81/dbms/src/Functions/tests/gtest_strings_search.cpp)

**如果客户依赖非 ASCII 大小写匹配，支持其目标 locale 是交付阻塞项。** 必须补齐结果求值和安全候选归一化，或由客户明确接受经验证的语义迁移；不能仅回退 TiDB 扫描后声称 PG 兼容。即使 pattern 只有 ASCII，也要考虑原文中的非 ASCII 字符是否在目标 locale 下与之等价。

### 3.2 查询级切换与原文保留

以下是已有 SQL 查询接口示例；索引是否加速由新增实现决定，示例不表示当前版本已经支持 ngram 优化：

```sql
-- content 为 utf8mb4 VARCHAR/TEXT
-- CS
SELECT id FROM documents
WHERE content COLLATE utf8mb4_bin LIKE '%TiDB%';

-- CI：按上文 ASCII_FOLD_V1 对应的 ILIKE 语义
SELECT id FROM documents
WHERE content ILIKE '%TiDB%';
```

两种查询的候选提取均将 `TiDB` 归一化为 `tidb`，然后使用相同 postings。CS 最后排除只匹配 `tidb`、`TIDB` 的行。索引归一化规则固定；不能在 CS 查询时改用 raw gram 去查 folded 索引。

新增归一化配置必须与 LIKE/ILIKE 实际字符比较规则一致或更宽松，并证明不漏候选。简单 Unicode lowercase、casefold 或整串 collation sort key 都不能直接作为任意 SQL collation 的通用替代。归一化版本写入索引元数据，变更后重建，不能混用。

### 3.3 ESCAPE 与 SQL 输入契约

首版迁移支持默认反斜线和显式单个 ASCII ESCAPE 字符的有效 pattern，包括字母型 escape。必须先按 SQL/驱动规则取得实际 pattern 值，再做 LIKE 层解析；跨库比较以绑定后的字符串为准，不能只比较 SQL 源码中反斜线的数量。

PG 的 `ESCAPE ''`、非 ASCII escape，以及悬空/非法 escape 的语法和错误行为需单列验证。基线 TiFlash 的 escape 接口使用单字节值，且末尾 escape 的处理不能直接视为与 PG 相同。首版不承诺这些输入的 PG 等价行为；客户若使用，须补齐求值/改写并验证结果和错误行为。仅禁用索引不能修复 SQL 语义差异。[PG ESCAPE 规则](https://www.postgresql.org/docs/18/functions-matching.html)、[基线 TiFlash pattern 编译](https://github.com/pingcap/tiflash/blob/00e3eeb3f8d477229d6db6210a3e6c0f79b52a81/dbms/src/TiDB/Collation/Collator.cpp)

参数化范围是 pattern 参数与 SQL 中固定的 ESCAPE 字面量。TiDB 8.5 的 parser 不是任意 ESCAPE 表达式接口，本文不把 `ESCAPE ?` 列为已有能力；客户需要时另加 parser/类型检查与协议验收。

## 4. 必须补齐的能力（MVP）

| ID | 必需能力 | 最小交付定义 |
|---|---|---|
| M1 | 单列文本索引 | 单个逻辑索引对应一个 utf8mb4 VARCHAR/TEXT 列，允许多张普通表独立建索引；首版验收包含整数聚簇主键 |
| M2 | 完整 pattern 提取 | 在第 3 节输入契约内处理前后缀、多个 `%`、`_`、指定 ESCAPE 和转义字面量；从安全的连续 literal run 提取 gram |
| M3 | 查询级 CI/CS | 同一份索引同时服务支持配置下的 LIKE 与 ILIKE，原文不丢失，最终求值规则明确 |
| M4 | 参数化查询 | 支持执行时已绑定的 pattern 和 SQL 中固定的 ESCAPE 字面量；prepared statement、计划缓存命中时重新生成候选条件，不能复用上次参数的 gram |
| M5 | 布尔条件 | 同列多个 LIKE/ILIKE 的 AND/OR，以及与普通 SQL 条件组合；保留完整表达式复核 |
| M6 | 结构化条件协同 | 保留 tenant、主键范围等正常规划与可用裁剪；先筛候选再按需读取其他列，不能强制所有查询走 ngram |
| M7 | 快照正确性 | 与标准 TiFlash MVCC 路径集成；新写入、更新、删除和无索引 delta 不漏查、不返回旧版本 |
| M8 | 普通 SQL 结果 | 支持 SELECT、COUNT、ORDER BY、LIMIT 的现有语义；不在残余谓词前截断候选 |
| M9 | 索引生命周期 | 创建、历史回填、状态/覆盖率查询、取消/重试、删除、重建；并发 DML 下安全发布，失败可恢复 |
| M10 | 文件与版本管理 | 文件重写/compaction、逻辑 split/merge、GC、重启后索引与行映射正确；旧查询可继续持有快照引用 |
| M11 | 回退与资源边界 | 不适用、低收益、索引未就绪、格式不兼容时可回退；内存/并发/建索引 IO 有上限，支持取消和超时 |
| M12 | 观测与停用 | EXPLAIN/ANALYZE、索引覆盖与候选指标、回退原因；可关闭优化，恢复原扫描路径 |

M2 的“完整 pattern”不等于每种 pattern 都能加速；无可用 gram 的查询仍须正确执行。M5 的 OR 需要特别处理：任一分支无法约束候选时，该 OR 子树不得用其他分支的候选过滤，但外层 AND 的其他安全条件仍可使用。

首版的结构化协同不要求实现跨 TiKV B-tree 与 TiFlash postings 的 BitmapAnd。不过，若客户现有性能依赖此类组合，必须实现等效路径或用实测证明首版已满足目标。不能以“tenant 最终过滤正确”代替性能验收。PG 的索引组合能力参见 [Bitmap AND/OR](https://www.postgresql.org/docs/18/indexes-bitmap-scans.html)。

## 5. 暂不支持的范围与准确回退行为

| 范围 | 首版处理 | 对 PG 替代的影响 |
|---|---|---|
| 没有安全 gram，如 `%ab%`、`%a_b%`、`%` | 正确扫描，或使用已有其他访问路径 | PG 无可提取 trigram 时也退化；必须公开延迟差异 |
| 边界补齐 token，如短前缀 `ab%`、短后缀 `%ab` | 不提供专门边界 gram；可使用原有前缀范围优化，否则扫描 | PG padding 在部分模式上可加速，这是明确的性能缺口 |
| NOT LIKE / NOT ILIKE | 由原谓词执行；不对近似候选位图直接取反 | 不承诺否定条件的 ngram 选择性加速 |
| 未验证的 TiDB collation | 禁用本索引，按原 TiDB SQL 语义执行 | TiDB 正确性保留；不代表与 PG locale 相同 |
| 非 ASCII PG ILIKE/自定义 locale 的完全兼容 | 基础配置之外；客户依赖时进入 M0 阻塞清单 | 没有等价求值器时属于迁移语义缺口，扫描不能补齐 |
| PG 空/非 ASCII ESCAPE，以及非法 pattern 的错误行为完全兼容 | 第 3.3 节之外的输入单列验证，不宣称兼容 | 客户依赖时补齐求值或显式改写；TiDB 扫描只保证原有 TiDB 行为 |
| 跨列 OR、多列联合 ngram 索引 | 首版不保证组合加速；按现有执行能力扫描/过滤 | 客户有关键查询时须在交付前升级范围 |
| 表达式、部分索引、JSON 提取表达式、拼接字段 | 不直接提供相应 ngram 索引 DDL | 评估物化列/生成列迁移或后续支持，不宣称原 DDL 可直接迁移 |
| 每行不同的 pattern、关联 LIKE join、PG ILIKE ANY 语法 | 无专用 ngram 优化；按目标 TiDB 能力改写或执行 | 每种实际用法分别验收，不能默认 OR 支持等于 ANY 全兼容 |
| 分区表、非整数聚簇主键、BINARY/BLOB、CHAR、无效 UTF-8 | 不纳入首版新索引支持范围；不支持的建索引请求明确拒绝 | 原 SQL 路径按底座能力执行；需要这些表形态时扩大验收范围 |
| 读写事务内未提交修改、SELECT FOR UPDATE、UPDATE/DELETE 谓词 | 首版不承诺 TiFlash ngram 加速；遵循已有正确路由 | 不引入静默漏读；客户关键路径依赖时属于交付阻塞项 |
| 正则、相似度、拼写纠错、BM25、短语评分、高亮 | 不提供 | 不属于此次 LIKE/ILIKE 需求 |
| raw+folded 双通道、bigram、混合长度、sparsegrams | 延后 | 只有基准证明必要后再引入 |
| TiKV ngram、外部搜索服务、存算分离部署 | 不纳入首版物理实现与交付环境 | 不承诺无 TiFlash 的部署或其他拓扑具有同样加速 |

`ORDER BY ... LIMIT` 的正确执行属于 M8，但不承诺由 ngram 索引直接按业务顺序输出。PG GIN 本身也不提供 index-only scan；其 trigram 相似度有序近邻能力需区分 GiST。[PG index-only 限制](https://www.postgresql.org/docs/18/indexes-index-only-scans.html)、[pg_trgm 索引说明](https://www.postgresql.org/docs/18/pgtrgm.html)

## 6. 详细设计（Detailed Design）

### 6.1 TiDB 规划与下推

TiDB 负责推导真实操作符、字符集、collation、ESCAPE、绑定参数和逻辑索引定义。规划结果必须区分：

1. **Exact residual：**原始 LIKE/ILIKE 和完整布尔表达式，始终保留。
2. **Candidate condition：**只表示必要条件的 gram AND/OR 树，不能被标记为完整谓词已求值。
3. **Unsupported / no usable gram：**表示无法通过该条件缩小候选，绝不是空结果。

协议需携带 column/index ID、schema/index generation、归一化版本、gram size、候选布尔结构和能力版本。下推结构以实现阶段的 protobuf 设计为准，表达无评分的候选条件；LIKE 仍是原谓词，不能替换成语义不同的 Local MATCH。

DDL 必须提供稳定的 ngram 类型和 M9 生命周期接口。具体 SQL 语法在 M0 与 TiDB parser/DDL 负责人冻结；本文不提供可被误认为已可执行的 CREATE NGRAM INDEX 示例。逻辑定义至少包含 `column_id`、`gram_size=3`、`normalization=ASCII_FOLD_V1`、`format_version` 和 `index_generation`。

### 6.2 安全提取算法

```text
parse LIKE pattern with the actual ESCAPE semantics
  -> literal runs separated by unescaped % / _
  -> normalize each literal run using the index's fixed rule
  -> generate unique overlapping 3-grams within each run
  -> AND selected necessary grams; keep the original predicate
```

- 不能跨 `%` 或 `_` 拼 gram；转义后的字面 `%`、`_` 可以进入 CHAR gram。
- 必须先解析转义，再归一化字面量。直接 lower 整个 pattern 可能改变字母型 ESCAPE 的含义。
- 可按 document frequency 选择较稀有的部分必要 gram；少选只扩大候选，不允许把 AND 错改成必要条件更强的表达式。
- 不能在建索引时按绝对字符位置抽样 gram；相同子串在不同位置可能因此漏召回。
- 对很长字符串不能静默截断索引。达到资源上限时，必须将整行/文件登记为未覆盖并扫描，或者使构建明确失败。

设 U 为对应物理文件的完整行号集合，C(P) 为谓词 P 的候选超集：

```text
没有可用约束：C(P) = U
有必要 grams：C(P) = intersection(postings[g])
C(A AND B) = C(A) intersection C(B)
C(A OR B)  = C(A) union C(B)
C(NOT A)   = U                  # 不从近似候选取补集
```

布尔组合必须在相同 rowID 域内进行。NULL、空串、三值逻辑及 NOT 的真实结果由原谓词决定。完整且可信的文件索引中必要 gram 不存在，才可以断言该文件没有此正向谓词的匹配。

### 6.3 TiFlash 读取与 MVCC

```text
正常 SQL 规划与主键/分区等已有裁剪
  -> 获取标准 TiFlash snapshot，等待复制进度满足 read_ts
  -> 已覆盖文件：查 ngram postings 得到局部 rowID 候选
     未覆盖数据：保留扫描路径
  -> 与请求 key range、标准 MVCC 可见性及安全过滤条件组合
  -> 读取候选原文，执行完整 LIKE/ILIKE 与其他残余条件
  -> 读取其余投影列，交给聚合 / 排序 / LIMIT
```

**不得先丢弃不匹配 gram 的新版本或 tombstone，再进行 MVCC 选版本。** 否则可能使旧的匹配版本重新可见。可见性必须基于完整版本链/现有正确的可见位图计算，然后与候选相交，或使用已证明等价的集成方式。

新增数据可以尚未构建物理索引，但必须出现在索引外扫描范围内。索引外数据按普通谓词求值，无需为每次查询临时构建全文文档。TiFlash 的异步复制不等于最终一致查询；标准读取通过复制进度校验和 MVCC 提供快照一致性。[TiFlash Overview](https://docs.pingcap.com/tidb/stable/tiflash-overview/)

LIMIT 只能作用于已通过 MVCC、所有 WHERE 条件及所需排序的结果。若现有执行器允许无排序提前停止，也必须在精确过滤之后停止；不能截取前 K 个索引候选。

### 6.4 文件、生命周期与资源

- 以不可变文件身份和 index generation 绑定 docID 映射，发布索引文件与覆盖元数据必须原子化。
- 新定义发布后，旧文件回填与新文件构建并行推进；查询按文件覆盖状态决定索引或扫描，不能用一个全表 READY 标志替代覆盖证明。
- compaction 重写文件或改变 rowID 时重建/重映射索引；逻辑 split 仅改变引用和 range 时允许复用。
- 旧读快照保留旧文件/索引引用；drop、GC、重启恢复不能导致悬空行号。DDL cancel/drop 不阻塞正常 SQL 正确执行。
- 索引属于可重建派生数据。备份恢复必须保留定义，并明确物理索引的复制或重建流程；恢复期间允许扫描，覆盖率须可观测。
- 混合版本节点不识别新索引/协议时走能力协商和原扫描路径；降级前关闭优化并按支持流程处理新元数据。
- 索引缺失/校验失败时，完整原始数据可读才允许回退；原始数据不可读或 snapshot 不完整时正常报错，不能用空结果掩盖错误。
- reader 复用按不可变物理身份和 index generation 管理。候选缓存还必须绑定 rowID 域、归一化版本及完整候选条件（实际选定的 gram AND/OR 树）；不能因多个 LIKE 分支访问同一文件就共享不同谓词的结果。可在单次查询、单进程内复用未做可见性过滤的候选；MVCC/range 过滤后的位图不得跨快照或请求范围错误共享。
- 候选位图按文件分批处理，reader、bitmap、词项处理量和后台构建任务受资源限制；超限安全回退或取消，不返回截断结果。

## 7. 代码复用与必须新增的接入

### 7.1 冻结后的评估基线

| 组件 | 固定提交 | 说明 |
|---|---|---|
| TiFlash | [`00e3eeb3f8`](https://github.com/pingcap/tiflash/commit/00e3eeb3f8d477229d6db6210a3e6c0f79b52a81) | 用户指定 `feature/release-8.5-fts`，2026-11-20 最新提交，已包含短 NGRAM term 的 collation 修复 |
| TiDB | [`e7663f4a006`](https://github.com/pingcap/tidb/commit/e7663f4a00692e7b60a8acd080296fe88e7e50b5) | 按 v8.5 维护分支 `release-8.5` 评估，2026-11-24 核对 |
| TiFlash 的 tipb | `4044aac591d778250cad3488dfd6e6f574411f1a` | 来自该 TiFlash 提交的 submodule 指针 |
| TiDB 的 tipb | `f9f651ef5fbc` | 来自该 TiDB 提交 go.mod；不可假定与 TiFlash Local MATCH 协议自然对齐 |

指定 TiFlash 分支没有 `libs/libclara`、Tantivy FTS reader/writer 或 native InvertedIndex；其全文能力集中在 `FunctionsLocalMatchAgainst.cpp`。现有 `Local MATCH` 是扫描时求值，持久化 ngram/word postings 尚不是该分支已有能力。本次为源码评估，没有执行跨组件构建或性能测试。

### 7.2 已有能力与真实缺口

| 基线代码 | 已有能力 | 此次交付所需工作 |
|---|---|---|
| [TiFlash Local MATCH](https://github.com/pingcap/tiflash/blob/00e3eeb3f8d477229d6db6210a3e6c0f79b52a81/dbms/src/Functions/FunctionsLocalMatchAgainst.cpp#L1450) | 无排名 0/1 求值；STANDARD/NGRAM、停用词、collation、多列、Must/Should/MustNot；还已有 Prefix/Phrase 求值 | 可作为后续 FTS 的精确残余谓词和未索引数据求值器；不是 LIKE 的替代求值器，也不是磁盘倒排索引 |
| [Local MATCH exact route](https://github.com/pingcap/tiflash/blob/00e3eeb3f8d477229d6db6210a3e6c0f79b52a81/dbms/src/Functions/FunctionsLocalMatchAgainst.cpp#L1614) | `Matcher::Indexed` 为查询词建立临时 hash 路由，仍逐行分析原文 | 不计为已有 postings、索引覆盖率或源列跳读能力 |
| [LocalIndexInfo](https://github.com/pingcap/tiflash/blob/00e3eeb3f8d477229d6db6210a3e6c0f79b52a81/dbms/src/Storages/DeltaMerge/Index/LocalIndexInfo.h#L36) | 只有 `IndexType::Vector` 和 vector definition；有本地索引调度等基础 | 新增文本索引类型、schema sync、格式、writer/reader、状态与生命周期；向量索引框架只能作为改造基础 |
| [DeltaMerge Like](https://github.com/pingcap/tiflash/blob/00e3eeb3f8d477229d6db6210a3e6c0f79b52a81/dbms/src/Storages/DeltaMerge/Filter/Like.h#L34) | `roughCheck` 返回 `Some`，不提供 ngram 裁剪 | 接入无损召回的候选过滤，保留 LIKE/ILIKE 完整复核 |
| [Segment bitmap scan](https://github.com/pingcap/tiflash/blob/00e3eeb3f8d477229d6db6210a3e6c0f79b52a81/dbms/src/Storages/DeltaMerge/Segment.cpp#L3724) | snapshot、MVCC bitmap、late materialization、stable/delta 组合 | 复用正确性框架；新增文件候选位图和未覆盖扫描，不能把现有 bitmap 路径视为已接好文本索引 |
| [TiDB MATCH parser](https://github.com/pingcap/tidb/blob/e7663f4a00692e7b60a8acd080296fe88e7e50b5/pkg/parser/parser.y#L6355) / [表达式改写](https://github.com/pingcap/tidb/blob/e7663f4a00692e7b60a8acd080296fe88e7e50b5/pkg/planner/core/expression_rewriter.go#L1900) | parser 有 MATCH AGAINST AST，但表达式规划没有相应执行分支 | FTS 仍须补语义分析、函数、查询编译、TiDB 求值与下推；不能仅连上 TiFlash 就认为 SQL 已可用 |
| [TiDB DDL](https://github.com/pingcap/tidb/blob/e7663f4a00692e7b60a8acd080296fe88e7e50b5/pkg/ddl/executor.go#L5110) | 独立 CREATE FULLTEXT INDEX 被拒绝；建表中的 FULLTEXT 可能 warning/忽略 | ngram 索引必须新增明确的 DDL/元数据和回填管理；语法被解析不等于已有全文索引 |

**Tantivy 是可选实现依赖，不是指定分支已有的底座。** 若选择它，应作为文件内 `term → docID` 后端引入，使用 docID-only postings；C++/Rust FFI、构建依赖、内存限制、文件读取和格式兼容均计入开发量。其他分支的 Clara/CSE 可以作为移植来源，但不计为已交付能力，也不默认将其评分、TopK 与复杂查询框架一并移入。若选择原生倒排实现，同样要新增 writer/reader，不能假定本分支已有数值倒排可直接复用。

现有 Local MATCH 的 NGRAM 也不能直接作为 LIKE tokenizer：它默认 N=2，按 ASCII 非词字符分段，并有停用词规则；本方案 fixed3 CHAR 必须保留空格和标点且不删除停用词。例如 `%admiral-1%` 应提取 `adm/dmi/mir/ira/ral/al-/l-1`，不能丢掉跨 `-` 的 grams。[基线 NGRAM 分析器](https://github.com/pingcap/tiflash/blob/00e3eeb3f8d477229d6db6210a3e6c0f79b52a81/dbms/src/Functions/FunctionsLocalMatchAgainst.cpp#L600)

因此，从指定分支交付本文 ngram LIKE MVP，主要投入仍是**文本物理索引与数据库集成**；从已完成的 ngram MVP 再扩展 FTS，才是第 12 节所说的增量。两者不能混作一个工作量估计。

## 8. 实施顺序与完成条件

| 阶段 | 主要工作 | 阶段出口 |
|---|---|---|
| M0：冻结迁移配置 | 收集 PG 版本、locale、索引 DDL、SQL/绑定参数、数据分布、表形态与 SLO；确定 DDL/协议、依赖分支和语义配置 | 形成兼容清单、golden cases、冻结的验收负载与预算；明确非 ASCII 等阻塞项 |
| M1：索引最小闭环 | 选定后端并接入 writer/reader、fixed3、归一化、docID-only postings、pattern 提取、TiDB 下推、单列 scan 候选与复核 | 离线数据上 CS/CI 和所有基本 pattern 对比零差异；EXPLAIN 可看到路径 |
| M2：数据库集成 | prepared/plan cache、AND/OR、结构化过滤、MVCC、delta、LIMIT、范围过滤与回退 | 更新/删除/事务快照和组合 SQL 测试通过，不能只测静态数据 |
| M3：可运维交付 | 在线回填、取消/重试/drop、compaction/split/GC、重启/恢复、资源限制、能力协商与关闭开关 | 故障恢复矩阵通过，构建积压与覆盖率可观测，无结果错误 |
| M4：客户验收 | 真实 SQL 回放、PG 结果对比、冷热缓存、并发写入与规模测试 | 第 9 节所有交付硬门槛通过，逐项列出已接受限制 |

阶段可并行准备，但 M1 demo 不能替代 M2/M3。本文不预估开发人天；M0 确认复用边界、locale 与客户 SQL 后再安排工期。

## 9. 验收标准（Test Design）

### 9.1 两套正确性基准

**基准 A：TiDB 内部等价性。** 对同一数据 snapshot、同一会话语义和参数，比较“索引开启”和“强制原扫描”的完整主键/返回值多重集。聚合比较精确值；带顺序的测试添加稳定主键 tie-breaker。只有 COUNT 相同不算通过。

**基准 B：PG 迁移等价性。** 使用冻结数据、明确 PG 版本/locale 和显式 SQL 转换规则，与 PG `pg_trgm + GIN` 比较结果。不存在等价求值语义的场景列为兼容性阻塞；不能用 TiDB 内部零差异掩盖跨库差异。

并发写入测试使用已记录的操作序列、屏障/逻辑版本及相同快照语义验证；不能将两个独立数据库各自“现在”的查询结果直接比较。PG 与 TiDB 的不同隔离级别按测试契约显式配置。

### 9.2 功能、场景与兼容测试矩阵

| 类别 | 必测内容 | 通过标准 |
|---|---|---|
| Pattern | `%abc%`、`abc%`、`%abc`、`%abc%def%`、`%abc_def%`、无通配符、转义 `%/_`、字母型 ESCAPE | A 零差异；B 在声明支持的配置内零差异；预设高选择性、可提 gram 的案例必须使用索引，其他案例验证安全的成本选择 |
| ESCAPE 兼容边界 | `ESCAPE ''`、非 ASCII escape、末尾悬空 escape、非法多字符 escape，以及 SQL 字面量/绑定参数的转义差别 | 比较结果或错误行为；未对齐项明确列为迁移限制，不因为扫描可执行就判兼容 |
| 短模式与空值 | `%ab%`、`%a_b%`、`ab%`、空 pattern、空文本、NULL、全通配符 | 无 gram 走回退；NULL 三值语义正确；边界短模式不虚报加速 |
| 字符与大小写 | ASCII 大小写混合、中英文、emoji、空格标点、路径；ü/Ü、重音、土耳其 I 等语义边界 | 支持配置零差异；不支持配置明确分类；无错误索引匹配 |
| 候选误报 | grams 分散出现、顺序反转、重复字符、只有大小写不同 | 原文复核删除误报；不得在复核前被 LIMIT 截断 |
| 参数与缓存 | 同一 prepared statement 依次绑定稀有词、常见词、短词、NULL；不同固定 ESCAPE 使用对应语句；命中计划缓存 | 每次重新产生必要候选，结果正确，选择路径随参数安全变化；不假定支持 ESCAPE 参数占位符 |
| 组合 SQL | 同列 AND/OR、混合 CI/CS、OR 一支不可提 gram、tenant/范围条件、COUNT、ORDER BY+LIMIT | A 零差异；不可约束 OR 分支不导致漏行；选择性结构化条件不被丢弃 |
| 行版本 | insert 后读取、匹配→不匹配更新、反向更新、delete、历史快照、跨文件多版本 | 不漏新行、不复活旧行、不返回 tombstone；等待复制符合原快照契约 |
| 覆盖与生命周期 | 0%/部分/完全覆盖、并发回填、构建失败、drop/cancel、重启、split/merge/compaction/GC | 结果恒等；状态可解释；重启后可恢复构建，无 rowID 错配 |
| 故障与资源 | 索引文件丢失/损坏、格式不识别、缓存淘汰、内存超限、超时取消、底层读失败 | 能回退的场景正确回退；不能安全执行的场景报错；无假成功、无截断结果 |
| 运维兼容 | 混合版本、关闭优化、备份恢复、schema 变化、drop column/table | 元数据与数据路径一致；恢复后有明确覆盖状态；旧节点不误读新格式 |

首版测试规模建议：至少 10 万组固定 seed 的文本/pattern/escape/组合条件随机差分，以及针对候选超集性质的单独属性测试。该数字是研发测试下限提案，不是已完成测试量；任一 false negative 或错误结果均阻断交付。

### 9.3 性能基准与测量方法

比较三条路径：PG `gin_trgm_ops`、TiDB/TiFlash 关闭 ngram、TiDB/TiFlash 开启 ngram。固定结果语义、投影、排序和 LIMIT；除结果正确性外，也记录规划是否真正用了索引。PG 保持正常 VACUUM/ANALYZE 与 GIN pending-list 管理，不能人为把对照环境置于维护异常状态。

优先使用客户脱敏数据和查询轨迹。资料缺失时，先采用以下研发负载，不能据此直接认定客户验收通过：

- 数据规模：100 万行功能/小基准、1000 万行性能基准；再增加索引与原文工作集超过给定内存预算 2 倍的规模。
- 文本长度：64 B、1 KiB、16 KiB；同时包含重复模板、随机标识符、中文和带标点路径。
- 匹配率：0、0.001%、0.1%、1%、10%、50%；记录真实匹配率和候选率，不能互相替代。
- 查询形态：单列子串、同列 AND/OR、小 tenant + 全局常见 gram、无结果、COUNT、宽投影、排序分页。
- 并发：1、8、32，以及客户目标并发；分别测只读、持续 insert、update/delete 混合。
- 缓存：热缓存、可重复定义的冷缓存、工作集超内存；注明数据库/OS cache 状态，不以换一个查询词冒充冷启动。
- 布局：相同数据下比较多个 Region/file 数量等级；记录被探测文件数、重复 postings 读取和实际 fanout，覆盖 compaction 前后。
- 运行方式：吞吐负载采用可记录排队时间的发生器，端到端延迟包含排队；统计全部发出、完成、超时和失败请求。稳态每场景至少 30 分钟、3 轮；主要 P99 比较单元至少 1 万次请求且满足下面的成功门槛，不足则延长或明确样本不足。

稳态性能验收默认要求零非预期错误/超时；故障注入测试另按预期行为判定。超时延迟是至少达到 deadline 的截尾数据，不能从样本中删除后仅凭成功请求的 P99 判通过。若客户允许非零失败率，必须提前冻结错误预算，并仍报告超时数量、deadline 和完整请求分母。

公平性报告同时给出硬件、总资源预算/成本、各节点内存、复制份数、数据与索引尺寸、配置和版本。PG 单机与分布式 TiDB 不按单节点资源直接声称“同等成本”。

延迟门槛按每条关键 SQL 及其预先划定的参数选择性组分别验收。持续写入对比使用相同的目标写入率和查询负载，不能用 TiDB 混合负载与 PG 只读结果比较；只读与混合负载分别报告。

### 9.4 交付门槛

以下数值为**建议的首轮研发门槛，尚无实测结果，也不是客户 SLO 承诺**。M0 必须在跑正式对比前冻结预算与阈值；不能看到结果后删除慢查询或只汇总平均值。客户给出的明确 SLO 优先。

| 门槛 | 验收条件 |
|---|---|
| G1：结果正确 | 基准 A、属性测试与故障矩阵零结果错误；故障返回行为与预期一致；任一漏召回直接失败 |
| G2：客户语义 | 全部关键 SQL 在客户目标 PG locale 下通过基准 B；差异必须修复或形成明确接受的迁移变更 |
| G3：有效加速 | 对预先选定、匹配率 ≤0.1% 且可提 gram 的查询组，热缓存 P95 相对同 TiFlash 扫描至少改善 3 倍；同时报告读取字节、候选率，解释改善来源 |
| G4：PG 替代延迟 | 在冻结总资源预算内，关键 SQL 热缓存 P95 ≤ PG 的 1.5 倍、P99 ≤ PG 的 2 倍，且满足客户绝对延迟/QPS 目标及第 9.3 节错误/超时门槛；冷缓存另列比较，不隐藏启动成本 |
| G5：回退质量 | 无 gram、低选择性及不可用索引场景，优化器能选择扫描；建议 P95 不超过关闭优化基线的 1.2 倍，超出需修复或列为未通过 |
| G6：持续写入 | 在目标写入率与查询并发共同运行时，仍满足冻结的查询门槛；构建积压和未覆盖数据量不持续增长。建议稳态耐久测试至少 24 小时 |
| G7：写入与资源成本 | 报告吞吐、DML P95/P99、compaction CPU/IO、内存峰值；索引容量同时给出相对原始文本字节和底层压缩存储字节的比例。建议相对同 TiDB 拓扑、相同固定负载、关闭 ngram 的基线，DML P99 增幅 ≤20%。存储上限须在 M0 按预算明确填写 |
| G8：生命周期 | 在线构建/重启/重建/恢复通过零错误门槛；在 M0 冻结的恢复时限内恢复目标覆盖率，构建期间满足约定退化窗口 |
| G9：范围完整 | 客户关键 SQL 不得依赖未交付的跨列 OR、表达式索引、特殊事务或 locale；若依赖，补齐后再宣告替代完成 |

PG 本身也有 GIN 写入和 pending-list 成本，因此需同时测稳态维护后的读写表现。[PG GIN 维护说明](https://www.postgresql.org/docs/18/gin.html)

### 9.5 EXPLAIN、指标与验收产物

EXPLAIN/ANALYZE 至少展示所用索引、归一化配置、gram 数量、必要候选条件、保留的原谓词、估算/实际候选行数，以及不用索引的原因。不能把内部 gram 数值当作用户必须理解的查询接口。

指标至少包括：文件/行覆盖率、未覆盖字节、构建积压及最老任务年龄、构建耗时/失败数、索引读字节与缓存命中、候选数/最终匹配数、原文读取量、回退次数/原因、fanout/文件探测数、复制等待、峰值内存和取消耗时。日志与指标避免记录完整业务文本。

每轮验收保存配置清单、PG/TiDB SQL 与参数、数据生成 seed/数据版本、完整结果对比、执行计划、延迟分布、错误/超时、资源曲线及限制清单。报告逐条标记 G1–G9 的 pass/fail/blocked；只有全部交付门槛通过才可称为客户该用法的替代。

## 10. 影响、风险与备选方案（Impacts & Risks）

| 风险 | 影响 | 应对/决策依据 |
|---|---|---|
| Unicode/locale 语义范围低估 | 结果不同，属于迁移失败 | M0 提前做 golden suite；求值与索引归一化同时解决 |
| Region/file fanout 或重复召回 | 小结果集依然高延迟 | 记录文件探测/重复读取，复用 reader、按需复用候选；若仍不达标，重新评估布局或访问路径 |
| 常见 gram 和长文本 | postings/候选膨胀，索引不如扫描 | 稀有 gram 优先、成本选择、资源上限与安全回退 |
| 后台索引构建落后 | delta 扫描增加、P99 恶化 | 限速与覆盖率监控，持续写入验收；不能通过忽略未覆盖数据降低延迟 |
| compaction 重写成本 | CPU/IO 与正常查询竞争 | 跟随不可变文件生命周期，复用逻辑 split 索引，构建任务受调度预算约束 |
| 指定分支缺少文本索引后端 | 将其他分支能力误计为现成组件，低估开发量 | 第 7 节固定 SHA；M0 明确原生实现或 Tantivy/Clara 移植范围，计入后端、FFI 和格式成本 |
| 应用实际依赖更复杂索引 | 单列加速通过但关键 SQL 失败 | 以完整 SQL inventory 和 G9 决定范围，避免仅展示最优单列案例 |

备选方向：pack 级 Bloom 可以辅助跳读，但不作为首版行级候选主索引；raw+folded 双通道只在 CS 候选开销显著时引入；独立搜索分片在现有架构无法满足冻结 SLO 时再评估。上述变更都需要重新量化空间、写入和运维成本。

## 11. 实施前待冻结事项（Unresolved Questions）

以下信息目前未提供，不影响本文形成方案，但会阻止给出“客户已可迁移”的结论：

1. 客户 PG 版本、locale/provider、实际 GIN opclass、表/索引 DDL，以及是否使用表达式/部分索引。
2. 关键 SQL、prepared 参数轨迹、最短查询、Unicode 大小写与 ESCAPE 需求、跨列 OR、tenant 过滤方式与事务模式。
3. 数据规模/文本长度、目标查询与写入并发、绝对 P95/P99/QPS、总资源/存储预算、构建与恢复窗口。
4. 评估基线已由第 7 节冻结；仍需确定交付补丁集、对齐后的 tipb、物理后端/依赖版本、DDL 与能力协商协议，以及是否覆盖首版之外的部署/表形态。

项目启动时由 TiDB planner/DDL、TiFlash storage、索引后端和测试负责人共同维护上述决策与 G1–G9 证据。固定 trigram 和单列范围可先实现，但 locale 兼容和客户关键 SQL 的缺口必须在验收前解决。

## 12. 扩展到无排名、无短语 FTS 的增量评估

### 12.1 评估前提与产品边界

这里的增量假设第 1–11 节 ngram LIKE MVP 已完成，包括物理 postings、MVCC、未覆盖扫描、DDL、回填、资源限制和可观测性。不能仅完成 tokenizer 或静态数据 demo 就把这些成本扣除。

建议下一阶段的产品定义为：**基于明确 analyzer 的布尔词项检索，返回匹配行，支持普通 SQL 过滤/聚合/排序；不按相关性排名，不承诺语言搜索引擎的全部能力。** 首版可只加速单列 STANDARD 精确词项以及其布尔组合。多列、其他 analyzer 和更广 collation 先保留正确执行，再分别扩展索引加速范围。

拟交付的 SQL 入口限定为显式 `MATCH(...) AGAINST(... IN BOOLEAN MODE)`，返回数值 0/1，不能解释成相关性分数。沿用已核查的 Local MATCH v2：NULL 文档列视为空文档，NULL 查询返回非 NULL 的 0；纯排除词查询返回 0。默认/显式 NATURAL LANGUAGE 和 WITH QUERY EXPANSION 首版明确拒绝，不因为 parser 能解析就接受。Boolean 内部支持的操作符及 analyzer 配置入口须在 F0 固定；此处是待实现契约，不表示标准 TiDB 8.5 已可执行该 SQL。

指定 TiFlash 分支已完成一批最容易被重复估算的工作：Local MATCH 的分词、停用词、布尔求值、collation、多列及扫描求值。相反，标准 TiDB `release-8.5` 尚未提供相应的 SQL 执行和 Local MATCH 下推链路。因此全栈增量不能表述为“TiFlash 换一个 tokenizer 即可”。

### 12.2 两档方案：先复用 ngram，再按收益补 word postings

| 方案 | 查询路径 | 新增物理索引 | 适用范围与代价 |
|---|---|---|---|
| A：ngram 候选 + Local MATCH 复核 | 分析正向词 → 必要 grams → 原有 ngram 索引 → 现有 Local MATCH 精确求值 | 无 | 最小新增量；长词可利用已有索引。短词、不兼容 collation 或无法约束的分支扫描，候选误报仍需原文复核 |
| B：专用 word postings | 同一 analyzer 生成词项 → word postings → MVCC/SQL 过滤，必要时残余复核 | 新 word 字段或独立逻辑索引 | 降低 gram 误报和精确词项查询成本；支持 analyzer 保留的短词检索，但需要新的索引配置、构建与重建验收 |

**word postings 不是 FTS 结果正确性的必要条件。** 方案 A 中，搜索 `data` 即使因 grams 召回 `database`，现有 STANDARD 词项复核也会将其排除。方案 B 的价值是减少这种额外读取，并服务方案 A 难以加速的工作负载。被 analyzer 或停用词规则删除的短词，不会因为有 word postings 就自动成为可搜索词；必须先明确产品语义。

方案 A 甚至无需新建 FTS 物理索引 DDL：原有 CHAR ngram 索引与 FTS analyzer 无关，查询编译器读取 Local MATCH 的 analyzer 元数据后生成候选，最终由原 Local MATCH 求值器判断。方案 B 必须持久绑定实际建索引所用的 token 边界与编码版本；如果构建时删除停用词或按长度过滤，也须记录这些规则。若索引保留未过滤的完整词项，部分停用词和长度规则可以留给查询及残余求值，变更它们不必自动触发重建；仍须证明候选覆盖关系。

推荐先交付 A，用真实负载判断是否需要 B；若目标本身就是大量短词、高频精确词项检索，应直接把 B 纳入范围。两者均不要求新增相关性统计或分布式搜索 TopK。

### 12.3 方案 A 的候选编译规则

必须先按 Local MATCH 的语义分析查询，然后从**分析后的独立词**提取 gram。不能直接把整个 AGAINST 字符串当 LIKE 字面量，也不能跨词边界、标点或 Boolean 操作符提取。

- 对一个能安全加速的正向词，取该词必要 grams 的交集，结果仍是候选超集。
- 同一词可出现在任一 MATCH 列时，按列取并集；各列必须映射到一致的物理行号域。首版仅承诺单列加速，可将未支持的多列条件整体回退。
- 现有 STANDARD 的 MUST 节点可拆成多个词并要求全部命中；SHOULD 节点的多个词按 OR 匹配。有 MUST 时 SHOULD 是可选项，不能错误地将 SHOULD 变成必须命中的过滤条件。
- 有 MUST 时，只以必须命中的正向部分约束候选；无 MUST 时对 SHOULD 分支取并集。MustNot 交精确残余判断，不能对近似候选直接取反。
- 短词、无索引列、不能证明兼容的 collation 等产生全集候选 U。AND 中仍可使用其他安全条件；OR 中出现 U 则该子树不能缩小范围。
- 空查询、被 analyzer 过滤后的查询，以及仅含排除词的查询必须沿用 Local MATCH 定义。当前纯 MustNot 查询无匹配行，不是“所有不含该词的行”。

启用索引前必须证明：**Local MATCH 认为某词匹配，就一定能在原文中找到本 ngram 配置要求的必要 grams。** 首批可限定经验证的 binary collation + STANDARD。其他 collation 先扫描；查询词只有 ASCII 也不足以证明兼容，因为原文中的重音字符或扩展字符可能与它相等。

已有 NGRAM、Prefix、Phrase 求值能力可以保留，首批不承诺其索引加速；不能把现有 NGRAM 的词项语义等同于本文 CHAR trigram。此处“不做短语”指新增交付范围，不要求删除已有求值器功能。

### 12.4 必须补齐的工作与相对投入

以下大小是源码评估得到的相对投入，不是开发人天或交付日期；假设 ngram MVP 已完成、单列起步、复用现有 Local MATCH 语义。

| 工作包 | 方案 A 的额外工作 | 方案 B 在 A 之上的额外工作 | 相对投入 |
|---|---|---|---|
| TiDB SQL 执行链 | 将已有 MATCH AST 接入表达式改写/类型检查；定义 analyzer 配置来源、参数约束、错误和 NULL 行为；实现或移植一致的本地求值器 | 增加物理 word 索引选择与定义校验 | A 中到大；不能将已有 parser 当成完成 |
| 协议与版本 | 对齐 tipb，生成 TiFlash 已支持的 Local MATCH v2 查询元数据；安全能力协商；补 prepared/plan cache 参数更新 | 增加 analyzer/index generation 的匹配校验 | A 中；B 小到中 |
| TiFlash 查询加速 | 将 Local MATCH 正向部分编译成 ngram 必要候选，接入普通 scan，保留现有精确 evaluator | 词项 postings 的交并、索引选择和必要残余 | A 中；B 中 |
| analyzer | 复用已有分析/匹配规则，避免另写一套不一致的 tokenizer；锁定语义版本 | 复用 token 切分与编码；持久绑定实际构建规则，区分索引时过滤与查询时过滤，验证 collation/字典版本及候选覆盖关系 | A 小到中；B 中 |
| 持久索引 | 复用 ngram 文件、docID、覆盖元数据、reader、构建和回退 | 新增 term 命名空间/格式配置、writer/reader 适配和历史回填；配置不兼容时重建 | A 无新增索引；B 中 |
| 未覆盖数据与回退 | TiFlash 复用 Local MATCH 逐行 evaluator；TiDB 侧补同义求值，验证不下推/无 TiFlash 时行为 | 保证索引 analyzer 与扫描 evaluator 一致；不匹配配置必须回退 | A 中；B 中 |
| 资源与观测 | 增加 Local MATCH 候选率、复核耗时、回退原因、EXPLAIN 和查询复杂度预算 | 增加词项索引体积、词典/postings 读取、覆盖与构建统计 | A 小到中；B 小到中 |
| 测试与交付 | TiDB 本地求值、TiFlash 扫描、ngram 加速三路径差分；真实 SQL 性能回放 | 加上 word postings 与扫描差分、配置变化、重建、升级和故障矩阵 | 两档均中，不能省略 |

方案 A 的最大新增项在 TiDB 前端/求值/协议和候选编译，而不是 TiFlash 从头做分词与 Boolean evaluator。方案 B 是进一步的中等增量，主要落在精确词项索引和 analyzer 的持久兼容性。若同时承诺任意语言、任意 collation、多列联合索引和自定义词典，投入将显著上升，不能沿用此估计。

TiDB 不下推时必须有明确定义的执行路径。推荐补齐同义 TiDB evaluator；若产品选择仅允许 TiFlash 执行，则应明确声明依赖并在不可用时返回可解释错误，不能静默改成 LIKE 或返回不完整结果。本文默认按前者计工作量。

### 12.5 不做 ranking / phrase 实际省去什么

新增物理 postings 只需记录 term 对应的 docID，可不保存词频、位置、fieldnorms，也无需全局 DF/IDF、BM25 参数、相关性得分或搜索 TopK merge。普通 `ORDER BY id LIMIT ...` 仍由 SQL 执行器完成，原有 Region/file fanout、MVCC 和 compaction 成本仍存在。

以下能力不自动包含在“无排名、无短语 FTS”中：词干/词形还原、同义词、拼写纠错、fuzzy、语言识别、专业中文分词、自定义词典、突出显示和全文 query language 的完整兼容。已有 Local MATCH 的 Prefix/Phrase 可继续扫描求值，其专门加速不作为本次承诺。

方案 B 中，可以利用经过证明与**完整 token 相等比较**等价的 collation key 编码词典；这与 LIKE 的任意子串归一化是不同问题。仍须验证版本、padding、字符扩展和比较规则，不能直接将某个 sort key 同时用于任意 LIKE 和词项查询。

### 12.6 分阶段出口与新增验收

1. **F0：TiDB ↔ TiFlash 语义闭环。** 在固定 tipb/语义版本下，声明支持的 BOOLEAN MODE 能执行并返回 0/1，不支持的搜索模式被明确拒绝；本地 TiDB 和 TiFlash 扫描结果一致。覆盖 NULL 文档/查询、空查询、仅停用词、必选/可选/排除词、多列、配置变化、prepared 参数与混合版本。不以“PB 能被 TiFlash 识别”替代此验收。
2. **F1：方案 A 可交付。** 同快照下 TiDB 本地、TiFlash 全扫描、ngram 候选加速三者完整结果一致。固定高选择性长词组能看到索引命中及扫描字节下降；`data/database` 等误报被复核消除；短词、否定条件、不能约束的 OR、未覆盖数据和不兼容 collation 正确回退。
3. **F2：按负载决定方案 B。** 仅在短词/精确词项负载收益明确时实现；新增 word 索引、部分覆盖、重建和配置变更均与同 analyzer 扫描零差异。必须报告相对方案 A 的延迟收益、索引空间、构建/compaction 成本，不以 tokenizer 单测替代数据库集成验收。

性能按第 9 节相同的方法冻结 SQL、参数、数据、资源和延迟目标；FTS 的对照语义应是同一 Local MATCH 契约，不能直接拿不同词法的 PG `to_tsvector` 或 `pg_trgm` 结果做等价基准。若客户额外要求 PG FTS 或 MySQL FULLTEXT 兼容，应另列具体语法、analyzer 与结果差分契约。

### 12.7 公平比较 LIKE ngram 与最小 FTS 的实现难度

需要区分两个问题：**客户需求的交付范围是否容易收敛，以及 TiFlash 内部索引实现是否更简单。** 本文优先交付 LIKE/ILIKE，是因为客户目标明确、TiDB 8.5 的原 SQL 执行链已存在；这个选择不能证明 ngram 倒排天然比 word 倒排简单。

将比较条件固定为同一 TiFlash、同一 Tantivy 后端、同一单列与字符语义范围、不做 ranking/phrase，并允许两者复用已有精确求值器：

| 工作 | LIKE ngram | 最小词项 FTS |
|---|---|---|
| 物理 postings | gram → docID | word → docID |
| 查询编译 | 解析 `%`、`_`、ESCAPE，提取必要 grams，证明子串与归一化兼容 | 按固定 analyzer 分析词项，把已有 Boolean 语义映射到索引条件 |
| 精确求值与未覆盖数据 | 现有 LIKE/ILIKE 执行器 | 指定分支已有 Local MATCH 执行器 |
| 文件与数据库集成 | docID 映射、MVCC、回填、compaction、恢复、资源限制 | 同样需要这些工作 |
| 可能的运行成本 | 发词量、postings 交集和误报复核可能较高 | 对词边界明确的语料，词项索引可能更直接；仍须实测 |

两者都可以采用候选超集加精确残余的设计，并对无索引数据扫描。不能允许 LIKE 使用保守候选，却要求 FTS 首版完全由索引精确求值，再据此得出 FTS 更难。指定分支的 Local MATCH 已为最小 FTS 提供求值与扫描基础，也不能重复计算为从零建设。

Tantivy 提供 docID-only 的 `Basic` postings、词项与布尔查询；去掉 ranking/phrase 后，两者可以使用相近的物理基础。具体落地仍须冻结依赖版本与 API，不能将库提供能力等同于已完成 TiFlash 集成。[IndexRecordOption](https://docs.rs/tantivy/latest/tantivy/schema/enum.IndexRecordOption.html)、[BooleanQuery](https://docs.rs/tantivy/latest/tantivy/query/struct.BooleanQuery.html)

因此，工作量结论按比较边界表达：面向通常包含语言与检索扩展的通用 FTS，本文 LIKE MVP 范围更小；仅比较上述最小 TiFlash 实现，两者接近，没有依据断言 LIKE 明显更容易；若计算完整 TiDB 产品交付，FTS 还要补第 7 节已确认缺失的 SQL 执行与协议链路。第 12.4 节评估的是已完成 ngram MVP 后的全栈增量，不是两套独立实现从零开始的难度排序。
