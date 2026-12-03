# Scopus Scraper and Telegram Bot Integration

A Python Telegram bot that queries Elsevier's Scopus APIs and sends author, publication, and metric information in a chat. Users can search by author name, Scopus author ID, or document ID.

The main script is `proje16.py`. A PDF report describing the project is also included.

## Capabilities

- Search Scopus authors by first and last name.
- Search for an author by Scopus ID.
- List matching authors and let the user choose a result.
- Retrieve author affiliation and subject-area details.
- Retrieve an author's documents and metrics, including h-index and citation count when returned by the API.
- Search for a Scopus document and show title, authors, date, source title, and abstract.
- Interact through Telegram commands and reply keyboards.

API responses depend on the Scopus API, API-key access, rate limits, and the fields available for the requested record.

## Requirements

- Python 3
- A Telegram bot token from BotFather
- An Elsevier/Scopus API key with appropriate API access
- Network access to Telegram and Elsevier APIs
- Python packages compatible with the code's older `python-telegram-bot` API (`Updater`, `Filters`, and `use_context=True`) and `requests`

The repository does not currently include a `requirements.txt`. The bot uses the legacy `python-telegram-bot` interface; choose and pin a compatible version rather than installing the newest major release blindly.

## Configure credentials

The source currently has placeholder credential strings for both services. Replace those placeholders locally before running. Do not commit real API keys or bot tokens.

For a safer setup, modify the script to read credentials from environment variables, for example:

```bash
export SCOPUS_API_KEY="your-elsevier-api-key"
export TELEGRAM_BOT_TOKEN="your-telegram-bot-token"
```

Then update `proje16.py` to read them with `os.environ` or a local `.env` file that is excluded from Git.

## Run locally

```bash
git clone https://github.com/mujibrabin123/integration-scarper-with-telegram.git
cd integration-scarper-with-telegram
python -m venv .venv
```

Activate the environment:

```bash
# macOS/Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install `requests` and a compatible `python-telegram-bot` release, configure both credentials, and start the bot:

```bash
python proje16.py
```

In Telegram, open the bot and send `/start`. Choose a search type and follow the prompts.

## Project files

```text
integration-scarper-with-telegram/
├── proje16.py                                      # Telegram bot and Scopus API calls
└── integration between the scraper and a Telegram bot.pdf  # Project report
```

## Notes and limitations

- The bot expects a two-part author name in its name-search flow.
- Scopus API fields may be absent; handle missing affiliation, ORCID, and metrics defensively when extending the code.
- Add request timeouts and robust error handling before relying on the bot in production.
- Follow Elsevier API terms, rate limits, and applicable privacy rules.

## License

No repository license is currently declared. Add one before redistribution.