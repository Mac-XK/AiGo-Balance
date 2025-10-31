# AiGo Balance

在 VS Code 中查看与管理 Augment Code 余额，支持多账号管理和智能 Token 识别。

## 功能

- 状态栏
  - 🔋 实时显示“当前可用余额”
  - 🎨 阈值配色（绿/橙/红），失败红底提示
  - 🛈 悬停显示：邮箱、套餐、计费周期、到期时间
- 侧边栏仪表盘（AiGo Balance）
  - 👥 多账号管理：添加/查询/切换/删除
  - 🧠 智能 Token 识别：支持 Portal URL / Portal Token / Access Token，内部自动规范化，避免 401
  - 🔎 一键查询：点击“查询”即实时刷新，并与顶部余额保持一致
  - 🧾 账号详情：邮箱、余额、下次扣费日、禁用状态等
  - 📋 一键复制：复制 Token / Portal URL / Tenant URL
  - 🧰 可选：一键注入 Augment 插件（VS Code / Cursor）的自动登录能力


## 安装与配置

1. 安装扩展（或从 VSIX 安装）
2. 首次配置方式（二选一）：
   - 手动：登录 [Augment 官网](https://augmentcode.com) → Payment history → 复制链接中的 token → VS Code 设置填写 `augmentBalance.token`
   - 仪表盘导入：在侧边栏仪表盘中，粘贴 Session，一键提取并添加账号（推荐）
3. （可选）设置更新间隔：`augmentBalance.updateInterval`（默认 300 秒）

## 使用

- 状态栏
  - 直接显示余额，点击可打开快捷菜单（设置 / 购买额度）
- 仪表盘（视图名：AiGo Balance）
  - 添加账号：支持 Session 导入（自动提取 Access Token、邮箱、Portal URL）
  - 查询：实时刷新该账号数据
  - 切换：将该账号设为当前账号（状态栏随之更新）
  - 删除：移除账号
  - 高级：可选执行“注入”以自动登录 Augment 插件（需系统密码）
- 命令面板
  - `AiGo Balance: 显示菜单`
  - `AiGo Balance: 刷新余额`
  - `AiGo Balance: 打开充值页面`
  - `AiGo Balance: 打开设置`



## 状态说明

- ✅ 绿色：余额充足（≥15000）
- ⚠️ 橙色：余额较低（3000 ~ 15000）
- 🈲 红色：余额极低（< 3000）
- ⚙️ 灰色：未配置
- ❌ 红底：获取失败

## 更新日志

### v1.4.2
- 📝 文档更新：移除本地存储相关描述
- 🔁 一致性优化：查询结果与顶部余额保持一致
- 🛠️ 若干体验优化与修复

### v1.4.1
- ✨ 新增侧边栏仪表盘，多账号管理：添加/查询/切换/删除/复制
- 🧠 Token 智能识别（Portal URL / Portal Token / Access Token）统一为 Portal Token 调用
- 🔁 修复“顶部余额与账号列表不一致”，任意入口刷新保持一致
- 🛡️ 优化错误处理与稳定性

### v1.2.0
- 使用最新 API 端点（`/ledger_summary`）
- 定价单位更新为 Credits；显示详细额度块
- 状态栏可直达购买页面；优化图标与到期时间展示

## 许可证

MIT License
