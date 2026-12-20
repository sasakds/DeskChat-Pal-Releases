# DeskChat Pal v1.10.3 更新说明

**发布状态：未签名的 Windows x64 正式版（unsigned）。** 承接 v1.10.2，继续修复后续独立测试发现的缺陷。

- **执行授权架构修复：** 非只读命令不再接受调用方布尔 `approved:true` 或自报 `approvedBy`；只接受主进程签发的一次性 grant，绑定命令、权限模式和审批来源，60秒有效期，执行一次后立即失效，重放或伪造被拒绝。生产调用方 tool-runner 已改为审批后签发 grant。
- **数据形状损坏加固：** 语法合法但域形状错误（`null`、数组、缺少必需数组字段、或数组内含 `null` 等坏元素）的 memory、KB index、context-switches、旧 schedule、skills state/skillstore 元数据，不再静默返回错误形状或崩溃后被覆盖；改为按字节隔离到 `.bak` 并返回安全默认。新增 DQ8/DQ9。
- 保留 v1.10.2 的 `skills/state.json` 隔离崩溃修复与 v1.10.1 的两类 HIGH 数据完整性修复。
- 回归：全量 **1,294 PASS / 0 FAIL**（含 strict typecheck）。仍为未签名构建；升级前建议备份数据目录。
