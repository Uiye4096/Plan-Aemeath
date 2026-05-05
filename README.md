# AstrBot — 爱弥斯 (Aemeath)

基于 [AstrBot](https://github.com/AstrBotDevs/AstrBot) v4.24.2 搭建的微信/QQ 聊天机器人，角色设定为《鸣潮》中的爱弥斯（飞行雪绒）。

## 目录结构

```
astrbot-aemeath/
├── data/
│   ├── cmd_config.json     ← 主配置文件
│   ├── data_v4.db          ← 数据库（人设存储于此）
│   ├── config/             ← 多配置文件
│   ├── plugins/            ← 插件目录
│   └── temp/               ← 临时文件
├── .astrbot                ← 项目标识
└── README.md
```

## 已配置

| 组件 | 详情 |
|------|------|
| LLM | DeepSeek (`deepseek-chat`)，API Key 从 `~/.local/share/opencode/auth.json` 读取 |
| Persona | 爱弥斯（飞行雪绒），人设存储在 `data/data_v4.db` 的 `personas` 表 |
| Provider | `openai_chat_completion` → `api.deepseek.com/v1` |

## 启动/停止

```bash
cd ~/Desktop/astrbot-aemeath

# 启动
astrbot run &

# 停止
pkill -f "astrbot run"
```

WebUI: `http://localhost:6185`（账号/密码: `astrbot` / `astrbot`）

## 微信通道状态

**未就绪。** WeChat ClawBot 个人号 API 在扫码后持续返回 `session timeout`（errcode -14），导致无法接收消息。

尝试过的方案：
- QR 扫码登录 → 登录确认成功，但 token 立即失效
- 清除 token 重新扫码 → 结果相同
- 登录确认后 0.2 秒内调 API → 仍返回 session timeout
- Mac 微信 ClawBot 插件已安装，但不影响结果

当前未接入任何消息平台。

## 备选消息通道

- **QQ**: NapCatQQ + OneBot v11 → AstrBot 原生支持，5 分钟部署
- **Telegram**: 创建 Bot 获取 Token → AstrBot 原生支持
- **钉钉/飞书**: AstrBot 原生支持

## 备注

- AstrBot 重启后 WeChat token 会失效，需重新扫码。如需修改白名单等配置，改用 WebUI。
- `log_level` 在 `data/cmd_config.json` 中，可选 `DEBUG` / `INFO`。
- 人设 Prompt 在数据库中，可通过 WebUI 的「人格设定」或直接操作 SQLite 修改。
