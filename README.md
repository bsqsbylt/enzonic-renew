# Enzonic 自动续期（Discord Bot 免费档）

## Secrets 配置说明

| Secret 名称 | 是否必填 | 说明 |
| --- | --- | --- |
| `EMAIL` | ✅ 必填 | 登录和通知使用的 Email,必须填写 |
| `PASSWORD` | ⚠️ 二选一 | 登录密码。未配置 `CLERK_CLIENT` 时必填 |
| `CLERK_CLIENT` | ⚠️ 二选一 | Clerk 的 `__client` cookie 值。配置后免密码、免邮箱验证码登录（**推荐**）；失效时从浏览器重新导出 |
| `NODE_LINK` | ❌ 可选 | 代理链接（如 vless:// vmess:// trojan:// hysteria2:// tuic:// anytls:// socks5:// ），CI 里由 `setup_proxy.sh` 起 sing-box，脚本读 `IS_PROXY` / `PROXY_SERVER` 挂代理 |
| `TG_BOT_TOKEN` | ❌ 可选 | Telegram Bot Token（用于发送通知） |
| `TG_CHAT_ID` | ❌ 可选 | Telegram Chat ID（接收通知的用户或群组 ID） |
