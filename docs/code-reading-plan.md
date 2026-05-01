# Havenask 代码阅读计划

## Context

读者已有搜索引擎背景，初次接触 havenask（阿里开源的大规模分布式搜索引擎，C++ 实现），希望在数小时内建立整体架构印象。本计划按以下顺序组织：

1. **第一步：架构图** — 看清楚 `aios/` 下 30+ 个模块如何分层、彼此依赖。
2. **第二步：流程图** — 跟踪两条核心数据流（查询、构建）和一条控制流（集群管理）。
3. **第三步：分模块深入** — 给出每个模块的"入口文件 + 关键类"清单，按需挑读。

阅读时只看头文件、`BUILD` 文件、关键 `.cpp` 的入口函数即可，不要陷入实现细节。

---

## 第一步：分层架构图

havenask 采用典型的"infra → 存储 → 数据结构 → 执行引擎 → 查询语言 → 集群 → 应用"分层。

```
┌────────────────────────────────────────────────────────────────────────┐
│  L6  应用入口 / 控制平面                                               │
│  ─ tools/hape/              Python CLI（hape start/create/...）        │
│  ─ havenask_app_interface/  havenask 主二进制 main.cpp                 │
│  ─ apps/facility/           build_service · swift（消息队列）· cm2     │
└────────────────────────────────────────────────────────────────────────┘
┌────────────────────────────────────────────────────────────────────────┐
│  L5  分布式调度 / 表生命周期                                           │
│  ─ hippo/                   资源调度（类 Mesos/YARN）                  │
│  ─ carbon/  libcarbon3/     滚动发布 / 服务编排                        │
│  ─ suez/admin               Admin 进程：表/分片/角色编排               │
│  ─ suez/worker              Worker 进程：心跳、Target/Current 状态机   │
│  ─ suez/table  suez/search  表加载、search manager 切流                │
└────────────────────────────────────────────────────────────────────────┘
┌────────────────────────────────────────────────────────────────────────┐
│  L4  查询语言 & 算子                                                   │
│  ─ sql/iquan/               SQL 解析 + 逻辑计划（Java Calcite + C++）  │
│  ─ sql/ops/                 SQL 物理算子：scan/join/agg/sort/calc/tvf  │
│  ─ ha3/                     旧版 HA3 查询协议（QRS、Searcher、rank）    │
└────────────────────────────────────────────────────────────────────────┘
┌────────────────────────────────────────────────────────────────────────┐
│  L3  执行引擎框架                                                      │
│  ─ navi/                    DAG 执行引擎（节点=Kernel，边=Data）       │
│  ─ suez_navi/               navi 与 suez 的胶水                        │
│  ─ suez_turing/             tensorflow-style 服务框架（biz、graph 服务）│
└────────────────────────────────────────────────────────────────────────┘
┌────────────────────────────────────────────────────────────────────────┐
│  L2  数据结构                                                          │
│  ─ matchdoc/                每文档评分载荷（slab 分配的列存）          │
│  ─ table/                   行/列表抽象，SQL 算子之间传递              │
│  ─ expression/              表达式求值（属性、函数、AttributeExpr）    │
│  ─ cava/                    JIT 脚本（用户自定义 ranker / function）   │
└────────────────────────────────────────────────────────────────────────┘
┌────────────────────────────────────────────────────────────────────────┐
│  L1  存储                                                              │
│  ─ storage/indexlib/        倒排/正排/KV/KKV 索引（核心）              │
│      ├─ index/   inverted_index, kv, summary, attribute               │
│      ├─ document/  Schema、Document、Tokenize                          │
│      ├─ framework/ Tablet、Segment、Version 生命周期                   │
│      └─ file_system/ 段文件、内存映射                                  │
│  ─ filesystem/ (fslib)      DFS 抽象（local/hdfs/pangu）               │
│  ─ memory/                  内存池                                     │
└────────────────────────────────────────────────────────────────────────┘
┌────────────────────────────────────────────────────────────────────────┐
│  L0  基础设施                                                          │
│  ─ autil/                   通用工具：StringUtil, OptionParser, ...    │
│  ─ alog/                    日志                                       │
│  ─ future_lite/             协程/异步                                  │
│  ─ kmonitor/                指标                                       │
│  ─ network/  protocol/      RPC、proto 定义                            │
│  ─ worker_framework/        进程骨架（pid、daemon、信号）              │
│  ─ unittest_framework/      测试基建                                   │
└────────────────────────────────────────────────────────────────────────┘
```

依赖方向：**上层依赖下层**。读代码时建议从 L0/L1 浏览基础概念，再跳到 L4/L5 看流程入口，按需向下钻。

---

## 第二步：核心流程图

### 流程 A：SQL 查询路径（QRS → Searcher → indexlib）

```
   Client (sql_query.py / HTTP)
        │
        ▼
   ┌─────────────────────────┐
   │ QRS 进程 (suez worker)  │   入口：suez/service/*ServiceImpl
   │  ─ TableServiceImpl     │   sql/rpc/  接收 SQL 请求
   │  ─ sql/rpc              │
   └────────────┬────────────┘
                │ SQL 文本
                ▼
   ┌─────────────────────────┐
   │ iquan: parse + plan     │   sql/iquan/cpp · sql/iquan/java
   │  ─ Calcite (Java)       │   生成逻辑/物理计划 JSON
   │  ─ PlanTransform (C++)  │   sql/ops/planTransform/
   └────────────┬────────────┘
                │ Navi Graph (kernels + edges)
                ▼
   ┌─────────────────────────┐
   │ navi 引擎本地执行         │   navi/engine/ ─ Graph, Kernel, Biz
   │  ScanKernel             │   sql/ops/scan/{NormalScanR,KVScanR,..}
   │  CalcKernel             │   sql/ops/calc/
   │  AggKernel SortKernel   │
   │  JoinKernel ...         │
   └────────────┬────────────┘
                │ 跨进程 RPC（远端 scan）
                ▼
   ┌─────────────────────────┐
   │ Searcher 进程 (suez)    │   navi/distribute/  跨节点 navi 子图
   │  Remote Scan / Lookup   │   sql/ops/remoteScan/
   └────────────┬────────────┘
                │ AttributeExpression / matchdoc
                ▼
   ┌─────────────────────────┐
   │ indexlib 索引读取        │   storage/indexlib/index/
   │  inverted lookup        │     inverted_index/posting/
   │  attribute / summary    │     attribute/  summary/
   │  kv / kkv               │     kv/  kkv/
   └────────────┬────────────┘
                │ MatchDoc 列表
                ▼
   ┌─────────────────────────┐
   │ 聚合 / 排序 / 投影       │   matchdoc/ + expression/
   │ → table 结构             │   table/
   └────────────┬────────────┘
                ▼
              Response (Arrow / proto)
```

读完这条链就完成"半个 havenask"。

### 流程 B：构建/索引路径（Source → indexlib 段文件 → Searcher）

```
   Source
   ┌──────────┐  ┌──────────┐  ┌──────────┐
   │ 文件     │  │ swift MQ │  │ SQL DML  │  (insert/update/delete)
   └────┬─────┘  └────┬─────┘  └────┬─────┘
        └─────────────┴─────────────┘
                       │
                       ▼
   ┌──────────────────────────────────┐
   │ build_service (apps/facility/)   │  全量/增量/实时构建器
   │  Processor → Builder → Merger    │
   └──────────────┬───────────────────┘
                  │ Document 流
                  ▼
   ┌──────────────────────────────────┐
   │ indexlib: Document → Segment     │  storage/indexlib/document/
   │  Tokenize, Build inverted/attr   │  storage/indexlib/index/*/
   │  Tablet Version 推进             │  storage/indexlib/framework/Tablet
   └──────────────┬───────────────────┘
                  │ 段文件
                  ▼
   ┌──────────────────────────────────┐
   │ DFS (fslib / pangu / hdfs)       │  filesystem/
   └──────────────┬───────────────────┘
                  │ Deploy 通知
                  ▼
   ┌──────────────────────────────────┐
   │ suez Searcher 加载新版本         │  suez/table/  suez/deploy/
   │  Target↔Current 状态机           │  suez/worker/WorkerCurrent
   └──────────────────────────────────┘
```

### 流程 C：集群控制平面（hape → admin → hippo → workers）

```
   Operator
       │
       ▼
   ┌─────────────────────┐
   │ hape (Python CLI)   │   tools/hape/ ─ start / create table / ...
   └──────────┬──────────┘
              │ 写 zk / 调 RPC
              ▼
   ┌─────────────────────┐
   │ suez admin          │   suez/admin/ ─ TableManager, RoleManager
   │  目标态生成         │
   └──────────┬──────────┘
              │ 调度
              ▼
   ┌─────────────────────┐
   │ hippo / carbon      │   hippo/ ─ master + slot
   │  资源分配 + 滚动     │   libcarbon3/ ─ rolling group
   └──────────┬──────────┘
              │ 启动 worker 进程
              ▼
   ┌─────────────────────────────────────────┐
   │ qrs worker / searcher worker / builder  │
   │  worker_framework + suez/worker         │
   │  心跳：Target/Current 模型               │
   └─────────────────────────────────────────┘
```

---

## 第三步：分模块阅读清单（按推荐顺序）

每个模块给出"入口文件（先读）"和"关键概念（找类名/搜索）"。**控制总时长**：每个模块 15–30 分钟扫读即可。

### 1. 入口和总骨架（先看，~30 分钟）
- `aios/havenask_app_interface/application/main.cpp` — 主二进制入口
- `aios/worker_framework/src/main/main.cpp` — Worker 进程骨架
- `aios/tools/hape/hape_libs/` — 控制 CLI 实现
- `aios/suez/worker/WorkerCurrent.cpp` — Target/Current 状态机（理解 havenask 集群心跳模型）
- 关键概念：`Target`、`Current`、`Heartbeat`

### 2. navi 执行引擎（核心，~45 分钟）
- `aios/navi/engine/Graph.h` / `Kernel.h` / `Biz.h`
- `aios/navi/distribute/` — 跨节点子图（理解远端算子）
- `aios/navi/example/` — 最小可读例子
- 关键概念：`Kernel`、`Resource`、`Data`、`GraphBuilder`、`Biz`、`NaviInstance`

### 3. SQL 算子层（~45 分钟）
- `aios/sql/ops/scan/NormalScanR.{h,cpp}` — 倒排扫描算子（最常用）
- `aios/sql/ops/scan/KVScanR.{h,cpp}` / `KKVScanR.{h,cpp}` — KV 路径
- `aios/sql/ops/calc/`、`agg/`、`sort/`、`join/` 各挑头文件浏览
- `aios/sql/iquan/cpp/` — 计划反序列化、变换
- 关键概念：`ScanBase`、`Collector`、`AttributeExpressionCreatorR`

### 4. matchdoc / table / expression（~30 分钟）
- `aios/matchdoc/MatchDoc.h` + `MatchDocAllocator.h` — 列存 slab 设计
- `aios/table/Table.h` — SQL 算子之间的数据载体
- `aios/expression/framework/AttributeExpression.h`
- 关键概念：`Reference`、`Field`、`MatchDocAllocator`

### 5. indexlib 存储（~60 分钟，最复杂）
- `aios/storage/indexlib/framework/Tablet.h` — 表的运行态
- `aios/storage/indexlib/framework/Version.h` / `Segment.h`
- `aios/storage/indexlib/index/inverted_index/` — 倒排（先看头文件）
- `aios/storage/indexlib/index/kv/` / `kkv/` — KV 索引
- `aios/storage/indexlib/document/` — Document/Schema
- 关键概念：`Tablet`、`Segment`、`Version`、`Builder`、`Reader`、`Posting`

### 6. suez 集群层（~30 分钟）
- `aios/suez/admin/` — 浏览 `BUILD` 找主类
- `aios/suez/worker/WorkerCurrent.cpp` — 已在第 1 步看
- `aios/suez/table/` — 表加载
- `aios/suez/search/SearchManagerUpdater.{h,cpp}` — search manager 热更新
- `aios/suez/service/TableServiceImpl.cpp` — 对外 RPC

### 7. build_service 构建侧（~20 分钟，可选）
- `aios/apps/facility/build_service/build_service/` 浏览 `BUILD`
- 关键概念：`Processor`、`Builder`、`Merger`、`RealtimeBuilder`

### 8. 基础设施（~15 分钟，按需查阅）
- `aios/autil/StringUtil.h`、`OptionParser.h`、`ThreadPool.h`
- `aios/future_lite/` — 协程/Future
- `aios/filesystem/` — DFS 抽象

### 9. 端到端示例（最后做，~30 分钟）
- `integration_test/sql/` — 实际 SQL 查询的 input/output
- 跑通 `docs/havenask_docs/sql/petool/localmode.md` 中的 hello world
- 配合 README 的 `hape start havenask` + `sql_query.py` 一遍

---

## 验证：读完后能回答的问题

如果计划落实到位，你应该能回答：

1. **进程视角**：QRS、Searcher、Builder、Admin 四类进程分别是什么二进制？怎么互相发现？
2. **查询视角**：一条 `SELECT * FROM in0 WHERE id=4` 经过 iquan、navi、indexlib 哪些类？
3. **存储视角**：indexlib 的 Tablet / Segment / Version 三层关系？倒排索引由哪些子结构组成？
4. **扩展视角**：要加一个自定义 SQL 算子，需要在哪里注册 Kernel？要加一个自定义 ranker，cava 怎么挂？
5. **运维视角**：hape 的 `start havenask` 在做什么？admin 如何向 searcher 推目标态？

---

## 关键文件一览（书签）

| 主题 | 路径 |
|---|---|
| 主入口 | `aios/havenask_app_interface/application/main.cpp` |
| Worker 状态机 | `aios/suez/worker/WorkerCurrent.cpp` |
| Navi 引擎 | `aios/navi/engine/Graph.h`、`Kernel.h` |
| SQL 扫描 | `aios/sql/ops/scan/NormalScanR.cpp` |
| MatchDoc | `aios/matchdoc/MatchDoc.h` |
| indexlib Tablet | `aios/storage/indexlib/framework/Tablet.h` |
| 表服务 RPC | `aios/suez/service/TableServiceImpl.cpp` |
| hape CLI | `aios/tools/hape/hape_libs/` |
| 集成测试 | `integration_test/sql/` |
