# Enzonic 自动续期（Discord Bot 免费档）

## Secrets 配置说明

| Secret 名称 | 是否必填 | 说明 |
| --- | --- | --- |
| `EMAIL` | ✅ 必填 | 登录和通知使用的 Email,必须填写 |
| `PASSWORD` | ✅ 必填 | 登录密码,必填 |
| `NODE_LINK` | ❌ 可选 | 代理链接（如 vless:// vmess:// trojan:// hysteria2:// tuic:// anytls:// socks5:// ），CI 里由 `setup_proxy.sh` 起 sing-box，脚本读 `IS_PROXY` / `PROXY_SERVER` 挂代理 |
| `TG_BOT_TOKEN` | ❌ 可选 | Telegram Bot Token（用于发送通知） |
| `TG_CHAT_ID` | ❌ 可选 | Telegram Chat ID（接收通知的用户或群组 ID） |
