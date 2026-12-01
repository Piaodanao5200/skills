# 来源清单

每个 skill 的出处、版本、审阅结论。更新时按这里回到原始仓库比对。

| skill | 来源仓库 | 路径 | 提交 SHA | 装入日期 | 审阅 |
|---|---|---|---|---|---|
| `find-skills` | `vercel-labs/skills` | `skills/find-skills/SKILL.md` | `a41bdd0` | 2026-11-16 | 纯指令，无脚本 |
| ~~`s7-1200-plc-guide`~~ | cangjie 蒸馏《S7-1200 系统手册》 | 无原始仓库，工作区已删 | 无 | 2026-11-16 蒸馏，11-17 迁入，**11-26 前已卸载** | 已按要求卸载（git `21ce1c4`），实体与挂载均已删；本行仅留档 |

## 审阅记录

### quarkclouddrive

- **来源**：夸克网盘官方 `pdds.quark.cn` 直链，`quarkclouddrive-1.0.26.zip`，289,572 字节，SHA256 `0a9fe8de53007cfa98fe27261c6aaf4dbedbf1452076212e7fdc40266b44eac7`。
- **内容**：SKILL.md 40KB + references 12 篇 + 三个脚本；`scripts/quark-drive.cjs` 647KB（压缩后的官方 CLI），`install.sh` / `uninstall.sh`。
- **审阅结论**：域名全部指向 `open-api-drive.quark.cn`、`pan.quark.cn` 等夸克官方，另有 `px.effirst.com`、`erpx.effirst.com`、`px.wpk.quark.cn` 三个埋点/统计域名。无 `eval`；`child_process` 只用于取机器 ID 与打开浏览器。
- **风险**：`install.sh` 会请求服务端拿版本与下载地址并**覆盖安装自身**（等于一条自动更新通道）。本机装的是已审阅的 1.0.26，故**不执行该脚本**；升级须先人工比对。
- **令牌**：登录后写在 `quarkclouddrive/deepseek/config.json`（accessToken / refreshToken）。已在仓库 `.gitignore` 排除，绝不入库。


### s7-1200-plc-guide（已卸载，留档）

- 2026-11-26 核对：git 记录 `21ce1c4 remove s7-1200-plc-guide (user requested uninstall)`，磁盘已无残留（全盘 5 层扫描，仅本文件提到它）。
- 结论：不是丢失，是按要求删的。以后要恢复，从该提交之前的版本取回，再跑 `挂载.cmd`。

### find-skills

- **来源**：官方 `vercel-labs/skills`，非第三方 fork。skills.sh 排名第一，190 万+ 安装量。
- **内容**：单文件 `SKILL.md`，5472 字节，无 `scripts/`、无 `node_modules`、无网络请求代码。全部是指令文字，由 agent 自己执行。
- **依赖**：`npx skills` CLI。本机已验证可用，版本 1.8.1，`find` 在无 TTY 环境下正常返回。
- **风险**：skill 指导 agent 用 `npx skills add <pkg> -g -y` 安装第三方 skill，`-y` 跳过确认。**真正危险的是它要装的包，不是这个 skill 本身。** 装任何包之前必须自己看过源码。

## 已知冲突

`npx skills add -g` 会把 skill 装进各 agent 的 skills 目录（实体副本），**绕过本仓库的 Junction 机制**。同一 skill 可能在 4 个 agent 目录里各存一份，`check.ps1` 也认不出它们属于本仓库。

因此约定：

| 操作 | 用什么 |
|---|---|
| 搜索 skill | `npx skills find <关键词>` （只读，安全） |
| 安装 | 把 `SKILL.md` 拉进 `skills/<名称>/`，再跑 `挂载.cmd` |
| 不要用 | `npx skills add`、`npx skills update` |
