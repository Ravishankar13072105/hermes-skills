# Telegram Bot Setup for Hermes Agent

## 1. Create Bot via BotFather
1. Open Telegram → search **@BotFather**
2. Send `/newbot`
3. Name: `Labfogre AI` (or preferred)
4. Username: `labfogre_ai_bot` (must end in `_bot`)
5. **Save token** — format: `123456789:ABCdefGhIJKlmNoPQRsTUVwxyZ`

## 2. Get Your Chat ID
- Message **@userinfobot** → start → reply contains your numeric `chat_id`
- Or message bot first, then visit: `https://api.telegram.org/bot<TOKEN>/getUpdates`
  Look for `"chat":{"id":123456789}`

## 3. Configure Hermes Gateway
Edit profile config: `/home/raj/.hermes/profiles/<profile>/config.yaml`

```yaml
platforms:
  telegram:
    enabled: true
    token: "${TELEGRAM_BOT_TOKEN}"
    allowed_chats: [123456789]       # your chat_id only
```

**Token in `.env` (not config.yaml):**
```bash
# /home/raj/.hermes/.env
TELEGRAM_BOT_TOKEN=123456...wxyZ
```

## 4. Webhook vs Polling

### Webhook (requires public HTTPS)
```bash
curl -X POST "https://api.telegram.org/bot<TOKEN>/setWebhook" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://hermes.yourdomain.com/webhooks/telegram"}'
```

```yaml
platforms:
  telegram:
    enabled: true
    token: "${TELEGRAM_BOT_TOKEN}"
    allowed_chats: [123456789]
```

### Polling (works behind NAT, no public IP)
```yaml
platforms:
  telegram:
    enabled: true
    token: "${TELEGRAM_BOT_TOKEN}"
    allowed_chats: [123456789]
    polling: true
```

## 5. Restart Gateway
```bash
hermes restart  # or systemctl restart hermes-gateway
```

## 6. Test
Message bot on Telegram:
- `/start` → should reply
- `Why taking time?` → status ping (VERDICT / LIVE PROOF / ETA / YOU CAN NOW)

## Toolset Available on Telegram
`terminal`, `file`, `web`, `vision`, `browser`, `skills`, `todo`, `cronjob`, `delegation`, `memory`, `session_search`

## Pitfalls
- **Token in config.yaml = exposed in git/logs** → Always use `${TELEGRAM_BOT_TOKEN}` referencing `.env`
- **allowed_chats missing = anyone can message bot** → Restrict to your chat_id only
- **Webhook URL must be public HTTPS** → Telegram rejects HTTP, localhost, self-signed certs
- **Polling mode simpler for lab VMs** → No domain/cert needed, works behind NAT
- **Command menu limited to 60** → Hermes defaults to 60; prioritize with `priority_mode: prepend`