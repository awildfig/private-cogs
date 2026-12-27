# Soccer for Red Discord Bot

The Soccer cog brings football standings and live match commentary into Discord. It retrieves football data from external services and can render tables as PNG images.

## Where to start

- [Cog loader](Soccer/__init__.py) registers the Soccer class with Red.
- [Manifest](Soccer/info.json) credits benno1237 and lists dependencies and the user data statement.
- [Implementation](Soccer/soccer.py) handles API calls, time conversion, standings, commentary and live channel maintenance.

## Before enabling live updates

Use a dedicated channel. The clean-up routine can purge up to 100 messages at a time, so a general chat channel is unsuitable. Review the configured data providers and access requirements before starting updates. Keep provider credentials out of this public repository.
