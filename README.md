# OpenClaw + Telegram Setup

## 1. Install

```bash
# OpenClaw
curl -fsSL https://openclaw.ai/install.sh | bash

# Claude CLI
curl -fsSL https://claude.ai/install.sh | bash

# Add to PATH
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc

# Authenticate Claude
claude setup-token

# Docker (for sandboxing)
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
# Logout/login after this
```

## 2. Initialize

```bash
openclaw setup
```

## 3. Create Telegram Bot

1. Message [@BotFather](https://t.me/BotFather) → `/newbot`
2. Copy the token
3. Send `/setprivacy` → Select bot → `Disable` (so it can read group messages)

## 4. Configure

```bash
# Generate gateway token
openssl rand -hex 32

# Edit config
nano ~/.openclaw/openclaw.json
```

Paste this:

```json
{
  "gateway": {
    "bind": "localhost",
    "auth": {
      "mode": "token",
      "token": "PASTE_GENERATED_TOKEN"
    }
  },
  "channels": {
    "telegram": {
      "token": "PASTE_BOTFATHER_TOKEN",
      "allowFrom": ["your_telegram_username"]
    }
  },
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "non-main"
      }
    }
  },
  "tools": {
    "denylist": ["gateway"]
  }
}
```

**Sandbox modes:**
- `"always"` - everything runs in Docker (secure, but no LAN access)
- `"non-main"` - DMs run on host, groups sandboxed (good balance)

## 5. Security Check

```bash
openclaw security audit --deep
openclaw security audit --fix
```

## 6. Start

```bash
openclaw gateway start
```

Check status:
```bash
openclaw status
openclaw logs --follow
```

## 7. Test

Message your bot on Telegram:
```
Hello
```

In groups, @mention it:
```
@YourBot scan my network
```
