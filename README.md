# KISLORODOW BUSINESS

Telegram business simulator: Telegram bot, Mini App, Node.js HTTP API and SQLite.

## Implemented
- Telegram bot commands: /start, /app, /balance.
- Telegram Web App initData HMAC validation.
- Player profiles and starting capital of 50,000 rubles.
- Business catalog, purchase, hourly income collection and upgrades.
- Bank deposits and withdrawals.
- Production orders, warehouse, transaction history and player ranking.
- Mobile Mini App with navigation buttons.

## Deploy
Requires Node.js 22.5+ (built-in node:sqlite), BOT_TOKEN and persistent disk storage.
Set environment variables:
- BOT_TOKEN: token from BotFather.
- WEBAPP_URL: public HTTPS address of this app.
- DATA_DIR: persistent volume path (use /data).
- PORT: hosting platform port.

Mount a persistent volume at /data, set DATA_DIR=/data, deploy, set WEBAPP_URL to the deployed HTTPS domain and redeploy. Run only one replica because the bot uses long polling. Open the Mini App through the bot button.

## Local
npm install
BOT_TOKEN=your_token WEBAPP_URL=https://your-domain.example npm start

The database is stored at DATA_DIR/business.sqlite. The hosted database is separate from the SQLite database on your phone; migrate local data deliberately if you need to preserve it.
