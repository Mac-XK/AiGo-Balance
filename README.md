# AiGo Balance

在 VS Code 状态栏显示 Augment Code 剩余额度。

## 功能

- 🔋 状态栏实时显示余额
- 🎨 余额不足时颜色警告（绿/橙/红）
- 📊 鼠标悬停查看详细信息（邮箱、套餐、到期时间）
- ⚙️ 自动更新（可自定义间隔）
- 💳 快速充值链接

## 安装配置

1. 安装扩展
2. 获取 Token：登录 [Augment 官网](https://augmentcode.com) → 点击 Payment history → 复制链接中的 token
3. 打开 VS Code 设置，搜索 `augmentBalance.token`，粘贴 token
4. （可选）设置更新间隔：`augmentBalance.updateInterval`（默认 300 秒）

## 使用

- **查看余额**：状态栏右侧显示（如：✅ 23620.00）
- **查看详情**：鼠标悬停状态栏查看详细信息
- **快捷菜单**：点击状态栏显示菜单
  - ⚙️ 打开设置
  - 💳 购买额度
- **命令面板**：
  - `AiGo Balance: 显示菜单`
  - `AiGo Balance: 刷新余额`
  - `AiGo Balance: 打开充值页面`
  - `AiGo Balance: 打开设置`

## 状态说明

- ✅ 绿色：余额充足（≥15000）
- ⚠️ 橙色：余额较低（3000-15000）
- 🈲 红色：余额极低（<3000）
- ⚙️ 灰色：未配置
- ❌ 红色背景：获取失败

## 更新日志

### v1.2.0
- 使用最新 API 端点（`/ledger_summary`）
- 定价单位更新为 Credits
- 支持显示详细额度块信息
- 点击状态栏直接跳转到购买页面
- 优化图标显示逻辑（✅/⚠️/🈲）
- 显示计费周期到期时间
- Tooltip 中显示购买链接提示

## 许可证

MIT License
