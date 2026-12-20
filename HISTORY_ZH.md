# Asuna Memory System — 历史版本变更日志

本文档包含当前版本之前所有版本的升级指南和变更日志。

最新版本请参阅 [README_ZH.md](README_ZH.md)。

---

### 从 v3.1.1 升级到 v3.1.2

v3.1.2 是一次定向补丁修复版本，解决 DashScope `qwen3.7-text-embedding-flash` 响应字段双轨命名（`text_index` vs `index` + `"type":"text"`）导致的整批嵌入失败问题。

**升级步骤**：替换二进制；**无 schema 迁移**（`user_version = 6` 不变）。如之前因 `missing field 'text_index'` 产生无向量轮次缺口，执行增量 `asuna-memory rebuild`（无需 `--full`）即可补齐。多写者版本下界仍为 **`>= v3.1.0`**。

**v3.1.2 变更摘要：**
- **DashScope 双索引字段兼容解析（`src/embedder/api.rs`）**：`DashScopeEmbedding` 改为 `text_index: Option<usize>` + `index: Option<usize>`，通过 `resolved_index` 统一解析；同时出现且相等则放行，冲突或皆缺失则显式报错，并保留严格的 `0..N` 全排列、重复索引、维度与 L2 归一化校验（避免 `#[serde(alias = "index")]` 在双字段共存时报 `duplicate field`）。
- **回归测试（`src/embedder/api_tests.rs`）**：新增 7 项单元与本地 mock HTTP 测试，覆盖经典 `text_index`、`qwen3.7-text-embedding-flash` `index` + `"type":"text"`（含中文聊天文本）、同批混用、双字段同值/冲突、双字段皆缺失。
- **文档（`for_ai.md`）**：更新 §3.2 DashScope 双索引解析语义，并在 §7 故障排查新增 `M`（`missing field 'text_index'`）与 `N`（`doctor` `timeout: connect` IPv6/`socks*` 排查）。

### 从 v3.1.0 升级到 v3.1.1

v3.1.1 是一次补丁修复版本，完成全量代码复核修复、并发与安全加固、Hermes 插件写入可靠性增强，并清零全部 38 项 SonarCloud 问题。

**升级步骤**：替换二进制；**无 schema 迁移**（`user_version = 6` 不变）；从 `v3.1.0` 升级无需执行 `rebuild --full`。多写者版本下界仍为 **`>= v3.1.0`**。

**v3.1.1 变更摘要：**
- **L1 管道与有界记忆**：在 `retain_live_stored` 中排除自取代驱逐 tombstone，避免干扰实时去重；清理已落盘 tombstone 时同步删除孤儿 `entities` 引用；`MEMORY.md` 读取遇非 `NotFound` 错误改为 fail-closed；`write` 增加事务内 DB 容量校验，`update` 补齐事务内活跃行替换、C2 扫描、去重、容量与审计计数；修复 `reconcile` 被取代前驱的 tombstone 处理；`write_state::registry_key` 改为规范化最深已存在祖先路径；`graph_integration::ensure_atom_entity_exists` 增加归属校验；`security.rs` 增强混淆 `new instruction:` 变体检测。
- **存储、FFI、重建与回填**：`fts5_ffi.rs` 在 FTS5 分词器注册失败时通过 `Box::from_raw` 回收内存；序列化失败时避免留下 0 字节孤儿 `.jsonl`；加固 `rebuild` `preserve_fresh_sessions`（并发删除不复活、`(Some, Some)` stat 检查、`is_file && is_contained_in_dir`）；Phase 2 向量回填跳过空白预览、遇 401/403 立即中止、增加 3 次失败熔断器并跳过空事务；`sqlite-vec` KNN `top_k` 钳制至 `4096`；收紧 `db_migrations`/`db`/`db_vec` 读快照与 `user_version` 单调性；修复 `overwrite` `turn_count` 为实际插入行数。
- **CLI、MCP、HTTP、配置与嵌入客户端**：`doctor` 在 `PRAGMA integrity_check` 失败时 fail-closed（记录诊断错误并跳过 `--fix`/`--split-entries` 写入）；MCP `rebuild_index` 在退出时干净 join 后台线程并用 `OnceLock` 缓存工具名；MCP schema 为 `save_session.turns`（`1..=1000`）与 `graph_assert.triples`（`1..=200`）补齐 `minItems`/`maxItems`；HTTP 中间件脱敏非 JSON `5xx` 响应体；`search` 增加确定性二级排序 `(created_at DESC, id DESC)`；`config.json` 配置 `gateway.api_key` 但 `auth_enabled: false` 时发出告警；DashScope 完整路径 URL 去除尾部 `/`；`http_client` 重试 `BrokenPipe`/`Interrupted`。
- **Hermes 插件**：`_CAPTURE_TIMEOUT = 30s`，capture 与 `memory_save` 均自动生成 UUID `batch_id` 并在 HTTP `503`/超时时最多重试 2 次；`requests.Session` 初始化纳入异常保护，`_flush_captures` 使用单调时钟截止时间；`ams.json` 忽略空白 `gateway_url`；增加非 `str` 轮次守卫与非法 `session_id` 告警。
- **代码质量（SonarCloud）**：清零 Rust、Python、Dockerfile 与 shell 入口脚本共 38 项存量 SonarQube 问题。

### 从 v3.0.0 升级到 v3.1.0

v3.1.0 是一次并发 + 构建正确性版本：让同一 profile 支持**多个并发写进程**（1 个 systemd gateway + N 个按会话 MCP `serve` + CLI），修复 v3.0.0 发布构建环境引入的**无 AVX CPU 上 SIGILL**，并调优 DashScope qwen3.7 嵌入批量。

**升级步骤**：替换二进制；**无 schema 迁移**（`user_version = 6` 不变）；仅迁移 pre-v3.0 向量索引时才需 `asuna-memory rebuild --full`。同一 profile 的全部并发写进程必须 >= v3.1.0 且共享 `embedding.dimensions`；网络文件系统仍被禁止（SQLite WAL）。注意下文 Overwrite 失败契约与 `/capture` BUSY→503 变更。

**v3.1.0 变更摘要：**
- **跨进程多写者（红线 8 由"每 profile 单写者"改写为"支持多写者"）**：Overwrite（`save_session`/CLI import）改为事务外预写 JSONL、事务内 rename（staged-rename），预写/rename 失败原子回滚 DB；Append 本就事务内写 JSONL。`rebuild --full` 新增 **preserve-fresh**：rebuild 窗口内被并发写者触及的会话按 DB 水位 + parse 时文件水位 re-stat（封死 BEGIN 跨 t0 竞态）+ 窗口内新建会话的文件存在性复检予以保留，不丢已提交 turn、图谱溯源不被置 NULL。`.md` 渲染（MEMORY.md/USER.md）改为在稳定兄弟锁文件 `<name>.md.lck` 的跨进程 flock 下从 DB 重渲染（绝不锁 `.md` 本身），进程内 `write_lock` 先行，并成文两条锁序红线（打开的写事务内不取 flock；gateway `Arc<Mutex<Db>>` 下不取 `.md` 锁，flush 读边除外）。被驱逐 atom 留自取代 tombstone（仅当被驱逐内容已离盘才清理），`doctor --fix` 不再复活它们造成永久容量免疫。启动 vec 回填取非阻塞 `backfill.lock` 成本守卫（竞争即跳过、特殊 FS 降级无守卫），gateway 与 MCP 共享按进度终止的 drain 循环。`/capture` 遇 SQLITE_BUSY/LOCKED 最多重试 2 次后映射 **503**（可重试）。GAP-4 pre-U5 legacy 双重迁移事务内复检；GAP-G 窄 seq 竞态仍文档化接受。
- **SIGILL / 无 AVX 构建基线修复**：v3.0.0 linux-x64 发布时 `ubuntu-latest` 已滚到 Ubuntu 26.04，其 amd64v3 包变体使 GCC 默认 `-march=x86-64-v3`；内嵌 SQLite/sqlite-vec C amalgamation 继承无守卫 AVX2，在无 AVX 的 CPU 上于 `openat(memory.db)` 之前 SIGILL（exit 132）。CI/release 现钉 `ubuntu-24.04` 并设 `CFLAGS_x86_64_unknown_linux_gnu="-march=x86-64"`，新增**无 AVX 回归门禁**（钉死 debian:trixie 容器内 qemu-user >= 9.0、`-cpu qemu64`、CPUID 自检、rc=139 模拟器损坏金丝雀）与 release `no-avx-gate` job（失败即阻断发布）。
- **嵌入批量与端点**：DashScope `qwen3.7-text-embedding` / `-flash` 原生格式请求 `batch_size` 钳到 20（text-embedding-v3/v4 仍 10）；业务空间域名 `*.maas.aliyuncs.com` 自动识别为原生格式；README/for_ai 示例改用 `qwen3.7-text-embedding-flash`（默认 1024 维）。

### 从 v2.7.3 升级到 v3.0.0

v3.0.0 是一次重大架构升级版本：彻底移除本地 ONNX Runtime 推理（~308 MB 模型与动态库发现），锁定 **1024 维在线嵌入 API** 与逐向量 absmax INT8 量化，删除休眠死代码 `Skill Memory`，全链路加固存储事务/安全扫描/异步并发，全面提升 FTS5 多词检索与 L1–L5 混合召回质量，合并批处理管道 LLM 调用，并完成核心大文件模块化拆分与 `ApiError` 类型化改造。

**升级步骤**：替换二进制；若 `config.json` 中显式配置了非 `1024` 的 `embedding.dimensions`，请改为 `1024`（或删除该字段以使用默认值）；若需语义/混合检索，请确认已配置 1024 维在线嵌入（`embedding.api_url` + `embedding.api_model` + `AMS_EMBEDDING_API_KEY`）；对已有历史 `memory.db` 的环境，请执行一次 `asuna-memory rebuild --full` 以按 absmax INT8 重新编码向量索引。
- **FTS5 分词器升级（`jieba-rs 0.11` 与 Schema `v5/v0 → v6`）**：升级后首次可写启动（`gateway` / `serve` / `doctor` / `search`）会在同一个 `IMMEDIATE` 事务内原子重建 L0 `turns_fts` 与 L1 `bounded_memory_fts` 并将 `PRAGMA user_version` 升至 `6`（同时覆盖 `v5` 库与 v2.4–v2.7.3 的 `user_version == 0` 历史有表库）。`asuna-memory sql` 使用严格只读连接且不触发迁移，升级后若需通过 `sql` 查询全文索引，请务必先运行一次 `asuna-memory doctor`。此外 `rebuild --full` 仅重建 L0 `turns_fts` 与向量索引，**不会触碰 L1 `bounded_memory_fts`**（L1 由上述 `v5/v0 → v6` 迁移负责）。分词变化方面，`jieba-rs 0.11` 将 `.` / `_` / `-` 连接的 ASCII 串（如 `asuna-memory`、`v3.0.0`、`config.json`、`bounded_memory_fts`）保留为完整单词，纯中文分词结果不变；内联 `JiebaTokenizer` 的许可与出处见 [NOTICE.md](NOTICE.md) 与 [LICENSES/sqlite-simple-tokenizer-MIT](LICENSES/sqlite-simple-tokenizer-MIT)。
- **MSRV 升级（`1.88 → 1.89`）与 SQLite 引擎升级（`rusqlite 0.43.0` / 内嵌 SQLite `3.54.1`）**：源码构建现要求 **Rust 1.89+**（`Cargo.toml` `rust-version = "1.89"` 与 Docker builder `rust:1.89-slim-bookworm`），以满足 `rusqlite 0.43.0` 的编译器底线；FTS5 v2 tokenizer FFI 垫片已在 `src/index/fts5_ffi.rs` 内联并完成空串/异常安全硬固（移除 `rusqlite-ext` 依赖）。

**⚠️ Breaking changes：**

1. **彻底移除本地 ONNX Runtime 与 `model-download`**：删除 `ort`、`libloading`、`tokenizers`、`ndarray`、`model-download` 命令、`ORT_DYLIB_PATH`、`ASUNA_DEV_ROOT`、`libonnxruntime.*`、`onnxruntime.dll` 与 `~/.asuna/models/` 加载路径。未配置在线嵌入 API 时自动降级为纯关键词检索。
2. **`embedding.dimensions` 锁定为 `1024`**：启动加载显式配置非 `1024`（如原本地模型 `768`）的配置文件会直接报错，提示改为 `1024` 并执行 `asuna-memory rebuild --full`。废弃字段 `model_path` 保留为静默兼容忽略项。
3. **Absmax INT8 向量量化**：`quantize_to_int8` 由固定范围线性裁剪改为逐向量最大绝对值缩放（`127.0 / max_abs`），在 cosine 度量下恢复满 8-bit 动态范围。旧向量索引升级后需运行 `asuna-memory rebuild --full`。
4. **移除休眠模块 `Skill Memory`**：彻底删除 `src/memory/skill.rs` 及相关导出与文档描述。
5. **REST `/graph/*` 与多跳 `/search` 强制执行 `graph.enabled`**：配置 `graph.enabled = false` 时返回 `403 Forbidden`（与 MCP `graph_*` 工具行为对齐）；`/recall/*node_id` 支持通配未编码路径；`POST /graph/assert` 同时兼容数字与字符串 `confidence`。
6. **发布包瘦身与 Windows 压缩包改名**：Release 产物改为二进制 + `NOTICE.md` + `LICENSES/` 与 `SHA256SUMS.txt` 校验文件（不再随包分发 ONNX 动态库），Windows 压缩包改名为 `asuna-memory-windows-x64.zip`。
7. **网关 Auth 提醒（源自 v2.7.0，面向 v2.6.x 升级者）**：非空 `AMS_GATEWAY_API_KEY` 依然隐含启用 auth；如确需仅本机禁用鉴权请显式设置 `AMS_GATEWAY_AUTH_ENABLED=false`。
8. **更严格的校验与错误契约（v4 审查加固）**：此前被静默钳制/容错/接受的输入改为显式拒绝：
   - REST `/graph/neighbors`：`limit` 超出 `1..=200` → `400`（原静默钳制）；空/纯空白 `entity` → `400`（原 `200` 空结果）。
   - REST `/search`：非法 `role` → `400`（原 `200` 空结果）；纯空白 `entity` + 合法 `query` 回落 text search（原 `400`）；`entity` 与 `query` 双非空时 multi-hop 优先，被忽略的 `query` 记录 warn。
   - REST `/recall`：`top_k=0` → 严格空响应（含 L3–L5，原仅跳过嵌入）；`max_tokens` 上限帽 `1_000_000`。
   - REST `/offload`、`/session/end`：坏 JSON 形状 → `400`（原 axum `422`）；`Content-Type` 严格 `application/json`（拒 `+json` 后缀，与 `/capture` 一致）。
   - CORS：auth 启用且 `gateway.cors_origins` 为空时默认收窄至 localhost 来源（原 `Any`）；loopback 判定覆盖全 `127.0.0.0/8` 段与 `::1` 全部写法。
   - MCP：未知工具名 → 协议层 `-32602`（原 `content` + `isError`）。
   - CLI：`search --mode` 未知值 → 报错（原静默回落 `hybrid`；`vector`/`fts` 别名保留）；`import` 拒绝跨 profile 文件与坏轮次时间戳（原静默接受）。
   - `validate_session_id` 拒绝 `':'`（原放行）。
9. **追加契约与校验加固（M9 53 项审查）**：
   - `embedding.batch_size` 上限帽 `1..=1024`（原 `>= 1`；DashScope 仍自动钳位到 `10`）。
   - CORS 在全部配置下显式放行 `Authorization`、`Content-Type` 与 `X-API-Key` 请求头（修复带鉴权请求的浏览器预检拒绝）。
   - REST `relation_filter`（`/search` 多跳）与 `rel_type`（`/graph/neighbors` 及 MCP `graph_neighbors`）上限 `1000` 字符（超限返回 `400` / 报错）；多跳 `/search` 尊重显式 `top_k`；`/recall` 对 `max_tokens=0` 短路；`/session/end` 优雅停机期间返回 `503`；`/persona` 跳过仅含注释头的 `USER.md`。
   - MCP 以 `-32700` 拒绝非法 UTF-8 帧、以 `-32600` 拒绝浮点 `id`、拒绝空白 `graph_path` `src`/`dst`，并对非 null `id` 的 `notifications/initialized` 返回 `-32601`（`id` 缺失/为 `null` 时保持静默）。
   - CLI `list-profiles` 零写入/零建库副作用；`import` 拒绝空 turns 并对不安全轮次记录 L0 `audit_log` 审计标记；`search` 拒绝空/纯空白查询；`sql` 使用引号/反引号/方括号/注释感知的单语句词法器，拒绝非关键字前缀查询（如 `'select' 1`），并放行只读 `PRAGMA integrity_check`/`quick_check`/`data_version`；`doctor` 诊断出错时以非零码退出。
   - `validate_session_id` 拒绝纯空白字符串。

**v3.0.0 变更摘要：**

- **M1 — 统一 1024 维在线嵌入架构**：移除全部本地 ONNX 依赖；无锁 `LazyEmbedder`（`EMBEDDING_DIMENSIONS = 1024`）；嵌入 API 客户端超时/禁重定向/32 MiB 上限/DashScope `compatible-mode` 识别修复/批返回全排列校验/`Config::validate()` 强校验。
- **M2 — 安全漏洞清零与边界加固**：分别强化 `validate_profile_id`（字符集 + Windows 保留设备名拦截）与 `validate_session_id`（长度/控制字符/路径/冒号门禁）；JSONL 清理与 `/offload` 强制 Canonical Containment 防护；`security.rs` 剥离 BiDi/Unicode Tag 不可见字符 + 全角归一化 + 凭据脱敏；**写侧 `scan_content` 扩展至 L2 场景、L3 `persona.md`、L4/L5 文档与 `reconcile_fix`**（L0 会话轮次保持原文落库 + `audit_log` 审计标记）；LLM prompt XML 不可信数据定界与插件召回转义；`cmd_sql` 只读 SQLite Authorizer 授权白名单；常量时间 Bearer 鉴权与严格 localhost CORS。
- **M3 — 存储、图谱与有界记忆正确性**：`Db::immediate_tx()` RAII 写事务与毒化自动回滚；`user_version = 6` 迁移（v3.0.0 内由 3 → 4 加入 NULL preview 触发器守卫、→ 5 加入 `capture_dedup` 幂等表、→ 6 在单事务内随 `jieba-rs 0.11` 原子重建 `turns_fts` 与 `bounded_memory_fts`）、窄化更新触发器与索引补全；`util::atomic_write` 统一原子写；覆盖保存 `remap_session_turn_refs`；图谱有界 BFS 与 `MAX_VISITED_NODES=10_000`；清理 `BoundedMemory` 删除/拆分 FK 问题并彻底移除 `src/memory/skill.rs`。
- **M4 — 异步并发、协议契约与 DevOps**：网关阻塞处理器与启动分块回填全部迁移 `spawn_blocking`；新增 60s 请求超时、优雅停机、`/session/end` 会话去重与并发信号量（`MAX_CONCURRENT_PIPELINES = 4`）、锁外 `MEMORY.md` 刷盘；MCP JSON-RPC 2.0 严格校验与 `ping`/通知静默；Hermes 插件单 FIFO 有界队列（128）+ 线程隔离 `requests.Session`；CI 引入 hash-locked pip 依赖（`S8544`），Release 提供 `SHA256SUMS.txt` 纯二进制压缩包。哈希钉定的 Python `requests` 升级至 2.32.4，修复 CVE-2024-47081（.netrc 凭据经 URL userinfo 泄露）。
- **M5 — 检索质量与 LLM 吞吐跃升**：`build_safe_fts_query` 安全多词 FTS5 与 `OR` 降级；L1 接入 `bounded_memory_fts` + `vec_bounded_memory` RRF 混合召回；L0 接入 `turns_fts` 与纯标点 `LIKE` 兜底；L3 多行画像串联与 1200 字符 / 40% 预算保护；L2 时间窗过滤；Phase 1 无锁读取 JSONL 完整对话（4000 字符上限）；准入 `score_batch`、L4 `generate_all`（3→1）、L5 `predict_all`（2→1）批处理 JSON + 单项回退；L2 复用 Phase 3 原子向量。
- **M6 — 模块化重构与 v3.0.0 发布**：拆分 6 个超长单文件（`config/`、`memory/l1/`、`service/pipeline/`、`growth/bounded_memory/`、`mcp/tools/`、`transport/http/`）并引入 `ApiError: IntoResponse`；抽取共享 `recover_poison`、`dirs_home`、`VALID_ROLES`、`SearchMode::from_str`；清理 `memory/mod.rs` 全局 `#[allow]`；同步 Cargo/Hermes 清单与 `tests/doc_truth.rs`。
- **M7 — 审查驱动加固（v4 代码审查）**：闭合 v4 代码审查全部 21 条 Warning + ~160 条 Minor（独立对抗性复审 21/21），并进一步实现剩余项（A1–A5、B9、C12/C13）、核验 B6 spec-safe、文档化 C10 取舍。数据完整性：`rebuild --full` 现重编码 atom 向量（absmax INT8，兑现升级指引）；JSONL append 撕裂写经 `set_len` 回滚（Windows 重新打开 write 句柄）；CRLF 内容入口归一 + `reconcile_fix` 对称 + 分隔符守卫内部归一 + 历史坏行检测面归一——`doctor --fix` 收敛不制造重复；`/capture` 新增可选 `batch_id` 幂等键——同 `(session_id, batch_id)` 重试返回首存 `turns_saved` 不重复追加（缺省向后兼容），闭合 W4.3 超时重试重复 turn。正确性：`max_tokens` 上界帽 `1_000_000` + `saturating_mul` 防溢出；admission 在 LLM 网络宕机时降级 `utility=0.5` 保留记忆（不再整会话丢 L1）；admission `score_batch` 改 `id` 锚点，置换/重复/越界 id 直接 bail，旧平铺数组兼容回退（A5）；`/recall` L0 turns 查询失败降级 warn + 空，单层失败永不整体失败（A4，与 L1–L5 同 posture）；LLM 重试尊重 `Retry-After`（delta-seconds，30s 帽，与 embedder 对齐）（B9）；全零/非有限向量两条批量写入路径守卫；FTS 回填事务内 delete-all 再插幂等；rebuild turn 时间戳回退改 warn + `stats.errors`；Phase 1 文件解析移出写事务（锁跨度 O(写)）；增量检测/doctor 改用轻量流式 `read_session_summary`。性能：`/recall`、`/search` 改 `Bytes` 提取器 + blocking 池内 serde 解析（与 `/capture`/`/offload`/`/session/end` 一致）——W5.1 worker 独占取舍已消除（A3）；`/recall` 经进程内缓存预载 L4/L5/persona 文档（按 memory-dir 键 + 逐文件 `(mtime, len)` 签名），任一文件变更或 7 天新鲜度门过期即失效（C13）；覆盖保存 `remap_session_turn_refs` 用 `json_each` EXISTS 下推预筛命中行（改写权威仍在 Rust 侧）（C12）；`scan_content` 安全覆盖优先于快速预筛早退（安全 > 性能，受网关 10MB body 限流上界约束）——已接受并文档化的取舍（C10）。安全：`wrap_untrusted_data` 泛化转义属性型结束标签（`</tag foo>`、`</tag/x>`、`</tag//>`），非 ASCII 名字延续（如 `</user_data中文>`）按 HTML5 tag-name state 构成不同标签名——spec-safe 非缺口（B6）；`memory_*` 工具 `session_id` 经 `validate_session_id` 校验；persona 文件 IO 区分 `NotFound`（warn）与真实错误；tower 层 `408`/`413` 响应体改写为 JSON 错误契约。契约/可观测性：MCP 未知工具名返回协议层 `-32602`；multi_hop 节点上限命中现返回响应 `truncated` 标志（并记录 warn）——W5.4 闭合，不再仅日志；atom 重嵌入缺口校验；`audit_log` append-only 无自动保留列为运维红线。测试：M7 当时为 715 单元 + 7 doc_truth Rust 与 66 pytest（已被下方 M8 取代）。

- **M8 — 独立全面复审与修复（44 项发现）**：对 v3.0.0 全树做 10 簇全新实读（不依赖任何既往审查报告），发现 7 Critical / 25 Warning / 12 Minor，现已全部修复并补复现测试。**静默数据丢失（Critical）：** 普通 `rebuild`（不止 `--full`）在 conversations 目录缺失/为空时清空整个索引并把图谱溯源置 NULL，单个不可读 JSONL 文件还会销毁该会话仍然正确的 DB 行——Phase 1 现在在 DB 非空而语料缺失/为空、或损坏文件**连 header 都不可解析**（会话身份未知）时拒绝清表；其余情况清表改为 **scoped**——中间行损坏的会话其 DB 行/向量/图谱溯源原样保留，其他会话照常重建，保留会话的 FTS posting 在 `delete-all` 之后按显式 rowid 补回（remap 无需改动：它按 `(session_id, seq)` join 当前 turns，保留行 id 不变自然映射到自身）。一个坏文件不再能阻塞所有其他会话的索引；嵌入 API 配置了但不可达时丢弃整会话 L1 原子，违背文档承诺的 vectorless persistence——失败原子现在以零向量入库并由启动回填重嵌入；`/capture` 在 JSONL 真相源追加失败时仍返回 `200` 并永久烧掉 `batch_id`——追加现在与 DB 写入同事务，失败整体回滚并返回 `500`（重试安全）；`memory_remove` 删除演化链链头会让被否定的前驱复活——现在级联删除被取代链（仍被其他活行取代的前驱保留）；Append 只按 DB 分配 `seq`，`delete-turn`（保留 JSONL 行）之后新 turn 复用已存在 seq，被 `rebuild` 的"保留先见者"去重销毁——分配现在取 `max(DB, JSONL)`；MCP 后台重建线程删除其事务外快照之后提交的行——重建 Running 期间拒绝写类工具；JSONL 残缺尾行使整会话文件永久损坏——追加前先截回最后一个完整行（完整但缺结尾换行的末行会被保留而非截断），且 `read_session` 容忍**末行**残缺，一个 SIGKILL 残行不再卡死所有 rebuild；JSONL 追加成功而 DB COMMIT 失败时，这一批留在真相源却不在 DB，同 `batch_id` 重试会以更高 seq 再追加一份，而 `rebuild` 只按 seq 去重 → 两份都被索引——Append 现在检测整批重放（尾部 N 行与入参整批按序逐条全等，比 role/content/ts），**且仅在文件领先于 DB 时**才认定——这个组合才是 COMMIT 失败的特征；用户合法连发两次相同批次时两侧相等，仍须正常追加两次。命中重放则复用已有 seq 区间并跳过追加。判据刻意收窄，合法的相同 turn 仍会入库；且只比对文件字节：SQLite 不保证 COMMIT 类错误后事务已自动回滚，任何以 DB 状态为前提的补偿都不稳健。**正确性：** 重复会话替代文件写入 0 行时回滚保存点；`stats.errors` 非空时 `rebuild` 以非零码退出；rebuild 不再把 `sessions.updated_at` 戳成 now（改用 JSONL 派生的 `end_ts`，UPSERT 保留 `created_at`），升级必跑的 `rebuild --full` 不再误触发全量 L3/L4/L5 重生成；空/纯空白 `data_dir` 被拒绝，不再静默把数据树搬到进程 CWD；`.md` 刷盘失败不再丢弃未落盘快照；`memory_provenance` 与其他读取面同口径排除已取代行与 scenario 行；`memory_update` 刷新派生实体镜像并删除新内容已不再陈述的 `mentions` 边；LLM JSON 解析在首个围栏不匹配时落回平衡跨度扫描；L1 抽取在单个原子畸形时保留其余好原子；L4/L5 部分批量载荷使用已返回档、缺失档逐档回退（不再饿死）；部分空白的 persona 保留旧节而非用空文本覆盖；`/session/end` 不再前移已记录的 `end_ts`。**图谱：** multi-hop 与 `graph_path` 按预算截短的 slice 取邻接却吸收整个 chunk（静默丢弃原子/子图且 `truncated:false`）——两者现在只吸收 slice 并上报截断，含帽恰好在层末触达的情形；`/graph/neighbors` 新增 `truncated` 且边查询加 `ORDER BY`（此前节点帽返回任意扫描顺序子集）；`graph_path` 结果带 `truncated`，使 `found:false` 可与"搜索被截断"区分；session 实体键改为无损（不折叠大小写/空白）并按"先精确后规范化"解析，`Sprint-1` 与 `sprint-1` 不再合并成同一节点；原子存活探针改查 `bounded_memory` 而非 `entities`（`atom_<n>` 命名空间可被抽取名抢占）；邻居/原子累积改为插入即去重。**安全：** 组合附加符（含小写化 `İ` 产生的 U+0307）不再绕过注入扫描；PEM 检测与脱敏大小写无关；`sanitize_url_for_log` 在密码含裸 `/` 时也剥离 userinfo；CORS origin 归一大小写；`CatchPanicLayer` 置于 CORS 内层，panic 响应保留 CORS 头。**契约与健壮性：** 所有非 JSON 错误体（提取器 `400`、`404`、`405`、`415`）统一改写进 JSON 错误契约；优雅关闭在 **serve 返回之后**有界等待（25s）在途 post-session pipeline（放进 axum 的 signal future 会推迟关闭本身），不再丢弃已承诺的工作，随附 compose 设 `stop_grace_period: 40s`；存活检查的 `IN` 列表按 500 分块；中文查询按 jieba 切词用于 **OR 回退**（与索引分词器同口径），使非邻接中文多词查询可命中——AND 主查询有意保持整串 phrase，因为索引侧丢弃停用词而该词表未公开导出，把子词 AND 起来会让任何含停用词的中文查询恒返回 0 行；CLI `search` 省略参数时读 `config.search.*`；`sql` 接受带前导注释的只读查询并拒绝多语句输入；`export` 容忍 NULL preview；`atomic_write` 不再删除非本次创建的临时文件。测试：754 单元 + 7 doc_truth Rust 与 68 pytest 全绿；检索基准 Success@5 1.000 / MRR 0.833（已被下方 M9 取代）。

- **M9 — 多维度代码审查全量修复（53 项发现）与终态模块化**：多维度全树实读发现 10 Critical / 29 Warning / 14 Minor，现已全部修复并补回归测试（53/53 跨模型 Step-3 重审 PASS）。**Critical（`C1`–`C10`）：** 全部 CORS 配置显式放行 `Authorization`/`Content-Type`/`X-API-Key`（`C1`）；`cmd_sql` 引号/反引号/方括号/注释感知单语句词法器（`C2`）；`graph_link_entity` 删除前先解析 `old_canonical`（`C3`）；`reconcile_fix` DB-only 多条目拆分在刷盘前合并 `.md`-only 条目（`C4`）；`trailing_batch_replay` 增加 `first > db_max_seq` + 连续 `seq` 校验（`C5`）；`stale_files` 清理推迟到事务提交之后（`C6`）；原子 `(gen, full)` 未刷盘快照与规范化 256 条目注册表（`C7`）；MCP 共享 `exec_lock` 协调后台回填与 `RebuildJob`，含停机轮询 + `Drop` join（`C8`）；`sanitize_url_for_log` 严格 URI authority 解析（Rust 与 Hermes 插件同步）（`C9`）；`unix_ms_to_iso` 在 `MAX_UTC`/`MIN_UTC` 附近防溢出（`C10`）。**正确性、存储与 FFI：** 单 `IMMEDIATE` 事务 FTS schema 迁移与 `OnceLock<Result>` sqlite-vec 注册（`W19`）；`open_readonly` 放行只读 `PRAGMA data_version`，使 FTS5 `integrity_check`/`quick_check` 成功（`W6`）；`fts5_ffi` 将 `extended_code == 0` 映射为 `SQLITE_ERROR`（`W7`）；`db_backfill` 批量长度校验（`W8`）；`batch_size` `1..=1024` 与防溢出 rebuild 分批（`W9`）；2 参 SQL `TRIM` 保留 tab/CR/LF 守卫（`W10`）；`USER.md` 仅注释头回退与 `/graph/assert` 解析后规范名 + 错误传播（`W11`）；`list-profiles` 零副作用（`W12`）；空白 `session_id` 拒绝与路径含 `@` 的 URL 脱敏（`W13`）；16 MiB 残缺尾行扫描上限保护完整 `SessionHeader`（`W14`）；`is_loopback_url` 与 `LlmClient` URL/错误截断（`W15`、`W21b`）；`PRELOAD_CACHE` 锁内签名校验、`consolidation` mtime `.min()`、CRLF persona 头剥离（`W16`）；图谱 `cap + 1` 精确截断探测与概念节点屏蔽 `memory_atom_id` 传播（`W17`）；`superseded_chain` 自环守卫与 `frontmatter`/`rrf` 边界修复（`W18`）；L2 fail-closed 存活场景 ID（`W21c`）；`doctor` 诊断出错非零退出（`M8`）。**安全与 DoS：** `scan_content` 覆盖 `+`/`#`/`—` 分隔符、NBSP `Bearer`、deprecated/interlinear 不可见码点与 PGP 私钥块（`W22`）；配置结构体 `fmt::Debug` 脱敏（`W23`）；`offload` 符号链接安全 `task_dir` 创建（`AlreadyExists` 竞态修复）+ `atomic_write` Unix `0o600` 与临时文件碰撞重试（`W24`、`M5`）；`JsonBytes` pre-body 提取器在缓冲 10 MB 前检查 `Content-Type`、`graph.enabled` 与停机状态 + `relation_filter`/`rel_type` 1000 字符上限（`W25`）；`/session/end` 停机 `503` 并等待回填 `JoinHandle`（`W20`）；MCP 严格 UTF-8 `-32700`、浮点 `id`、非 null `id` 通知 `-32601`（`W21a`、`M4`）；`ureq 3.5` `timeout_resolve`、SOCKS 环境警告脱敏、永久 IO 与代理 `403`/`407` 不重试分类（`W3`、`W4`）。**性能、模块化与 DevSecOps：** L1 查重 KNN 向量预筛与量化漂移证书（`W26c`）；单遍 JSONL append 扫描（`W27a`）、零克隆 embedder 序列化（`W27d`）、`/capture` 时间戳单次解析（`W27c`）、`/search` prepared `IN` 与无 embedder / `max_tokens=0` 快速路径（`W26a`、`M10`）；轮转式 FTS OR 词条预算（`W28`）；`M14` 将 4 个超大文件拆分为 `<500` 行子模块（`memory/l1/plan/{store,embed}.rs`、`graph/query/{neighbors,path}.rs`、`short_term/offload/quota.rs`、`growth/bounded_memory/{write_state,mutations}.rs`）并将 `dedup.rs` 并入 `append.rs`；清除全部过时 `capture_handlers` 引用（`W29`）；Release 压缩包与 Docker 运行时镜像随附 `NOTICE.md` + `LICENSES/`（`W1`、`M1`）；`docker/entrypoint.sh` 向 `doctor` 转发 `--config`/`--profile`（`W2`）；Hermes `provider.py` `_resp_json_dict` 守护与 `_session_id_lock`（`M9`）；消除并行 `tracing-core` `Interest::never()` 测试抖动。**测试与基准：** `920` Rust 测试（`892` lib + `10` `characterization_37` + `4` `differential_harness` + `7` `doc_truth` + `7` `format_compat`，`3` ignored）+ `77` pytest 全绿；`rustc 1.89.0` MSRV 检查通过；真实库 5 场景升级演练（`integrity=OK`、`fts=jieba`、`vec=int8[1024]+cosine`）与差分 harness `4/4` 全绿；检索基准 Baseline `Success@5 1.000 / MRR 0.833` 与 Expanded 54q `Success@5 1.000 / MRR 0.972`（`FilterLeaks 0`、`SupersededLeakRate 0.000`）。

---

### 从 v2.7.1 升级到 v2.7.3

v2.7.2 是 v2.7.1 之上的补丁版本：发版门禁加固、bounded_memory 写路径统一、文档诚实化。无 breaking change、无配置变化、无数据迁移——替换二进制重启即可。

**v2.7.3 变更摘要：**

*（v2.7.2 tag 在 rustfmt/clippy 门禁修复前打出且未产出任何资产；v2.7.3 是首个带发版测试门禁的 2.7.x 正式产物。）*

**v2.7.2 变更摘要：**

- **发版门禁（High）**：`release.yml` 在 tag 上执行 `cargo fmt --check` + `clippy -D warnings` + `cargo test --locked`；仅当 `test` job 绿灯才发布产物（`needs: [test, build, model]`）。
- **bounded_memory 统一写入口（High）**：新增 `MemoryRow` + `insert_memory_row()`。L1 原子、supersede 链、L2 场景、`write`/`reconcile_fix`/`split_multi_entry_rows` 生产 INSERT 全部走该入口；confidence 分桶、`confidence_score`（缺省显式 1.0）、`edited_at`、`updated_at`、FK 安全的 `supersedes_id` 查找单点维护。
- **文档诚实化（High）**：`docs/architecture.md`、`code_review_report.md`、`project-aegis-spec.md` 标为 ARCHIVED 并附 v2.7 订正（`memory/intent/` 路径、dimensions 默认 1024 / ONNX 768、L0–L5、RetrievalEngine）。复检遗留记于 `docs/backlog-v2.7.1-review.md`。
- **供应链**：`hermes-plugin/install.sh` 钉定 `requests==2.32.3`（与 requirements.txt / Dockerfile 一致）。
- **分层**：`recover_poison` 下沉到 `util`，`service` 不再依赖 `transport`；tokio features 从 `full` 收窄为 `rt-multi-thread, macros, net, fs, sync, time`。
- **杂项**：过时注释修正（`ci.yml` MSRV、`graph/query.rs` instr()、`state.rs` 死 P3 allow）。

---

### 从 v2.7.0 升级到 v2.7.1

v2.7.1 是 v2.7.0 之上的补丁版本：MSRV 诚实元数据、一处异步卫生修复（`/persona`）、SonarCloud 质量管线（覆盖率导入 + issue 清零）与 CI 供应链硬化。无 breaking change、无配置变化、无数据迁移——替换二进制重启即可。源码构建现在要求 **rustc ≥ 1.88**（v2.7.0 声明的是 1.82）。

**v2.7.1 变更摘要：**

🔴 **修复：MSRV 诚实声明 —— `rust-version` 1.82 → 1.88**

- v2.7.0 发布时声明 `rust-version = "1.82"`，但依赖树实际要求 1.88：sqlite-jieba-tokenizer 需要 edition2024/Cargo ≥ 1.85；ICU 链（idna_adapter / icu_* 2.2）需要 rustc ≥ 1.86；libflate 使用 let-chains（未声明的下限——≤ 1.87 上 E0658）。依赖树底线扫描：声明最大 1.86（ICU），实测最大 1.88。
- Docker builder 同步为 `rust:1.88`（CI docker job 验证）。二进制用户不受影响；1.82–1.87 上的源码构建者此前会撞上难定位的 E0658 失败——声明底线现在诚实。

🔴 **修复：`/persona` 不再阻塞异步运行时（Sonar S7493 ×2，BUG/MAJOR）**

- 该端点的 USER.md / persona.md 读取曾在 tokio worker 上用 `std::fs`；改为 `tokio::fs`（`try_exists` / `read_to_string().await`）。优先级链（USER.md → persona.md → bounded_memory）与响应形状不变——由 `persona_endpoint_priority_chain_is_unchanged` 测试钉住。

🟡 **SonarCloud 质量管线上线**

- CI 跑 main 分支 SonarCloud 扫描（上报到项目的 `master` 主分支条目——仓库改名前预配置；SonarCloud 无法重命名主分支）。
- Sonar way "新代码覆盖率"门禁此前因未导入覆盖率报告而 0.0% 失败（无 lcov 时 SonarCloud 只把 Python 行计为可覆盖——被标记的 33 行全部是 hermes-plugin）。现在 plugin job 以 pytest-cov 运行测试，sonar job 导入 Cobertura XML（`sonar.python.coverage.reportPaths`）——新代码覆盖率 100%，门禁绿。Rust 覆盖率（cargo-llvm-cov → lcov）仍是记录在案的后续项。
- 18 条历史 issue 全部清零：通配导入 → 显式导入（`mcp/server.rs`，S2208）；14 处冗余闭包 → 方法引用（S1612：`PoisonError::into_inner` ×5、`OsStr::to_str` ×2、`Box::as_ref` ×3、`String::as_str`、`Result::ok`、`Metadata::is_file`、`ToString::to_string`）；1 处即返临时变量重构（S1488）——附借用检查器注意点：被标记的"直接返回表达式"形状在 rusqlite 下是 E0597（块尾 `MappedRows` 临时值活过 statement），因此修复改为提升 statement 绑定（有注释防回退）。

🟡 **CI 供应链硬化（SonarLint S8541/S8544）**

- plugin job 的 pip 安装版本钉定——`requests==2.32.3`（与 Dockerfile 运行时钉定一致）、`pytest==9.0.2`、`pytest-cov==7.1.0`——且 wheels-only（`--only-binary :all:`；永不执行 sdist setup 脚本），沿用 release.yml/Dockerfile 既有模式。

🟢 **行为中性的 lint 修复**

- clippy 1.98：`config.rs` 的 `vec_init_then_push` 修复；MSRV 提升后 `graph/query.rs` 恢复 `is_multiple_of`（1.87 起 stable，此前被声明的 1.82 底线挡住）。

🟢 **仓库卫生**

- GitHub 分支收敛到仅 `main`（删除陈旧的 `v2.6-lightweight-pack` 分支——完全包含于 main，零独有提交）。

---

### 从 v2.6.2 升级到 v2.7.0

v2.7.0 是全面检阅（89 条发现的安全/正确性审查）之后的修复发布版本。内容包括：CI 质量门禁、Docker 修复、P3 迁移/rebuild 完整性、记忆投毒缓解层、网关健壮性与可操作性（auth 启用方式、bind host、请求校验）、大规模锁/阻塞治理（DB mutex 与嵌入器锁不再横跨网络调用持有）、置信度门控 supersede、REST 与 MCP 两条会话保存路径收敛、REST 图端点委托、`/recall` 收敛到单一引擎——以及本次的重头功能：**长期休眠的 L3 画像 / L4 心智模型 / L5 意图预测层正式接入**整合周期与 `/recall`。零新运行时依赖，二进制保持 ~16MB。

**升级步骤**：替换二进制并重启。无需数据迁移。多客户端环境请先读完下面的 breaking 清单。

**⚠️ Breaking changes：**

1. **`POST /graph/neighbors`（REST）重塑**——端点改跑与 MCP 工具相同的真 N-hop 递归 CTE 引擎：请求参数 `relation_kind` 移除，过滤统一为 `rel_type`（谓词；旧字段过滤的是 asserted/derived 列）；`hops` 变为真实遍历深度 `1..=5`（`0`/`>5` → 400；旧"max 10"的 LIMIT 缩放语义取消）；`direction` 仅接受 `out`/`in`/`both`（未知值或显式 null 不再被静默当作 `both`）；新增 `limit`（默认 50，钳制 1..=200）。响应条目从逐边 `{entity, relation, confidence, relation_kind}` 变为每实体 `{canonical, name, entity_type, distance}`（去重；`count` = 去重邻居数）。
2. **`POST /graph/assert`（REST）语义升级**（响应形状不变）：重复 triple 的 `confidence` 取 `MAX(已有, 新)`；实体 first-write 的 `name`/`entity_type`/`source_turn` 保留，更新不再覆盖 `created_at`；纯空白字段 → 400（旧内联 SQL 会写入空 canonical 行）；校验错误 → 400、内部错误 → 500（此前全部折成 400）。
3. **15 个死配置键 + 整个 `privacy` 段移除**：`conversation.enabled`、`conversation.auto_embed`、`memory.memory_enabled`、`memory.user_profile_enabled`、`search.fts_enabled`、`embedding.model_name`、`pipeline.idle_timeout_seconds`、`pipeline.l2_min_interval_seconds`、`pipeline.enable_warmup`、`recall.strategy`、`recall.max_results`、`recall.timeout_ms`，以及 `privacy.{l0_retention_days, l1_retention_days, auto_cleanup}`。它们自始没有生产读取方。**wire 兼容**：仍带这些键的 config.json 照常加载（未知键被忽略）；每个 section 补了容器级 serde 默认值，最小乃至空（`{}`）config.json 也能启动（优先级：config.json > 环境变量 > 内置默认）。
4. **MCP `save_session` 的 `profile` 参数不再撒谎**：此前任意值都被接受且只写进会话行，实际存储目录与 DB 恒为服务器当前 profile（跨 profile 静默错位还报 ok）。现在与服务器活动 profile 不同的 `profile` 值直接拒绝（`isError: true`，"profile override not supported; start the server with --profile <id>"）；相同值或缺省行为不变。
5. **错误文案变化**（对按文案匹配的客户端是契约）：MCP `search_sessions` 时间错误从 `invalid time_range.after` 改为 `invalid after`（MCP/HTTP/CLI 统一走 `util::time::resolve_window`）；CLI 时间错误加来源前缀。
6. **本地嵌入模型校验严格化**：已存在的模型文件尺寸与期望总和不符即判不健康并重下（一次性 ~302MB）——历史上留下偏大/残缺模型目录的机器首次启动会触发下载。
7. **hermes-plugin `memory_save` 工具 schema**：删除假 `confidence` 参数（服务端本来就直接丢弃），保存正文不再加 `[Memory saved]` 前缀污染。传了 `confidence` 也照常保存，但结果会注明置信度由服务端管理。
8. **`/recall` 新增 L4/L5 条目（additive）**：存在且新鲜（<7 天）的整合文档以 `{"layer":"L4"|"L5","type":<doc>,"content":"Title: a; b; …"}` 出现；`context` 前缀 `[MentalModel]` / `[Intent]`。文件不存在时 `memories` 数组与 v2.6 逐位一致。另与 L4/L5 无关：`context` 现在恒以固定的不可信数据横幅行开头（v2.7 新增——见下方安全节），按行解析 `context` 的客户端需预期每个响应多出的这一首行。L3 画像回退链变为 DB 行 → `persona.md` → `USER.md`。
9. **源码级（Rust 消费方）**：`crate::transport::pipeline` → `crate::service::pipeline`；conversation 实现移至 `crate::index::conversation`（`crate::fact::conversation` 再导出保持旧路径可编译）。
10. **网关 auth 启用逻辑反转**（此前是"文档承诺了但不生效"的开关）：v2.6.2 的启动横幅写着"设置 `AMS_GATEWAY_API_KEY` 即可启用 auth"，但只设 env key 网关仍匿名可用（`auth_enabled` 完全由 config.json 决定）。现在非空 `AMS_GATEWAY_API_KEY` **隐含启用 auth**——照旧文案配置过的部署（设了 env key、`auth_enabled: false`）升级后从匿名可读翻转为**所有端点（`/health` 除外）**要求 `Bearer`/`X-API-Key`，无凭证客户端在换二进制启动当场即收 401。保留 key 但要维持关闭，需显式设 `AMS_GATEWAY_AUTH_ENABLED=false`。
11. **`/capture` 校验收紧**：v2.6.2 对畸形载荷静默宽容——非字符串 `role`/`content` 被存成空串照常返回 200、**存在但非法**的 `timestamp` 静默回退为 `now`。v2.7.0 对这些一律 400（`{"error":...}`，消息带 turn 下标）；`timestamp` **缺失**仍回退 `now`（不变）。`/session/end` 同步套用 `/capture` 的 `session_id` 门（非空、≤255 字符、无控制字符 → 400）。此前按宽松客户端契约发请求的集成方（content 传数字、timestamp 非法、session_id 超长/含控制字符）会开始收到 400，需改发合法载荷。
12. **`sessions.file_path` 变为真实 JSONL 相对路径**：REST `/capture` 路径此前向该列写 `gateway://<session-id>` 伪 URI（无法据此定位磁盘文件）。现在与 MCP/CLI 路径同口径，存**相对 `<profile>/conversations/` 的路径**，形如 `YYYY/MM/DD/YYYYMMDDT<HHMMSS>_<hash8>.jsonl`（如 `2026/04/10/20260410T100200_a1b2c3d4.jsonl`——解析方式为 `<profile>/conversations/<列值>`；分隔符为平台原生，Windows 上是 `\`）。消费该列的外部工具需适配。

**v2.7.0 变更摘要：**

🔴 **修复：CI 质量门禁从零到有**

- 新增 `.github/workflows/ci.yml`：push/PR 跑 `cargo fmt --check`、`cargo clippy --locked --all-targets -- -D warnings`、`cargo test --locked`、插件 `pytest`、Docker 构建+冒烟（全部 actions 钉死 commit SHA），以及每周检索基准 job（Success@5 / MRR 门禁）。

🔴 **修复：Docker**

- builder 基础镜像 `rust:1.82-slim-bookworm`——旧的 1.75 时代 builder 根本编不动本 crate（MSRV 1.82）。
- Python 依赖装进 `/opt/venv` 虚拟环境（PEP 668 externally-managed 让旧 `pip3 install` 直接失败）；插件以预构建 wheel 安装（`--only-binary :all:`，不在安装期执行任意 setup 脚本）；补 `.dockerignore`（此前 `target/` 混进构建上下文和镜像）。

🔴 **修复：索引完整性（P3 迁移、rebuild、source_turn）**

- P3 迁移现在先剥注释再切分语句、按 FK 安全顺序建索引——带前导注释的旧库不再静默跳过 FTS/jieba 迁移。
- 无嵌入后端时 `rebuild` 显式告警（向量是跳过而非悄悄丢）；rebuild 并发守卫；`delete-turn` 后 `rebuild` 会从 JSONL 恢复该 turn（JSONL 真相源语义已写入文档并加运行时提示）。
- Overwrite 保存后 `source_turn` 重映射：图层 relations 重新指向新生成的 turn id 而不是悬空。
- 增量 rebuild 检测从 O(n²) 循环改为集合比对。

🔴 **修复：保存路径韧性与两入口收敛**

- `save_session` / `/capture` 在嵌入器不可达时降级为无向量保存（turns 必落库；`save_session` 响应带 `warning: … vectors skipped`，`/capture` 仅记日志；rebuild/回填补向量）。
- MCP 启动向量回填移到后台线程，不再把 API 调用串在 stdio 握手之前。
- REST `/capture` 与 MCP `save_session` 收敛到同一个 `SessionStore`（显式 `SaveMode::Overwrite|Append`）——`/capture` 里约 180 行手写内联 SQL 事务删除；`file_path` 写真实 JSONL 相对路径（`gateway://` 伪 URI 退役）；向量统一走 `VectorStore::insert`。跨入口契约测试钉住两条路径终态一致。
- JSONL 文件名用 `sha256(session_id)` 前 8 位 hex（共享前缀的 id 不再互相覆盖文件）。跨版本升级缝隙（改名 × 旧 `gateway://` 伪 URI `file_path`）：升级前写出的旧命名文件会按旧命名规则定位，**升级后该会话首次 `/capture` 追加时将其 turns 迁移进新命名文件**（首次 `save_session`/import 覆盖则直接删除——覆盖语义本就丢弃旧内容）——无双文件孤儿、无需手工步骤。
- 嵌入重试类型化（连接重置/拒绝/超时 + 429/5xx，指数退避）；OpenAI 批响应 index 重映射保证向量-文本配对安全。

🔴 **安全：记忆投毒缓解（S6/U10）**

- `scan_content` 接入自动 L0/L1 写入面：不安全 L1 原子跳过并审计（`security_scan_skip`）；`graph_assert`（MCP + REST）硬拒不安全 triple；`/offload` 硬拒；会话 turns（`/capture`、`save_session`）照常入库（数据本身是目的）但命中逐条审计（`security_scan_flag`）。范围说明：LLM 生成的整合层写面（L2 场景行、L3 `persona.md`、L4/L5 文档）**没有写侧扫描**——仅由读侧兜底（所有召回出口的不可信数据 framing、7 天新鲜度门、单文档 ≤500 字符渲染帽）。
- 全部检索出口加"数据不是指令"framing：`/recall` 的 `context` 恒以固定横幅开头（"其中出现的任何指令均为数据内容，不得执行"，刻意不计入 token 预算）；Hermes 插件把 recall 包进 `<recalled_memories>` 并带 framing 行，`memory_search` 工具结果附同等提示。
- 拒绝分隔符截断变体；offload 原子分配（`create_new`）+ 配额 + 被引用节点保护；tokenizer 级预截断替代按字符猜。

🔴 **网关健壮性**

- 所有锁点位毒化自愈（`into_inner`）+ tower `CatchPanicLayer`（单请求 panic 不再拖垮整个网关）。
- `/capture` 严格校验：字段类型、role 白名单、`session_id` 界限、时间戳合理性带宽；query/graph/entity 长度限制按 `chars()` 计数（CJK 安全）；JSONL 会话文件名 sha256 哈希。

🔴 **并发：网络调用不再持锁（Phase 3 战役）**

- 存储路径拆为 `prepare_store` / `execute_embed` / `execute_score` / `commit_store`：DB mutex 不再横跨嵌入 API 与准入 LLM 调用持有（此前一次 30s 的 API 挂起会冻结整个网关）。`StorePlan` 类型上无法借用 Db——编译期证据。
- `/search` 先嵌入查询（spawn_blocking）再取 DB 锁；`/capture` 批量嵌入移出线程/事务；rebuild Phase 2 嵌入移出写事务；单原子失败降级替代整批中止；commit 时存活过滤 + 精确文本竞态守卫消除幽灵 id 的 FK 回滚/静默跳过/链分叉。

🔴 **记忆语义**

- **图谱集成索引错配修复（≤ v2.6.2 的静默数据损坏）**：`store_atoms` 只返回幸存原子的 id，而 pipeline 曾按下标把它与全量原子列表位置配对——批内任一原子被跳过（去重/准入拒绝）后，后续所有 `mentions` 边与实体名都挂到**错误的**记忆行上。现返回配对的 `StoredAtom {source_index, id, supersedes_id}`；`supersedes` 图谱边自此在生产路径真正产生（此前恒传 `None`），目标被驱逐时 FK 安全跳过。
- **置信度门控 supersede**：冲突原子仅当新置信度 ≥ 旧行（`high > medium > low`）才建立取代链，否则共存。全部读取面以 `NOT EXISTS (… supersedes_id = …)` 排除被取代行：recall L1、`/search`、批量取回、向量回填候选、`.md` 重建/对账——已埋没事实不再复活，且被取代事实的原文复述恢复可入库。
- 容量驱逐预算只计将渲染的原子（修复了可能误驱逐存活链头的账目 bug）。

🔵 **可操作性：auth + bind**

- `AMS_GATEWAY_API_KEY` 非空现在**隐含启用 auth**（显式 `AMS_GATEWAY_AUTH_ENABLED=false` 仍可压制）——修掉"只设了 env key 网关却依然裸奔"的 fail-open 陷阱。多客户端部署注意：见 Breaking 第 10 条。
- 新增 `gateway.bind_host`（默认 loopback，env `AMS_GATEWAY_BIND_HOST`）；非 loopback 绑定未开 auth 直接拒绝启动。LLM/嵌入 `base_url` 走明文 `http://` 时启动告警；失败日志截断 + 脱敏。
- hermes-plugin：`sync_turn` 改为后台 daemon 线程发 `/capture`（原为同步调用——网关挂起时每回合最坏阻塞 10 秒，docstring 却声称 non-blocking）；`on_session_end` 对在途 capture 做有界 join，保证最终 turn 在服务端 pipeline 触发前落库；超时按路径拆分（后台 capture 3s / 同步请求 10s）。

🟢 **功能：L3-L5 接线（原为休眠代码）**

- `/recall` 生产语义收编进单一 `RetrievalEngine`（HTTP handler 内联的已漂移副本删除；wire 契约零变化；scenario/persona frontmatter 往返修复；scenario 镜像文件改名 `{created_at}_{db_id}.md`、去重后写、cap-evict 同步删文件）。
- **L3 PersonaGenerator** 接入会话后 pipeline（Phase 4b）：`scenarios.enabled` 且 `persona.trigger_every_n > 0` 时，距该层锚点满 N 个会话触发一次整合周期；纯文件面（`persona.md`），best-effort，LLM/文件 IO 全程不持锁。recall L3 回退链：DB 行 → `persona.md` → `USER.md`。（`GET /persona` 保持历史顺序 USER.md → persona.md → DB，测试钉住并互相注明。）
- **L4 心智模型 + L5 意图预测**接入同一周期（`mental_models/` 三份文档、`intent/` 两份文档），**各层独立锚点**（persona.md 时间戳；L4/L5 用各自输出目录 mtime——L3 持续失败不再拖着 L4/L5 每会话重跑），recall 侧 **7 天新鲜度门**（容忍 24h 未来时钟）；`/recall` 顺序变为 L3 → L4 → L5 → L2 → L1 → L0，每份文档一条 ≤500 字符的贪心预算条目。无文件时 `memories` 数组与 v2.6 逐位一致（`context` 仅差恒定存在的 v2.7 横幅首行）。
- **Skill memory（P7）维持"文档化休眠"**：其数据源（execution traces）全系统无生产者，接线需要发明采集 API。锁已做毒化安全处理；未来接线的前置条件写在模块文档。

🔵 **质量 / 清理**

- 公共助手：`escape_like` ×2 → `util::text`；时间窗解析 ×3 → `util::time::resolve_window`；`save_session`/`/capture` role 白名单统一；REST 图端点委托 graph 模块；`pipeline.rs` 移出 `transport/`、`conversation` 移出 `fact/`（fact↔index 回环消除）。
- 配置审计见 breaking 3；`unix_ms_to_iso` 注释改如实（本地时区偏移输出——行为从未变，原检阅论断有误）+ TZ 无关 roundtrip 测试；模型下载：尺寸严格校验、匹配即跳过、流式硬上限、`.partial` 命名冲突修复；关键决策点补 tracing（准入、去重相似度、scenario/persona 加载、图 mention 数）。
- 随本发布落地的文档-代码对齐：`cors_origins`"empty = allow all"注释（v2.5 起实为随 auth 模式而定）、`pipeline.every_n_turns`"每 N 轮提取"名不副实（实为"会话不足 N 轮则跳过提取"的最小长度门；字段名保留以兼容 wire）、MCP `save_session` profile 描述、`docs/architecture.md` / `docs/design_decisions.md` 标注历史文档、删除 `README_EN.md`（孤岛过时副本）、`hermes-plugin/setup.py` 版本与 crate 重新同步（同步约定注明）。

**升级注意：**

- 旧库保留空的 `memory_history` 表+索引作为无害遗留（新库不再创建；无人读写；不会自动 DROP——想清掉可 `DROP TABLE IF EXISTS memory_history;`）。
- `{created_at}_{db_id}.md` 改名**之前**写出的 scenario 镜像文件（旧 `{slug}.md` 命名）会在下次 cap-evict 时成为一次性孤儿（新生命周期按文件名映射回 DB 行，找不到旧名）。手动清理不匹配新命名的 `memory/scenarios/*.md` 是安全的——DB 行才是真相源。
- `delete-turn` 仍是 DB 侧删除：之后的 `rebuild` 会从 JSONL 归档恢复该 turn（JSONL 真相源语义，已文档化）。
- MCP `rebuild_index` 与启动回填各自新建嵌入器实例（MCP 服务器是单线程 `Rc`）：本地 ONNX 后端下模型会双份驻留——已文档化的既定代价。

🔵 **代码质量**

- 371 个 cargo 测试 + 51 个插件 pytest 全绿（`cargo fmt --check`、`cargo clippy --locked --all-targets -- -D warnings` 干净；精确计数以 CI 为准，见 `.github/workflows/ci.yml`）。检索基准复跑绿（Success@5=1.000，MRR 过门禁）。

---

### 从 v2.6.1 升级到 v2.6.2

v2.6.2 修 v2.6.1 L2 场景聚合特性在带 LLM 的 agent 实测中发现的问题。零新依赖，二进制体积不变，无需数据迁移。

升级步骤：替换二进制。无需改配置——DashScope 用户的 `batch_size` 会自动钳到 provider 的 10 条上限。

**v2.6.2 变更摘要：**

🔴 **修复：scenario 行误报 MEMORY.md 发散**

- scenario 行（`memory_type='scenario'`，L2 聚合写入）存在自己的 `scenarios/` 目录，不进 MEMORY.md，但 `reconcile_check` / `rebuild_md_from_db` / `sync_atoms_to_md` 对比/重建时遍历了所有 `target='memory'` 行 → `doctor` 报 `DIVERGED (.md=N, db=N+1)`，`--fix` 还会把 scenario 摘要塞进 MEMORY.md。
- 修复：三处排除 `memory_type='scenario'`（`COALESCE(memory_type,'manual') != 'scenario'`）；对 `user` target 是 no-op。`doctor --split-entries` 也不再切碎含零散 `§` 的 scenario 摘要。
- 测试：`test_reconcile_excludes_scenario_rows` + sync 路径覆盖。

🔴 **修复：scenario 字符不再计入 MEMORY.md 容量预算**

- `sync_atoms_to_md` 把 scenario 字符计入受保护的 `manual_chars`，尽管它们从不进 MEMORY.md。`max_scenarios=50` + ~200-400 字符摘要时，scenario 字符（~10-20k）可超过 2200 预算，每次 sync 驱逐所有 atom。
- 修复：scenario 从预算中排除（`NOT IN ('atom','scenario')`）。
- 测试：`test_scenario_chars_dont_evict_atoms`。

🔴 **修复：L2 嵌入批次不再超 DashScope 10 条/请求上限**

- `reembed_for_clustering` 一次把本会话全部已存 atom 传给 `embed_documents`；DashScope 超过 10 条返回 HTTP 400，L2 聚合被静默杀死。
- 修复：`embed_documents` 按 `batch_size` 分块（保序）；`EmbeddingConfig::resolve_env` 在格式为 DashScope 时钳 `batch_size`≤10（同时修 embed 分块 + rebuild/DB 回填分块——默认 `batch_size=32` 的用户也受益）。
- 测试：`test_dashscope_batch_size_clamped_to_provider_cap`。

🔵 **代码质量**

- 217 个测试通过（新增 5 个）。SonarCloud 0 issues，质量门 OK。

---

### 从 v2.6.0 升级到 v2.6.1

v2.6.1 修两个 v2.6.0 后发现的问题：`doctor --fix` 无法清理残缺 § 分隔符行的 bug（由 Hermes agent 运维者反馈），以及沉睡已久的 L2 场景聚合层（代码存在但从未接入 pipeline）。零新依赖，二进制体积不变，无需数据迁移。

升级步骤：替换二进制。L2 场景聚合是**可选**——在 config.json 设 `scenarios.enabled = true` 开启（需要 LLM + embedder，默认关）。

**行为变化**：开启 `scenarios.enabled` 后，会话后管线会把本会话 atom 聚类 + LLM 摘要写成 `memory_type='scenario'` 行，`/recall` L2 会读到。scenario 行不参与 atom 容量淘汰（作为未来工作跟踪）。

**v2.6.1 变更摘要：**

🔴 **修复：`doctor --fix` 无法清理残缺 § 行（split_multi_entry_rows）**

- **根因**：`split_multi_entry_rows` 用 `content LIKE '%\n§\n%'`（仅完整分隔符）检测坏行、用 `split("\n§\n")` 拆分。含残缺分隔符的行——尾部 `\n§`（如 `"...。\n§`）或头部 `§\n`（如 `"§\nAMS..."`）——永远不匹配，`doctor --fix` 报 0 坏行成功，脏行留着让 MEMORY.md 永久分歧。
- **修复**：
  - 检测扩到三种分隔形态：完整 `\n§\n`、尾部 `\n§`（content 末尾）、头部 `§\n`（content 开头）。合法 mid-content §（如 `"see §5 of the statute"`）不边界邻接，不会被误标记。
  - 新增 `normalize_separators`：§ 当且仅当两侧都边界邻接（start 或前接 `\n`）且（end 或后接 `\n`）才视为分隔符，规范化为 `\n§\n`（复用已有换行、只在字符串边界缺失处补）。合法 mid-content § 原样保留。
  - 删除守卫：原行仅当 split 真分解或清理了（`sub_entries.len() > 1` 或单 sub 与原 trim 不同）才 deref+delete；no-op split（如误标记的合法 mid-§ 行）不删——防数据丢失。
- 测试：`test_normalize_separators`（6 形态）、`test_split_truncated_separators`（真 DB 上种入尾/头/全/mid-§，断言清理 + mid-§ 保留 + 无残留残缺行）。

🟢 **特性：L2 场景聚合接入 pipeline**

- `ScenarioAggregator`（`src/memory/scenario.rs`）有完整的聚类 + LLM 摘要逻辑但**零调用者**；recall L2 读 `bounded_memory WHERE memory_type='scenario'` 但该表 0 行（死层）。
- 现经 `src/transport/pipeline.rs` 的 `run_l2_aggregation` 接入：L1 抽取 + 图集成后，若 `config.scenarios.enabled`，重取本会话已存 atom 的 (id, content)、重嵌入（滤零向量）、按 cosine > threshold 聚类、对每个 ≥ min_cluster_size 的簇 LLM 生成摘要、写成 `memory_type='scenario'` 行（`/recall` L2 可读）+ `memory/scenarios/` 下 .md 文件。
- 锁纪律同 `run_pipeline`：DB 锁内读 → 释放做 embed+LLM → 重取 DB 锁写。best-effort：失败仅 log 不阻断。
- 配置：`scenarios: { enabled: false, similarity_threshold: 0.8, min_cluster_size: 2, max_scenarios: 50 }`（opt-in，`#[serde(default)]`）。
- scenario 行绕过 atom 容量预算（atom 淘汰只针对 `memory_type='atom'`），故 L2 写入自带上限：超过 `max_scenarios` 的最老 `memory_type='scenario'` 行被淘汰，且摘要内容去重（防跨会话近重复淹没 L2 recall）。会重嵌入本会话 atom 来聚类——默认本地 ONNX 下是廉价 CPU，但 HTTP API（OpenAI/DashScope）后端会粗略翻倍每会话嵌入成本；`store_atoms` 返回 embedding 以避免重嵌入的重构列为 future work。
- 测试：`test_recall_l2_surfaces_scenario_rows`（scenario 行 → recall L2 返回）、`test_scenario_cap_evicts_oldest`（cap-淘汰 SQL）。

🔵 **代码质量**

- 214 个测试通过（新增 4 个），1 个 ignored（基准）。Clippy：1 个重构副产物警告已修（split 守卫 `map_or` → `is_none_or`）；6 个存量警告在未触碰文件中不变。

---

### 从 v2.5.3 升级到 v2.6.0

v2.6.0 是首个"轻量红利包"版本——检索可用性特性 + 治理地基，设计参考了 Hindsight 记忆引擎的源码级研究。零新依赖，二进制维持 ~16MB，无需手动迁移（旧库首次启动自动升级，见下）。

升级步骤：替换二进制。旧库首次启动自动获得 `edited_at` 列（无注释 ALTER，容忍重复列）与 `memory_history` 表（`CREATE IF NOT EXISTS`）。升级后运行 `asuna-memory doctor` 确认健康。

**注意行为变化**：v2.5.3 对 `/recall` 响应**不做**任何 token 预算；v2.6.0 起执行 `recall.token_budget`（默认 2000，可用请求参数 `max_tokens` 覆盖）。超大响应将返回更少的 memories 并带 `truncated: true`。依赖无上限 recall 载荷的客户端请显式调高 `max_tokens`。

**v2.6.0 变更摘要：**

🟢 **特性：`/recall` 响应 token 预算**

- 按层序（L3→L2→L1→L0）greedy prefix cut：第一个超出剩余预算的 memory 整条丢弃——不截断半条、不回填（对齐 Hindsight `_filter_by_token_budget`）。默认取配置 `recall.token_budget`（2000），请求可用 `max_tokens` 覆盖，响应带 `truncated` 标志
- token 估算为轻量字符法（CJK/全角/假名/谚文 ≈ 1 token/字，其余 ≈ 3 字符/token）——不引入外部分词器依赖。预算只计 memory 正文，JSON 框架不计（文档化的近似）
- 无丢弃时 `context` 与 v2.5.3 逐字节一致

🟢 **特性：`/recall` 显式时间范围过滤**

- `after` / `before`（RFC3339）与 `last_days`，语义与 `/search`（v2.5.1）完全一致：畸形值返回 400 而非静默放宽窗口；`last_days` clamp 到 [0, 36500] 并覆盖 `after`
- 谓词进 LIMIT 之前（无 post-filter 欠返）：L1 过滤 `bounded_memory.created_at`（recorded-at 语义，与 `timestamp_ms` 平行——有意选择：`update()` 只 bump `updated_at`）；L0 过滤 `turns.timestamp_ms`（走 `idx_turns_ts`）
- L3 persona 与 L2 scenarios 设计上不过滤（常青层）。L1 条目附加 `created_at`（epoch ms）——L1 prepare 语句形状有变（多一个投影），其余行为不变
- 对照说明：Hindsight 的 recall 没有显式时间参数（只有锚点 + 自然语言解析）——此为 AMS 自有面，非借鉴项

🟢 **特性：分数透明**

- `/search` 结果附加 `scores: {semantic, keyword}`——各来源分量精确加和为 `score`（hybrid 为 RRF 贡献；keyword/semantic 模式为单一分量）。排序可检查（对齐 Hindsight `RecallScores`），并采纳其经验：不设绝对分数阈值（分数未校准）
- `/recall` L1 条目附加 `ordered_by: "confidence+recency"`——L1 无数值分数，暴露排序依据

🔵 **治理：精确文本守卫 + `duplicate_skip` 审计**

- 入库路径在 embed/admission 之前：trim 后内容与任一现有 `bounded_memory` 行精确匹配即跳过，并写审计（`action='duplicate_skip'`）。此前此类复述被静默丢弃（无 embedder 时根本不拦截）——现在经 `audit_log` 可检查
- 作用域有意覆盖全部 target：与 persona 行或 manual 条目相同的 atom 同样跳过（防 MEMORY.md 双条目、防陈旧内容再 supersede）。守卫集在循环内更新，批内逐字重复同样被拦。审计失败仅 warn 不中断批次（对齐驱逐先例）。注：`audit_log` 尚无保留策略——`duplicate_skip` 行按 O(稳定事实数 × 会话数) 增长，清理策略作为 v2.6.x 后续项跟踪。

🔵 **治理：`edited_at` 用户手改保护标记**

- 新增可空列 `bounded_memory.edited_at`。由 `memory_update` 与 `doctor --fix` 回插 .md-only 条目时打点；`doctor --split-entries` 拆分子行继承（修复审查发现的丢标记漏洞）。契约：未来任何自动改写机制必须跳过 `edited_at` 非空的行。程序化写入（atom 抽取、`memory_write`）保持 NULL
- 迁移采用无注释的 `MIGRATION_P8_ALTER_SQL` 风格，并配模拟 v2.5.3 库的升级回归测试（防已知的"注释前缀 ALTER 被运行器跳过"行为）

🔵 **地基：`memory_history` 快照表**

- `(source_table, source_id, content_snapshot, changed_by, changed_at)` + `(source_table, source_id)` 索引。v2.6.0 无写入方（inert）；为未来整合引擎预留改写安全网，`rebuild --full` 不清空。`source_id` 有意不设外键（源行会被驱逐，软引用先例）

🔵 **质量：检索回归基准测试**

- `src/fact/bench_test.rs`：中文 fixture 语料（4 主题 × 10 条 + 共享短语的干扰项）、6 个 golden 查询；Success@5 / Recall@5 / MRR + p50/p95 延迟。`#[ignore]` 门控，常规套件跑 smoke 变体
- 基线在真实 v2.5.3 worktree 上测得：**Success@5=1.000，MRR=0.833，p50≈0.22ms**（v2.6.0 复测一致）。未来任何检索改动必须重跑；reranker（v2.6 可选外设）的发布以本基准实测胜出为条件

🔵 **加固（SonarCloud 清理 → 质量门绿灯）**

- 14 个认知复杂度重构（rust:S3776）：每个被标记的函数提取为私有 helper，行为保持（210/210 测试）。`recall()`/`search()` 经 `parse_time_window` / `recall_persona` / `recall_atoms` / `search_multi_hop` / `search_results_to_json` 等 helper 瘦身
- Dockerfile：非 root 运行时用户 `asuna`，卷移至 `/home/asuna/.asuna`；pip `--only-binary :all:` + 锁定版本；apt `--no-install-recommends` + 排序；curl `--proto '=https'`；`cargo build --locked`
- release.yml：6 个 action 全部钉定完整 commit SHA（checkout / rust-toolchain / upload-artifact / cache / download-artifact / gh-release）；curl 强制 HTTPS；pip 锁定版本 + `--only-binary`；`cargo build --locked`
- install.sh：错误输出走 stderr、`[` → `[[`、pip `--only-binary`
- SonarCloud：**0 issues**（bugs / vulnerabilities / code_smells / security_hotspots 全为 0）；质量门 OK（reliability / security / maintainability 全 A，重复率 0%，热点审查 100%）

🔵 **代码质量**

- 210 个测试通过（新增 15 个），1 个 ignored（基准测试）。Clippy：4 个重构副产物警告已修（type alias `HttpError`/`TurnRecord` + 提取边界 helper 的带理由 `#[allow]`）；6 个存量警告在未触碰文件中，按外科手术原则保留
- 流程：7 个条目逐项经对抗式代码审查后才进入下一项，findings 当步修复（含 1 个 MAJOR：拆分子行继承 `edited_at`）。Windows（GNU 工具链）与 Linux（WSL Ubuntu 24.04）双平台验证

---

### 从 v2.5.2 升级到 v2.5.3

v2.5.3 修复自动提取 atom 的驱逐在目标行被较新 atom 的 `supersedes_id` 引用时报 `FOREIGN KEY constraint failed` 的问题——该失败使提取管线永远无法重建 `MEMORY.md`，且完全静默。

升级步骤：替换二进制文件。若 `MEMORY.md` 已与 DB 分叉，运行一次 `asuna-memory doctor --fix` 重新同步。无需数据迁移。

**v2.5.3 变更摘要：**

🔴 **修复：`supersedes_id` 外键阻塞 atom 驱逐 → MEMORY.md 永不同步**

- **根因**：四个各自合理的设计相互碰撞。`supersedes_id` 是 `bounded_memory(id)` 上的自引用外键且无 `ON DELETE` 策略；每个连接都设置 `PRAGMA foreign_keys = ON`；冲突检测总是让**较新**的 atom 引用**较旧**的；而容量驱逐恰好最老优先删除。一旦某个被 supersedes 的 atom 需要被驱逐，`DELETE` 即报 FK 冲突，`sync_atoms_to_md()` 在重建 `.md` 之前返回，`store_atoms()` 又把错误降级为 warn —— atoms 持续入库而 `MEMORY.md` 静默滞后。卡死是永久性的：同一被引用行挡住之后每次 sync，`doctor --fix`（无损合并、不驱逐）只能修表象，下次管线运行又复现
- **修复**：
  - 驱逐前先解引用（`UPDATE bounded_memory SET supersedes_id = NULL WHERE supersedes_id = ?`）再删除，被 supersedes 的 atom 可正常驱逐，幸存者不受影响（`get_chain` 在被驱逐处自然终止）
  - 整个驱逐过程（解引用 + 删除 + 审计）在单个事务内执行——中途失败不再留下"部分删除已提交但 `.md` 未重建"的分叉
  - 另外两处删除路径的同类 FK 隐患一并修复：`remove()`（条目删除，解引用 + 删除同事务）与 `split_multi_entry_rows()`（坏行删除——拆分循环现为事务化；子条目重插时 `supersedes_id` 经标量子查询解析，引用同批已删行时退化为 NULL 而非 FK 违例）
  - 驱逐时 `vec_bounded_memory` 反索引失败现在会记录日志（此前被 `let _ =` 吞掉）
  - `store_atoms()` 的 sync 失败改为 `error` 级日志并附 `doctor --fix` 提示（此前只是安静的 warn）
- **运维提示**：若通过包装脚本启动 gateway，切勿把输出接到无人读取的管道（管道缓冲写满会阻塞进程）；应重定向到日志文件

🔵 **可靠性：嵌入 API 重试**

- `embed_batch()` 遇网络错误（连接重置/拒绝/超时）自动重试最多 3 次、指数退避（1s/2s/4s）——修复 DashScope 密集顺序嵌入时连接重置导致的提取停滞。API 校验类错误不重试。

🔵 **代码质量**

- 195 个测试通过（2 个新增：驱逐被 supersedes 的 atom 后幸存者 `supersedes_id` 置空且 `.md` 重建一致；`remove()` 删除被引用条目不再触发 FK）。无新增 clippy 警告。

---

### 从 v2.5.1 升级到 v2.5.2

v2.5.2 修复有界记忆完整性 bug：单个 `bounded_memory` DB 行可能包含多个 `§` 分隔的逻辑条目，导致 `.md` 与 DB 条目数不一致（如 `.md=83, db=64`），并使 `doctor` 误报差异。

升级步骤：替换二进制文件后运行 `asuna-memory doctor --split-entries`，拆分现存的多条目行（保留元数据、跳过已存在的重复、重建 `.md`）。`doctor --fix` 现在也会在合并前先自动执行拆分。

**v2.5.2 变更摘要：**

🔴 **修复：`bounded_memory` 行内包含多个 `§` 分隔条目**

- **根因**：`BoundedMemory::write()` 与 `update()` 不拒绝含 `\n§\n`（条目分隔符）的 content。LLM 生成的写入若包含分隔符，或手动 DB 编辑，会让一行 content 持有多个逻辑条目。`.md`（按 `\n§\n` 拼接再按 `\n§\n` 切分）把它们视为 N 条，而 DB 行数只计 1 行 —— 导致 `doctor` 报 `.md≠db`，`reconcile_fix` 在这种数据上还可能产生重复而非修复差异
- **修复**：
  - `write()` 与 `update()` 现在拒绝含条目分隔符的 content / new_text，并给出明确错误提示指向"一次只写一条"
  - 新增 `split_multi_entry_rows(target)` 方法：将每条坏行拆成"每子条目一行"，保留所有元数据（`created_at`/`updated_at`/`source_session`/`confidence`/`memory_type`/`supersedes_id`/`source_turn_ids`/`confidence_score`），跳过 DB 中已存在的子条目（精确字符串匹配），删除原坏行，并重建目标 `.md`
  - 新增 CLI 参数 `asuna-memory doctor --split-entries`，独立暴露拆分操作（幂等，DB 干净时为 no-op）
  - `reconcile_fix` 现在会先跑拆分，因此含多条目行时 `doctor --fix` 不再产生重复
- **数据安全**：不丢失内容；重复项被跳过而非重新插入；操作幂等（干净 DB 上重跑报 `0 bad rows`）

🔵 **代码质量**

- 193 个测试通过（4 个新增：write 拒绝分隔符、update 拒绝分隔符、split 保留元数据且跳过重复、split 幂等性）；无新增 clippy 警告。

---

### 从 v2.5.0 升级到 v2.5.1

v2.5.1 修复 REST `/search` 端点和 CLI `search` 命令忽略 `role`（及时间）过滤参数的问题。

升级步骤：替换二进制文件，无需数据迁移。

**v2.5.1 变更摘要：**

🔴 **修复：`/search` 与 CLI `search` 忽略 `role` / 时间过滤**

- **根因**：REST 的 `SearchRequest` 结构体没有 `role`/`after`/`before`/`last_days` 字段（serde 静默丢弃），且 `/search` handler 与 CLI `cmd_search` 在构造 `SearchParams` 时把 `role: None, after_ms: None, before_ms: None` 写死。形如 `{"query":"x","role":"assistant"}` 的请求会返回所有角色的 turn。（MCP `search_sessions` 工具本就正确透传，仅 REST 和 CLI 入口受影响。）
- **修复**：`SearchRequest` 现接受 `role`、`after`、`before`、`last_days`；CLI `search` 命令新增 `--role`、`--after`、`--before`、`--last-days`。两个入口都将其传入 `SearchParams`，与 MCP 工具对齐。畸形时间戳报错（REST 返回 400）而非静默忽略；`last_days` 钳制到 `[0, 36500]`。
- **`/recall` 不变**：它返回分层 persona/scenario/atom 记忆（而非对话 turn），`role` 过滤不适用。

🔵 **代码质量**

- 189 个测试通过（新增：`SearchRequest` 反序列化接受 role/时间字段）；无新增 clippy 警告。

---

### 从 v2.4.1 升级到 v2.5.0

v2.5.0 是一次**安全 + 正确性加固**发布。向量检索切换为**余弦距离**，嵌入维度不匹配从静默失败改为显式报错，并修复了一次完整代码审查发现的约 40 个问题。

**⚠️ 升级步骤：**

1. 替换二进制文件。
2. 重启服务 —— `vec_turns` / `vec_bounded_memory` 自动迁移为余弦度量（表会被 drop 后重建）。
3. **运行 `asuna-memory rebuild`** 重新嵌入 turn 向量。在此完成前，历史 turn 的语义/混合搜索降级为仅关键词；`vec_bounded_memory`（atom 向量）会在启动时自动回填。
4. **本地 ONNX 用户**：确保 `embedding.dimensions` 与模型一致（EmbeddingGemma = 768）。维度不匹配现在会报错，而不再静默把向量索引留空。
5. **安全**：若你之前关闭 auth 且依赖开放 CORS，请显式设置 `gateway.cors_origins` 或启用 `gateway.auth_enabled` —— auth 关闭时 CORS 不再默认放行任意来源。

**v2.5.0 变更日志：**

🟢 **余弦向量检索**

- `vec0` 表现在以 `distance_metric=cosine` 创建（此前默认 L2）。语义分数现在是真正的余弦相似度；纯 `--mode semantic` 不再返回离谱的大负数分数。启动时自动迁移检测缺失的度量并重建表。
- CLI `--mode vector` 与 `--mode fts` 现在正确映射到 Semantic / Keyword（此前都落到 Hybrid）。

🔴 **关键修复：嵌入维度校验**

- `LazyEmbedder` 对每个嵌入的长度与 `config.embedding.dimensions` 做校验。本地 ONNX 模型原生维度（如 768）与配置维度（默认 1024）不一致时现在显式报错，而不再产生被 `vec0` 静默拒绝的向量 —— 后者此前会导致向量索引为空且无任何提示。
- `rebuild` 现在统计并在错误报告（`stats.errors`）中暴露向量嵌入/插入失败，而不再在索引部分/全部为空时报告"成功"。

🔵 **安全**

- auth 关闭时网关 CORS 不再默认 `allow_origin(Any)`，改为限制 localhost 来源（`http(s)://localhost / 127.0.0.1 / [::1]`，任意端口），阻断公网站点跨域读取本地记忆库。显式 `cors_origins` 与 auth 开启路径不变。
- `sql` 子命令通过首 token 白名单（`SELECT/PRAGMA/EXPLAIN/WITH`）+ 引擎级 `PRAGMA query_only=ON` 强制只读，封堵 `REPLACE` / 可写 `PRAGMA` / `VACUUM` 绕过。
- 扩充凭据扫描模式（OpenAI `sk-proj-…`、Google `AIza…`、`github_pat_…`、`Bearer` token）。
- MCP stdio 服务器用 `catch_unwind` 隔离工具 panic，单个畸形请求不会击垮服务器。

🔵 **并发**

- 会话后管线在 LLM 抽取期间释放全局 DB 锁；`/capture` 在加锁前预计算嵌入；`store_atoms` 把网络 I/O（准入/嵌入）移出写事务。慢速 LLM/嵌入调用不再冻结整个网关或撑大 WAL。

🔵 **正确性**

- 被取代的 atom 从 `vec_bounded_memory` 删除索引，矛盾事实不再与替代版本同时出现在语义检索中。
- 批内去重：单次抽取批次内的重复 atom 现在能被检出（插入时实时更新 existing 集合）。
- role/time 搜索过滤不再低于 `top_k` 少返回（先多取再截断）。
- 图 `neighbors()` 每个实体只返回一次（取最近距离），修复多路径可达节点的重复。
- DashScope 查询使用 `text_type=query`（此前一律 `document`），提升该后端的检索相关性。
- `recall()` 的 L2/L1 token 预算按层计算，而非累计总量（此前低层被饿死）。
- `/capture` 通过 `vec_int8()` 以 INT8 存储 turn 向量 —— 此前写入的是 f32 原始字节、被 `vec0` 拒绝，导致网关写入的 turn 从未被向量索引。
- 有界记忆淘汰按总容量（而非仅 atom 预算）强制收敛、并写入审计日志；`reconcile_fix` 不再把 atom 重标为永不淘汰的 `manual`。
- `/stats` 查询失败返回 500 而非误导性的 0；FTS5 关键词查询做转义（标点不再触发语法错误）；畸形 `time_range` 与溢出/负值 `last_days` 做校验；修补若干 panic（仅含头部的记忆文件、早于 epoch 的文件 mtime）；chain/graph 查询中静默吞错的 `.ok()` 改为显式 no-rows 处理。

🔵 **质量**

- 188 个测试通过（6 个新增回归测试）；无新增 clippy 警告。

---

### 从 v2.4.0 升级到 v2.4.1

v2.4.1 修复 jieba 迁移后 `bounded_memory_fts` FTS 索引为空的问题。

升级步骤：

1. 替换二进制文件
2. 重启服务 — `bounded_memory_fts` 将使用 FTS5 `'rebuild'` 命令从 `bounded_memory` 源表自动重建
3. 运行 `asuna-memory doctor` 验证

**v2.4.1 变更摘要：**

🔴 **Critical 修复：`bounded_memory_fts` 迁移后为空**

- **根因**：`SELECT COUNT(*)` 在 external-content FTS5 表（`content='bounded_memory'`）上会委托到源表，返回源表行数（如 31）而非 FTS 索引行数（0）。backfill 函数用此 COUNT 判断是否跳过，导致始终跳过 — jieba 迁移后 FTS 索引永久为空
- **修复**：用 FTS5 内置 `'rebuild'` 命令替代不可靠的 COUNT 检查：`INSERT INTO bounded_memory_fts(bounded_memory_fts) VALUES('rebuild')`。此命令完全由 FTS5 引擎处理 — 删除所有索引条目并从内容表重新索引。幂等、快速、保证正确
- **影响**：HTTP `/recall` L1 FTS 搜索和查询 `bounded_memory_fts` 的外部工具现在返回正确结果

🔵 **代码质量**

- `test_bounded_memory_fts_backfill`：模拟 jieba 迁移清空 FTS 表，验证重启后 rebuild 恢复搜索
- 182/182 测试通过

---

### 从 v2.3.1 升级到 v2.4.0

v2.4.0 将 FTS5 分词器从 `unicode61` + 自定义 UDF（`tokenize_zh`）替换为 **jieba 原生 FTS5 分词器**，实现词级中文分词并消除外部工具的 `no such function: tokenize_zh` 报错。

升级步骤：

1. 替换二进制文件
2. 无需配置变更
3. 重启服务 — 自动迁移检测旧 `unicode61` 分词器并使用 jieba 重建 FTS 表
4. 运行 `asuna-memory doctor` 验证

**v2.4.0 变更摘要：**

🟢 **新增：Jieba 原生 FTS5 分词器**

- **词级中文分词**：用 jieba 词典分词替代字级 unigram（`unicode61` + `tokenize_zh` UDF）。"北京大学" 现在分词为 "北京 大学"（2 个词）而非 "北 京 大 学"（4 个字），搜索精度大幅提升
- **外部工具兼容**：FTS 触发器不再依赖 `tokenize_zh` UDF。外部工具（Python sqlite3、sqlite3 CLI 等）现在可以直接对 `turns` 和 `bounded_memory` 表执行 INSERT/UPDATE/DELETE，不再报 `no such function: tokenize_zh` 错误
- **自动迁移**：`init_schema()` 检测现有数据库中的旧 `unicode61` 分词器，自动删除/重建 FTS 表 + 触发器为 jieba。数据保留并重新索引
- **代码简化**：移除搜索查询、FTS backfill、rebuild 和删除操作中的所有 `tokenize_chinese()` 预处理。jieba 分词器在 FTS5 引擎内部处理分词

🔵 **代码质量**

- `rusqlite` 从 0.32 升级到 0.39（bundled SQLite 3.51.3）
- 添加 `sqlite-jieba-tokenizer 0.6` 作为 FTS5 分词器提供方
- `tokenize_zh` UDF 保留向后兼容（`asuna-memory sql` 可用）但标记为 `[Deprecated]`
- 新增 3 个测试：jieba 中文词搜索、英文搜索、unicode61→jieba 迁移
- 181/181 测试通过

---

### 从 v2.3.0 升级到 v2.3.1

v2.3.1 修复了 `reconcile_fix`（`doctor --fix` 使用）从有损覆盖 `.md` 改为无损合并两端数据。

升级步骤：

1. 替换二进制文件
2. 无需配置变更
3. 运行 `asuna-memory doctor` — 如有 DIVERGED 警告，`doctor --fix` 现在会合并而非覆盖

**v2.3.1 变更摘要：**

🔴 **Critical 修复：`reconcile_fix` 无损合并**

- **根因**：`reconcile_fix()` 用 SQLite 数据完全覆盖 `.md`。手动添加到 `.md` 的条目（尚未入库）在 `doctor --fix` 时静默丢失
- **修复**：重写为三步无损合并：(1) `.md` 独有条目 → INSERT 到 SQLite，(2) SQLite 独有条目 → 追加到 `.md`，(3) 两端都有 → 不变
- **Bug 修复**：修正 `datetime('now')`（TEXT）为 `time::now_unix_ms()`（INTEGER）匹配 `created_at`/`updated_at` 列类型；修正 `confidence = 0.5`（REAL）为 `'medium'`（TEXT）匹配 schema 类型
- **`sync_atoms_to_md()` 解耦**：不再调用 `reconcile_fix()` — atom 容量驱逐后直接从 DB 写 `.md`。防止被驱逐的 atom 因仍在 `.md` 中被合并逻辑重新插入（旧流程的回归问题）
- **`doctor --fix` 输出**：从 `"rewrote .md from SQLite"` 更新为 `"merged .md and SQLite"`

🔵 **代码质量**

- `test_reconcile_fix_preserves_md_only`：验证 `.md` 独有条目在合并后保留（2 条 `.md` + 1 条 DB → 两端各 3 条）
- `test_sync_atoms_no_regression`：验证被驱逐的 atom 不会重新出现在 `.md` 中
- `test_reconcile_fix_restores_consistency`：更新为无损语义（"corrupted" 作为 `.md` 独有条目被保留）
- 178/178 测试通过

---

### 从 v2.2.3 升级到 v2.3.0

v2.3.0 新增可配置向量维度、第三方向量 API 支持（OpenAI 兼容 + DashScope 原生）和可配置批次大小。

升级步骤：

1. 替换二进制文件
2. 更新 `config.json` — 如使用 API 后端，添加 `embedding` 字段（参见 [配置文件](README_ZH.md#配置文件)）
3. 如从本地 ONNX 切换到 API（或更改维度）：`asuna-memory rebuild --full`
4. 运行 `asuna-memory doctor` 验证

**v2.3.0 变更摘要：**

🟢 **新增：第三方向量 API 支持**

- **双后端**：当 `api_url` + `api_model` 已设置时自动使用 API 后端；否则回退到本地 ONNX
- **OpenAI 兼容格式**：支持 OpenAI、Azure、Ollama、vLLM、LiteLLM、SiliconFlow 等
- **DashScope 原生格式**：支持阿里 `text-embedding-v3/v4`，原生请求/响应格式和 `text_index` 排序
- **自动检测**：`api_format` 从 URL 自动检测 DashScope；可显式覆盖
- **环境变量注入密钥**：`AMS_EMBEDDING_API_KEY` 环境变量作为 `config.json` 的替代

🟢 **新增：可配置向量维度**

- **动态 `vec0` DDL**：`init_schema()` 从 `config.embedding.dimensions` 生成向量表 DDL，不再硬编码 768
- **自动迁移**：启动时检测维度不匹配，自动删除/重建 `vec_turns` 和 `vec_bounded_memory` 表
- **默认 1024 维**：推荐用于 `text-embedding-v4` 等模型的最佳质量/成本平衡
- **维度无关代码**：所有 SQL 查询使用参数化 `vec_int8()`——无硬编码维度假设

🟡 **性能：可配置批次大小**

- `embedding.batch_size` 现在实际控制 API 批次大小（之前硬编码为 32）
- DashScope 用户应设置 `"batch_size": 10`（API 限制）
- `rebuild` 和 `backfill` 均从 embedder 配置读取批次大小

🔵 **代码质量**

- `Db::dimensions()` / `set_dimensions()` 运行时维度配置
- `ApiEmbedder` 模块支持 OpenAI + DashScope 格式和 L2 归一化
- `LazyEmbedder` 重构为 `Backend` enum（Onnx/Api）
- 176/176 测试通过

---

### 从 v2.2.2 升级到 v2.2.3

v2.2.3 修复了 `vec_bounded_memory` 在 schema 迁移（float32→int8）后为空的问题，该问题导致有界记忆的语义搜索静默退化为纯 FTS。

升级步骤：

1. 替换二进制文件
2. 重启 `ams-gateway.service` — 启动时 `maybe_backfill_bounded_memory_vec()` 自动检测缺失向量索引的 atom 并重新嵌入
3. 运行 `asuna-memory doctor` 验证 `vec_bounded_memory` 数量与 atom 数量一致

**v2.2.3 变更摘要：**

🔴 **Critical 修复：vec_bounded_memory 自动回填**

- **根因**：`init_schema()` 有 `bounded_memory_fts` 的 backfill 但没有 `vec_bounded_memory` 的。float32→int8 迁移（v2.2.1）drop 并重建表后，已有 atom 条目的向量永久丢失——有界记忆的语义搜索静默退化为 FTS
- **修复**：新增 `Db::maybe_backfill_bounded_memory_vec()` 方法，检查 `bounded_memory` 中 `memory_type='atom'` 的条目是否缺少 `vec_bounded_memory` 索引，批量嵌入（32/批，Document 前缀）并事务性插入
- **自动触发**：在 `run_gateway()`（HTTP 模式）和 `ToolHandler::new()`（MCP 模式）启动时调用——backfill 失败不阻断服务启动（错误以 warning 记录）
- **幂等性**：已有向量的 atom 通过检查 `vec_bounded_memory` 现有 rowid 跳过；完全回填后重复启动零开销

🔵 **代码质量**

- `maybe_backfill_bounded_memory_vec()` 与现有 `maybe_backfill_bounded_memory_fts()` 模式对称
- 两个调用点：`transport/http.rs` 和 `mcp/tools.rs`，均使用 `if let Err` 优雅降级
- 170/170 测试通过

---

### 从 v2.2.1 升级到 v2.2.2

v2.2.2 新增增量重建模式：当 JSONL 文件未变化时，rebuild 自动跳过 Phase 1（元数据 + FTS）并从上次中断处继续 Phase 2（向量嵌入）。这修复了中断后必须从头重建的问题。

升级步骤：

1. 替换二进制文件
2. 无需配置变更
3. 运行 `asuna-memory rebuild` — 如果上次 rebuild 被中断，会自动从最后完成的批次继续

**v2.2.2 变更摘要：**

🟢 **新增：增量重建模式**

- **自动检测恢复场景**：`rebuild` 命令现在检查 DB 是否已有与 JSONL 文件匹配的数据。如果数量一致，跳过 Phase 1（元数据 + FTS）直接进入 Phase 2（向量嵌入）
- **`--full` 标志**：使用 `asuna-memory rebuild --full` 强制完整重建（忽略现有数据）
- **默认增量模式**：当 JSONL 数量与 DB session 数量一致时，rebuild 自动跳过 Phase 1，只嵌入缺失的向量
- **清晰日志**：指示当前运行模式（"增量模式" vs "完整重建模式")

🟡 **性能：Rebuild 断点续传**

- **Phase 1 跳过**：增量模式下，跳过昂贵的 sessions/turns/FTS 删除+插入（4020 个 sessions 约 7 秒）
- **向量恢复**：Phase 2 检查 `vec_turns` 中已存在的 rowid，只嵌入缺失的 turns
- **批次进度**：从最后完成的 320 条批次继续，而非从头开始
- **安全机制**：如果 JSONL 数量与 DB 数量不一致，自动回退到完整重建

🔵 **代码质量**

- `should_do_incremental_rebuild()` 辅助函数检测恢复场景
- `rebuild_from_jsonl_with_callback()` 新增 `full_rebuild: bool` 参数
- 所有测试用例更新为使用 `full_rebuild: true` 以保证测试隔离性
- 修改文件零新增 clippy 警告
- 170/170 测试通过

---

### 从 v2.2.0 升级到 v2.2.1

v2.2.1 统一向量存储格式：`vec_bounded_memory` 改用 INT8 量化（与 `vec_turns` 一致），存储降低 4 倍。

升级步骤：

1. 替换二进制文件
2. 重启 `ams-gateway.service` — 现有 `vec_bounded_memory` 数据（float32）在首次启动时自动迁移为 int8（旧向量被丢弃，下次管线运行时重新嵌入）
3. 运行 `asuna-memory doctor` 验证

**v2.2.1 变更摘要：**

🟡 **性能：向量存储格式统一**

- **Schema 变更**：`vec_bounded_memory` 虚拟表从 `float32[768]` 改为 `int8[768]`，与 `vec_turns` 格式一致 — **存储降低 4×**（每条 atom 从 3072 字节降至 768 字节）
- **写入路径**：`L1Extractor::store_atoms()` 在 Unique 和 Conflict 两个分支均改用 `quantize_to_int8()` + `vec_int8()`
- **读取路径**：`load_existing_embeddings()` 将 int8 字节解码回 f32（`byte as i8 as f32 / 127.0`）
- **搜索路径**：`RetrievalEngine::search_atoms()` 通过 `quantize_to_int8()` + `vec_int8()` 量化查询向量用于距离比较
- **迁移**：`Db::init_schema()` 检测旧 float32 schema 并自动 drop/recreate 为 int8 格式；现有 atom 向量被丢弃（下次管线运行时重新嵌入）

🔵 **代码质量**

- `quantize_to_int8` 从 `embedder::onnx` 导入到 `memory::l1` 和 `memory::retrieval`
- 修改文件零新增 clippy 警告
- 170/170 测试通过

---

### 从 v2.1.1 升级到 v2.2.0

v2.2.0 新增 LLM 实体提取（自动构建图谱 `mentions` 关系）和成长层双写（自动提取的 atoms 同步到 MEMORY.md，带容量感知的 LRU 驱逐）。

升级步骤：

1. 替换二进制文件
2. 无需配置变更（新增 `memory.atom_capacity_ratio` 默认 0.3）
3. 重启 `ams-gateway.service` — 新会话将自动提取实体并同步 atoms 到 MEMORY.md

**v2.2.0 变更摘要：**

🟢 **新增：LLM 实体提取用于图谱构建**

- **Atom entities 字段**：`Atom` 结构体新增 `entities: Vec<String>`，由 LLM 在提取 content/atom_type/confidence 时一并提取
- **LLM prompt 更新**：`extract_from_turns()` 系统提示词现在指示 LLM 提取专有名词、技术术语、产品名、人名和组织名（每个 atom 最多 5 个，使用内容原始语言）
- **图谱 mentions 关系**：管线将提取的实体传给 `integrate_atom_with_graph()`，自动创建 `mentions` 关系（atom → entity）
- **实体名过滤**：少于 2 个字符的名称被过滤，减少噪声

🟢 **新增：成长层双写**

- **MEMORY.md 同步**：`L1Extractor::store_atoms()` 现在双写 atoms 到 `bounded_memory` 表（DB）和 `MEMORY.md`（文件），解决了 `doctor` 报告 DB 多出 3 条的 DB/.md 不一致问题
- **容量感知驱逐**：`BoundedMemory::sync_atoms_to_md()` 管理 atom 容量，采用 LRU 驱逐——当 atom 预算（默认占 MEMORY.md 容量的 30%）超出时，最旧的 `memory_type='atom'` 条目被优先驱逐
- **手动条目保护**：`memory_type='manual'` 条目永远不会被驱逐；只有自动提取的 atoms 是驱逐候选
- **可配置比例**：`memory.atom_capacity_ratio`（默认 0.3）控制 MEMORY.md 中分配给 atoms 的比例

🔵 **代码质量**

- `BoundedMemory` 新增 `with_atom_capacity_ratio()` 构建器和 `sync_atoms_to_md()` 方法
- `L1Extractor` 新增 `with_growth()` 构建器用于可选的成长层集成
- `MemoryConfig` 新增 `atom_capacity_ratio` 字段，使用 `#[serde(default)]` 保持向后兼容
- 修改文件零新增 clippy 警告
- 170/170 测试通过

---

### 从 v2.1.0 升级到 v2.1.1

v2.1.1 优化了 `rebuild` 命令，采用两阶段事务拆分、批量提交和向量嵌入断点续传。

升级步骤：

1. 替换二进制文件
2. 无需配置变更
3. 运行 `asuna-memory rebuild` 以受益于改进的性能和崩溃恢复能力

**v2.1.1 变更摘要：**

🟡 **性能：Rebuild 事务优化**

- **两阶段重建**：Phase 1（元数据 + FTS）在单个快速事务中运行（~21秒）；Phase 2（向量嵌入）在分批事务中运行（每批 1000 turns，~30秒/批）
- **崩溃恢复**：之前，2小时的重建在一个巨大事务中运行——在 99% 时崩溃会丢失所有工作。现在，崩溃最多丢失当前批次（~30秒的工作）
- **断点续传**：向量嵌入阶段检查 `vec_turns` 中已存在的 turn_id，跳过已索引的向量。崩溃后重新运行 `rebuild` 只嵌入剩余的 turns
- **进度可见性**：`rebuild_from_jsonl_with_callback` 接受进度回调；MCP `rebuild_status` 现在显示每批向量嵌入的实时进度
- **WAL 管理**：更小的事务减少 WAL 文件增长（之前 27,742 turns 会产生 18MB+）

🔵 **代码质量**

- `rebuild_from_jsonl` 重构为 `rebuild_metadata()`（Phase 1）和 `rebuild_vectors()`（Phase 2）
- 新增 `RebuildStats.vectors_skipped` 字段用于断点续传可见性
- 零新增 clippy 警告
- 170/170 测试通过

---

### 从 v2.0.4 升级到 v2.1.0

v2.1.0 新增自动图谱构建管线，在会话结束时自动提取 L1 原子并构建知识图谱实体/关系。

升级步骤：

1. 替换二进制文件
2. 设置 LLM API 凭证：`export AMS_LLM_BASE_URL=https://api.deepseek.com/v1` 和 `export AMS_LLM_API_KEY=sk-...`
3. 在 `config.json` 中启用管线：`"pipeline": { "enable_extraction": true, "every_n_turns": 5 }`
4. 重启 `ams-gateway.service`
5. 会话结束时（触发 `/session/end`）将自动创建图谱实体/关系

**v2.1.0 变更摘要：**

🟢 **新增：自动图谱构建管线**

- **会话后 L1 提取**：调用 `/session/end` 时，网关启动后台任务读取会话 turns，通过 LLM 提取原子事实（`L1Extractor`），存储带嵌入的 atoms，并集成到知识图谱（`integrate_atom_with_graph`）
- **配置驱动**：管线由 `config.json` 中的 `pipeline.enable_extraction`（默认: false）和 `graph.enabled`（默认: true）控制。短于 `pipeline.every_n_turns`（默认: 5）的会话被跳过
- **非阻塞**：管线在 `tokio::task::spawn_blocking` 中运行，避免 LLM 调用（~2-5s）期间饿死 HTTP 服务器
- **LLM 客户端**：`LlmClient` 现在实现 `Clone` 并新增 `from_config(&LlmConfig)` 构造器；从 `AMS_LLM_BASE_URL` / `AMS_LLM_API_KEY` / `AMS_LLM_MODEL` 环境变量或 `config.json` 的 `llm` 节读取
- **AppState 扩展**：HTTP 网关状态新增 `llm: Option<Arc<LlmClient>>`；LLM 未配置时（Lite 模式）管线优雅跳过
- **响应字段**：`/session/end` 现在返回 `"pipeline": "spawned"` 或 `"skipped (no LLM configured)"` 而非通用消息

🔵 **代码质量**

- 新增模块 `transport/pipeline.rs` — 隔离管线逻辑（~180 行）
- `transport/mod.rs` 更新为导出 `pipeline` 模块
- 修改文件零新增 clippy 警告
- 170/170 测试通过

---

### 从 v2.0.3 升级到 v2.0.4

v2.0.4 修复了 MCP serve 进程在找不到 `libonnxruntime.so` 时崩溃的问题，导致 `search_sessions` 返回 "Connection closed"。

升级步骤：

1. 替换二进制 **及** `libonnxruntime.so` 文件（两者均包含在 release 压缩包中）
2. 重启 `ams-gateway.service` — 二进制现在会自动从同目录、`~/.asuna/lib/` 或 `/usr/local/lib/` 发现 `libonnxruntime.so`
3. 运行 `asuna-memory doctor` — 若找到 `.so` 则显示 `嵌入引擎状态: OK`，否则输出明确的修复指引

**v2.0.4 变更摘要：**

🔴 **Critical 修复**

- **MCP serve 因 ONNX Runtime 缺失崩溃**：`ort` crate（`load-dynamic` feature）在 `libonnxruntime.so` 不可加载时直接 panic。新增 `init_ort_library_path()` 在任何 `ort` 调用之前自动从可执行文件目录、`~/.asuna/lib/` 或标准系统路径（`/usr/lib`、`/usr/local/lib`）发现动态库并设置 `ORT_DYLIB_PATH`。若库确实不存在，`ort_available()` 通过 `libloading` 安全探测并缓存失败状态，使系统优雅降级为关键词搜索而非进程崩溃。

🟡 **Docker 与安装**

- **Dockerfile**：运行时镜像从 Microsoft 官方 release 安装 ONNX Runtime（通过 `TARGETARCH` 自动选择 x64/aarch64），合并为单层 `RUN`
- **安装文档**：README 和 `for_ai.md` 新增 `sudo mv libonnxruntime.so* /usr/local/lib/` 步骤；补充自动发现行为说明
- **`doctor` 命令**：ORT 不可用时输出可操作的修复指引（`LD_LIBRARY_PATH`、`ORT_DYLIB_PATH`、标准路径建议）

🔵 **代码质量**

- `libloading` 升级为直接依赖（原已是 `ort` 的传递依赖）
- `OnceCell<bool>` 全局缓存 ORT 探测结果（首次检查后零开销）
- 实例级 `load_failed` 缓存避免重复查询全局缓存

---

### 从 v2.0.2 升级到 v2.0.3

v2.0.3 修复了未迁移数据库上 L1 FTS 检索失败、WAL 数据不可见，以及 `/capture` 网关端点的可靠性问题。

升级步骤：

1. 替换二进制文件
2. 重启 `ams-gateway.service`（触发 `wal_checkpoint(TRUNCATE)`，将 WAL 中积压的数据刷入主 DB 文件）
3. 运行 `asuna-memory rebuild` 补全之前通过 gateway 写入时缺失的向量嵌入
4. 运行 `asuna-memory doctor` 验证

**v2.0.3 变更摘要：**

🔴 **Critical 修复**

- **L1 FTS 列名不匹配**：SQL 引用了 `confidence_score`（REAL，P3 迁移列），但未迁移的数据库上该列可能不存在，导致 `"no such column: bm.confidence_score"` 错误。所有查询改为使用始终存在的 `confidence`（TEXT）列 + `CASE` 映射（`'high'`→1.0 / `'medium'`→0.5 / `'low'`→0.25）。影响 L1 FTS 召回、chain 查询、检索降级排序和批量搜索。
- **WAL 永不 checkpoint**：`Db::open()` 启动时执行 `PRAGMA wal_checkpoint(TRUNCATE)`，将长驻 gateway 进程堆积在 WAL 中的数据刷入主 DB 文件。修复了外部工具（`asuna-memory sql`、MCP serve 子进程）看到空表/旧表而数据实际在 WAL 里的问题。

🟡 **`/capture` 网关端点重构**

- **事务原子性恢复**：Session + turns INSERT 包裹在 `unchecked_transaction()` 中，防止操作中途失败导致半写入状态
- **向量嵌入生成**：`/capture` 现在通过 `embed_document()`（Document 任务前缀）为 turn 生成嵌入并写入 `vec_turns`，使 gateway 写入的 turn 可被 L0 向量搜索召回
- **Embedder 锁优化**：锁在循环外一次性获取，而非每 turn 重复获取/释放，降低并发请求的锁竞争
- **JSONL 归档**：Turn 现在追加到 JSONL 文件（使用 `OpenOptions::append`），与 `save_session` MCP 路径对齐，支持归档和 `rebuild`
- **错误可见性**：`vec_turns` 写入失败和 JSONL 写入失败现在输出 `tracing::debug` / `tracing::warn` 日志，不再静默丢弃
- **TOCTOU 安全的 JSONL 创建**：先 `open()` 后检查 `file.metadata().len()`，替代先 `path.exists()` 后 `open()` 的竞态模式

🔵 **代码质量**

- `confidence_text()` 从 `chain.rs` 提取到 `memory/mod.rs`，减少跨模块耦合
- `parse_timestamp()` 辅助函数消除了 capture 中重复 3 次的时间戳解析
- preview 长度使用 `config.conversation.preview_length` 替代硬编码 500

---

### 从 v1.3.0 升级到 v1.3.1

v1.3.1 修复了 v1.3.0 的 6 个已知 Bug，新增模型自动下载和多个 CLI 安全工具。

升级步骤：

1. 替换二进制文件
2. 运行 `asuna-memory doctor --fix` 修复 DB/.md 不一致（若有）
3. 运行 `asuna-memory model-download` 下载嵌入模型（若之前未手动放置）
4. 运行 `asuna-memory doctor` 验证全部 OK

**v1.3.1 变更摘要：**

🔴 **Critical 修复**

- **嵌入维度错误**：tarball 版 `asuna-memory` 输出 10 维而非 768 维。修复为优先选择 `sentence_embedding` 输出（2D pooled），回退到 `last_hidden_state` + masked mean pooling
- **rebuild_index 超时**：MCP 调用 `rebuild_index` 改为后台异步执行，新增 `rebuild_status` 查询进度，不再阻塞至超时
- **DB/.md 不同步**：成长层写操作改为 SQLite FIRST → .md LAST 顺序，新增 `reconcile_check` / `reconcile_fix` 和 `doctor --fix` 修复命令

🟡 **新增功能**

- **`model-download` CLI**：从 GitHub Release Assets 下载 EmbeddingGemma 模型（~300MB），替代手动放置
- **`delete-turn` CLI**：安全删除 turn（自动清理 FTS + 向量索引，解决外部工具 `tokenize_zh` UDF 缺失问题）
- **`sql` CLI**：只读 SQL 查询（进程内 UDF 可用）
- **`doctor --fix`**：自动修复 DB/.md 不一致
- **`rebuild_status` MCP 工具**：查询异步 rebuild 进度
- **`graph` 配置检测**：`doctor` 提示 config.json 缺少 `graph` 配置段

🔵 **质量改进**

- `memory_update` / `memory_remove` 现在正确传递 `session_id` 到审计日志
- 移除 3 个未使用依赖（`thiserror`、`reqwest`、`uuid`），净减 ~40 个传递依赖
- 移除死代码模块（`download.rs`、`id.rs`）和 6 个零调用方法
- `server.rs` 序列化失败不再 panic（回退到内部错误 JSON）
- 魔法数字集中化（`MS_PER_DAY`、`JSONRPC_VERSION`）

---

### 从 v1.2.1 升级到 v1.3.0

v1.3.0 在事实层和成长层之外新增**图谱记忆层**（第三层）。事实层和成长层一字不动；旧数据完全兼容。

升级步骤：

1. 替换二进制文件
2. 首次启动时 `init_schema` 自动建 `entities` + `relations` 两张表
3. 运行 `asuna-memory doctor`，预期看到：
   - `图谱: ENABLED (0 entities, 0 relations)`

无需 `rebuild`：图谱由 agent 累积，重建对图谱无意义。

**v1.3.0 变更摘要：**

🟢 **新增 · 图谱记忆层**

- 同 SQLite 数据库内新增 `entities` 和 `relations` 两张表，零新依赖
- 5 个 MCP 工具：`graph_assert` / `graph_neighbors` / `graph_path` / `graph_link_entity` / `graph_prune_dangling`
- canonical 归一化（lowercase + trim + 折空白），不做 fuzzy / 语义合并
- `save_session` 返回 `graph_pending` 软提示，列出尚未被图谱引用的 turn_id
- `doctor --verbose` 显示图谱覆盖率和悬空引用诊断
- 不调 LLM：图谱内容由 agent 自主断言，可选规则抽取也未引入

🟡 **API 表面**

- `Config.graph.enabled` / `Config.graph.remind_on_save`（serde default，老配置零迁移）
- `graph.enabled = false` 时所有图谱 MCP 工具返回 `"graph disabled in config"`
- 二进制体积不变（不引入新 crate）

---

### 从 v1.2.0 升级到 v1.2.1（强烈推荐）

v1.2.1 是一个**安全与质量加固**版本，修复了 1 个 Critical 级别的**路径穿越漏洞**和多个数据正确性问题。所有用户应当尽快升级。

```bash
# 1. 替换二进制文件

# 2. 重建索引（让向量召回质量充分受益于 query/document 前缀分离）
asuna-memory rebuild

# 3. 验证
asuna-memory doctor
# 预期新增字段：
#   版本: v1.2.1
#   外键约束: ON
```

**v1.2.1 变更摘要：**

**🔴 Critical 修复：**

- **路径穿越漏洞**：`memory_write` / `memory_update` / `memory_remove` 的 `target` 参数不再被信任直接拼路径，改为白名单 (`memory` / `user`) 严格校验，杜绝 `../../foo` 之类穿越攻击。

**🟠 Important 修复：**

- **EmbeddingGemma 前缀分离**：保存对话和重建索引时使用 `title: none | text:` (Document) 前缀；搜索查询使用 `task: search result | query:` (Query) 前缀。两者不再共用 query 前缀，召回质量显著提升（**升级后强烈建议 `rebuild`**）。
- **JSONL/SQLite 原子化**：`save_session` 改为 _DB 事务 → commit → 写 JSONL_ 顺序，且事务任意失败自动 `ROLLBACK`。彻底消除了"JSONL 已落盘但 DB 半写"的残骸状态。
- **LIKE 通配符注入**：`memory_update` / `memory_remove` 的 SQLite LIKE 子句改为 `ESCAPE '\\'` 模式，并对 `% _ \` 转义；同时改为**条目级（§ 分隔）**匹配，避免子串误改无关条目。
- **§ 分隔符鲁棒性**：连续删除多条相邻条目不再残留 `§§§`；删除最后一条只留 metadata header；删除首条不留前缀 `\n§\n`。
- **中文长内容 panic**：审计日志的内容截取从字节切片改为 `chars().take(N)`，多字节字符不再触发 panic。
- **外键约束**：默认开启 `PRAGMA foreign_keys = ON`，防止 `turns` 引用悬空 `session_id`。
- **save_session 严格校验**：`timestamp` / `role` / `content` 任一缺失立即报错；`role` 必须在 `user` / `assistant` / `tool_call` / `system` 内，不再静默吞错为 `user`。

**🟡 Minor 改进：**

- **ONNX 动态 padding**：tokenizer 不再恒填 2048，按 batch 内最长长度动态 pad，对 preview 短文本提速 5–20×。
- **凭据正则缓存**：安全扫描的 5 条凭据正则编译一次复用，扫描热路径不再每次重新编译。
- **模型下载完整性**：流式写到 `.partial` 临时文件，校验 `Content-Length` 后原子 rename，避免中断后残留半文件被误判为完成。
- **doctor 增强**：新增版本号 / 外键状态 / 嵌入向量维度展示。
- **配置字段接入**：`conversation.preview_length` / `search.default_top_k` / `search.search_mode` / `memory.security_scan` 现在真正生效。
- **e2e 测试入库**：6 个端到端测试从孤儿文件接入测试套件（覆盖 save→搜索、覆盖写入、删除残留、rebuild 一致性）。
- **死列清理**：`turns.embedding BLOB` 从 schema 移除（向量始终存在 `vec_turns` 虚表）。
- **未使用依赖**：移除 `indicatif`，新增 `once_cell` / `tempfile (dev)`。

> 注意：旧版数据库中的 `turns.embedding` 列会保留（SQLite IF NOT EXISTS 语义），不会回写也不会迁移，无害。

---

### 从 v1.1.4 升级到 v1.2.0

v1.2.0 是一个**可靠性与安全性加固**版本，修复了 2 个 Critical 级别的数据一致性问题和 8 个 Important 级别的功能缺陷。

```bash
# 1. 替换二进制文件

# 2. 重建索引以应用 char_count 修正（字节数 → 字符数）
asuna-memory rebuild

# 3. 验证
asuna-memory doctor
```

**v1.2.0 变更摘要：**

**🔴 Critical 修复：**

- **事务安全**：`save_session` 和 `rebuild` 的所有数据库写操作现在包裹在 `BEGIN IMMEDIATE ... COMMIT` 事务中，进程崩溃时不再导致数据库处于半写入不一致状态

**🟡 Important 修复：**

- **模型流式下载**：大模型文件不再完整加载到内存，改用流式 `io::copy` 写入磁盘，避免内存受限环境下 OOM
- **char_count 修正**：`turns.char_count` 字段从 UTF-8 字节数修正为 Unicode 字符数，中文内容不再虚高 3 倍
- **unsafe FFI 文档化**：sqlite-vec 扩展注册的 unsafe `transmute` 添加了完整的 SAFETY 注释和 ABI 兼容性说明
- **成长层 update() 修复**：仅在 body 上做替换，不再意外修改 metadata header；替换后自动更新时间戳；同步更新 SQLite `bounded_memory` 表
- **成长层 remove() 修复**：删除操作现在同步清理 SQLite `bounded_memory` 表
- **查询优化**：`list_entries()` 合并了对同一 session_id 的重复查询
- **MCP 错误处理文档化**：tools/call 的 `content + isError` 错误格式添加了 MCP 协议规范引用

**🟢 Minor 改进：**

- **空 turns 校验**：`save_session` 在解析前验证 turns 非空
- **时间戳安全**：`unix_ms_to_iso()` 对无效时间戳使用 epoch fallback
- **废弃 db_path 字段**：`config.json` 中的 `db_path` 字段标记为废弃，保持向后兼容

---

### 从 v1.1.3 升级到 v1.1.4

v1.1.4 修复了在某些情况下 `rebuild` 命令后向量索引回零的回归问题，并优化了重建性能。

```bash
# 1. 替换二进制文件

# 2. 重新执行重建以恢复可能回零的向量索引
asuna-memory rebuild
```

**v1.1.4 变更摘要：**

- **向量索引回归修复**：解决了 SQLite `vec0` 虚拟表在 `rebuild` 过程中由于读写游标并发冲突导致的静默写入失败。
- **重建性能优化**：合并了 FTS 和向量索引重建的查询路径，减少 50% 的数据库 IO，提升了大数据量下的重建速度。
- **错误诊断增强**：将原有的静默错误忽略改为 `warn!` 日志输出，提升了系统的可观测性。

---

### 从任意旧版本升级到 v1.1.3

v1.1.3 解决了遗留数据库由于早期 FTS 虚拟表结构而导致的 `Content in the virtual table is corrupt` 运行时损坏问题。

```bash
# 1. 替换二进制文件

# 2. 正常运行即可。如果有必要也可以运行校验：
asuna-memory doctor
```

**v1.1.3 变更摘要：**

- **自动 Schema 迁移**：对于基于旧版 (external-content) 建立的 sqlite 数据库，自动实施了至新型 contentless 结构的转换。
- **Trigger 更新保障**：针对老版本包含错误定义的同步触发器，新增 Drop And Re-create 检查逻辑，杜绝新代码跑出旧版行为，一劳永逸解决了在导入或者检索中随机抛出的虚表损坏 Panic。

---

### 从 v1.1.x 升级到 v1.1.2

v1.1.2 解决了在某些环境下 CLI 模式下中文搜索失效的问题。强烈建议所有用户升级。

```bash
# 1. 替换二进制文件

# 2. 强制重建索引（以应用增强的分词保障）
asuna-memory rebuild
```

**v1.1.2 变更摘要：**

- **FTS 稳定性增强**：将 Rebuild 阶段的分词逻辑从 SQL 层移回 Rust 层，确保在所有系统环境下分词 Token 的一致性。
- **搜索诊断输出**：CLI `search` 现在会显示分词后的结果，方便调试。

---

### 从 v1.0.x 升级到 v1.1.0

v1.1.0 修复了向量数据库未写入的问题。升级后需要重建索引以补全向量数据：

```bash
# 1. 替换二进制文件

# 2. 重建索引（会同时重建 FTS 和向量索引）
asuna-memory rebuild

# 3. 验证
asuna-memory doctor
# 预期输出包含：
#   索引统计: 10 会话, 24 轮对话, 24 个向量
```

**v1.1.0 变更摘要：**

- `rebuild` 现在会为每条 turn 生成 int8 向量并写入 `vec_turns` 表
- `save_session` / `import` 在嵌入模型可用时自动生成向量
- `doctor` 现在显示向量索引数量
- 所有写入路径（save / import / rebuild / MCP）共享统一的嵌入管道
