# Discord Voice Attendance Bot

A Discord bot that records voice-channel join, leave, and channel-switch events and exposes attendance summaries through text commands.

> **Maturity: functional prototype.** Attendance is stored in a local JSON file. This is suitable for a small single-process deployment, not a multi-instance or compliance-sensitive production service.

## Features

- Voice-channel session tracking
- Per-user and server attendance summaries
- JSON persistence
- Structured logging for hosted deployments
- Cloud-oriented `Procfile` and Python runtime configuration

## Setup

```bash
git clone https://github.com/Adham5172001/discord-attendance-bot.git
cd discord-attendance-bot
pip install -r requirements.txt
```

Create a `.env` file containing your bot token:

```text
DISCORD_TOKEN=replace-with-your-token
```

Enable the Message Content and Voice State intents for the bot in GitHub's Discord Developer Portal, then run:

```bash
python bot.py
```

## Operational limitations

- JSON writes are not transactional and can be corrupted by concurrent processes.
- Ephemeral hosting can delete the attendance file during restart or redeployment.
- Server administrators should document consent, retention, export, and deletion policies before collecting attendance data.
- Music commands currently report hosting limitations; audio playback is not an active feature.

For durable deployment, replace JSON persistence with SQLite or PostgreSQL and add automated tests around session lifecycle handling.

