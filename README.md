# Discord Voice Attendance Bot

A functional Discord bot prototype that records voice-channel join, leave, and channel-switch events.

## Features

- Voice session tracking
- Per-user and server summaries
- JSON persistence
- Structured logging
- Hosted-process configuration

## Setup

```bash
pip install -r requirements.txt
```

Create a `.env` file:

```text
DISCORD_TOKEN=replace-with-your-token
```

Enable Message Content and Voice State intents in the Discord Developer Portal, then run `python bot.py`.

## Limitations

JSON storage is not transactional or suitable for multiple bot instances. Ephemeral hosting may delete data. Administrators should establish consent, retention, export, and deletion policies before collecting attendance.

## License

[MIT](LICENSE)
