# DeskChat Pal v1.10.4 更新说明

**发布状态：未签名的 Windows x64 正式版（unsigned）。** 承接 v1.10.3，补齐数据损坏形状校验的最后两个消费端。

- `skills-import` 导入后写 `skills/meta.json`、`automation/assist` 迁移旧 `schedules.json` 均改用 `readJsonChecked`：合法 JSON 但域形状错误（如 `null`、元素类型错）不再静默回退/覆盖，改为按字节隔离为 `.bak`。
- 生产代码中旧的直接 `store.readJson(` 调用除 `store` 自身外已清零。
- 保留 v1.10.3 的一次性 grant、DQ8/DQ9 修复，以及 v1.10.1/v1.10.2 的全部数据完整性修复。
- 新增 DQ10；全量 **1,297 PASS / 0 FAIL**（含 strict typecheck）。仍为未签名构建；升级前建议备份数据目录。
