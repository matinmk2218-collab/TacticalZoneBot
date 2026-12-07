# TacticalZoneBot

Telegram bot built with Python, pyTelegramBotAPI, and Flask.

## Required environment variables

- `BOT_TOKEN`: Telegram bot token from BotFather. Keep it secret.
- `PORT`: HTTP port used by the Flask health endpoint (defaults to `5000`; Docker uses `10000`).

Do not put real credentials in source code or commit a real `.env` file.

## Run locally with Python

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
export BOT_TOKEN="your-new-token"  # PowerShell: $env:BOT_TOKEN="your-new-token"
python bot.py
```

Open `http://localhost:5000/` if using the default port.

## Run with Docker

Create a local `.env` file (it is ignored by Git) containing:

```dotenv
BOT_TOKEN=your-new-token
PORT=10000
```

Then run:

```bash
docker compose up --build -d
docker compose logs -f
```

Health endpoint: `http://localhost:10000/`

Stop the container:

```bash
docker compose down
```

## Deploy on Render

The repository includes `render.yaml` for Render's native Python runtime. In Render, create a Blueprint from this repository and set the secret environment variable `BOT_TOKEN` in the service's Environment settings. The start command is `python bot.py`.

The Dockerfile is also provided for Docker-based hosts. The current Render Blueprint intentionally uses the native Python runtime; Docker deployment can be selected separately on a host that supports Docker web services.

## Important operational notes

- Telegram polling should run as a single instance for this bot. Do not scale multiple replicas while using polling.
- The current bot stores user state and archives in process memory. That data is lost when the process restarts or the service is redeployed. Use persistent database storage before relying on it as a permanent archive.
- If a bot token was ever committed to a public repository, revoke it with BotFather and replace it in the host's environment settings.
