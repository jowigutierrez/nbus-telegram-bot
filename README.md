**English** · [Español](README.es.md)

# NBUS Telegram Bot: automating recurring bus bookings

A personal Python project that lets me book my regular bus route from Telegram instead of repeating the same steps on the transport operator's website.

## The problem

Booking the same trip meant opening the website, choosing a date and departure, and going through checkout each time. The bot moves those choices into a Telegram menu.

## How it works

- Choose a date and whether you need an outbound trip, an inbound trip or a return from the Telegram menu.
- For same-day trips, the departure menu filters out buses leaving within the next 20 minutes.
- An asynchronous Playwright session automates the booking on the operator's site. If the flow fails, the bot can send a screenshot to Telegram to help diagnose what changed.

## Stack

Python · Playwright (Chromium) · `python-telegram-bot`

## Local setup

```bash
pip install -r requirements.txt
playwright install chromium
python bot.py
```

Before starting the bot, create a local `.env` with the Telegram bot token, your Telegram user ID, your bus pass details, and the email address and postal code used at checkout. The variable names are listed in `bot.py`. Keep `.env` out of version control and use the bot only with your own account. The booking flow can make a real purchase; running it is not a dry run.
