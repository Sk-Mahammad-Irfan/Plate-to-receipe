# plate-to-recipe 🍽️

A Telegram bot built with [n8n](https://n8n.io) and Google Gemini that turns a food photo into a dish name, a calorie estimate and a simple home recipe.

Send a photo of a dish to the bot and get a reply like:

- The name of the dish (and its cuisine, if it can tell)
- An estimated calorie range with rough protein, carbs and fat
- A short ingredients list and numbered cooking steps

> **Screenshot:**
>
> <img width="441" height="1280" alt="image" src="https://github.com/user-attachments/assets/db00ae5a-0841-4820-98e2-6487d861e6c5" />

## How it works

```
Telegram Trigger → If (is it a photo?)
                      ├─ yes → Acknowledge → Get Photo → Gemini (image analysis) → Send Reply
                      └─ no  → "Send me a photo of a food dish..."
```

1. You send a photo to the bot on Telegram.
2. The bot replies right away that the image was received.
3. n8n downloads the largest version of the photo.
4. Gemini looks at the image and writes the dish name, calorie estimate and recipe. Any text the user sends with the photo is ignored.
5. n8n cleans the text and sends it back to you.

## Requirements

- Docker Desktop (with Docker Compose)
- A Telegram bot token from [@BotFather](https://t.me/BotFather)
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com)
- A free HTTPS tunnel (Cloudflare Tunnel), because Telegram only sends webhooks to HTTPS URLs. The setup below uses the free quick tunnel through Docker, so you don't need an account.

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/<your-username>/plate-to-recipe.git
cd plate-to-recipe
```

### 2. Create your `.env` file

```bash
cp .env.example .env
```

You will fill in two values: `N8N_ENCRYPTION_KEY` and `WEBHOOK_URL`.

### 3. Generate `N8N_ENCRYPTION_KEY`

This key encrypts the credentials saved inside n8n. Generate a random 64-character key.

**Windows (PowerShell):**

```powershell
$bytes = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$key = -join ($bytes | ForEach-Object { '{0:x2}' -f $_ })
$key
```

**macOS / Linux:**

```bash
openssl rand -hex 32
```

Copy the output into `.env`:

```
N8N_ENCRYPTION_KEY=paste-your-generated-key-here
```

> **Important:** Save this key somewhere safe and never change it later. If it changes, n8n can no longer decrypt your saved credentials. Never commit your real `.env` to GitHub.

### 4. Generate `WEBHOOK_URL` (start the Cloudflare tunnel)

Telegram needs a public HTTPS address to reach your n8n. Open a terminal and run:

```bash
docker run --rm cloudflare/cloudflared:latest tunnel --no-autoupdate --url http://host.docker.internal:5678
```

After a few seconds the output shows a URL like `https://random-words.trycloudflare.com`. Copy it into `.env` and **keep the trailing `/`**:

```
WEBHOOK_URL=https://random-words.trycloudflare.com/
```

> **Keep this terminal open and running.** The tunnel only works while this command is running. If you close it (or press `Ctrl+C`), Telegram can no longer reach your bot.

### 5. Start n8n

Open a **new** terminal in the project folder (leave the tunnel terminal running) and run:

```bash
docker compose up -d
```

Open http://localhost:5678 and create your owner account.

### 6. Import the workflow

In n8n, create a new workflow, then use **⋯ → Import from file** and select `workflow.json`.

### 7. Add credentials

In n8n, add:

- **Telegram**: your bot token from @BotFather
- **Google Gemini (PaLM)**: your API key

Open each Telegram node and the Gemini Chat Model node and select the credential. In the Gemini node, pick a current **Flash** model from the dropdown.

### 8. Activate

Switch the workflow to **Active** (toggle at the top right) and send a food photo to your bot.

## Usage

- Send a **photo** of a dish → you get the dish name, calories and recipe.
- Send **text** → the bot asks you for a photo.
- Text sent with a photo (a caption) is ignored. The bot only returns the food result.
- Photos sent as a *file/document* are not supported; send them as normal photos.

## Project structure

```
.
├── docker-compose.yml   # n8n
├── .env.example         # environment variable template
├── workflow.json        # exported n8n workflow
└── README.md
```

## Limitations

- **Calorie numbers are rough estimates.** Portion size, oil and sugar can't be seen in a photo.
- **The free Cloudflare quick tunnel URL changes every time you restart the tunnel command.** When it changes, update `WEBHOOK_URL` in `.env`, then run `docker compose up -d` again so n8n picks up the new URL. For a permanent URL, use an ngrok static domain or a named Cloudflare tunnel.
- The bot only works while Docker Desktop, the tunnel and your computer are running.
- Free Gemini API tiers have rate limits that can change. Check Google AI Studio for current limits.

## Troubleshooting

- **"An HTTPS URL must be provided for webhook"**: `WEBHOOK_URL` is missing or wrong. Check that it starts with `https://` and ends with `/`, then run `docker compose up -d` again.
- **Bot stops replying after a restart**: the tunnel URL changed. Repeat step 4 and update `.env`.
- **"can't parse entities" error from Telegram**: the reply contained Markdown characters. The included workflow already strips them.

## Security notes

- Never commit your real `.env`, your Telegram bot token or your Gemini API key.
- Credentials are stored encrypted inside n8n's data volume, not in `workflow.json`.
- Before publishing your own fork, search the exported workflow for personal chat IDs or tokens.

## Tech stack

n8n · Telegram Bot API · Google Gemini · Docker Compose · Cloudflare Tunnel

## License

MIT. See [LICENSE](LICENSE).
