# 📊 INSIDER WATCH

A real-time dashboard for tracking public stock trade disclosures by members of Congress, political insiders, and notable market figures.

![INSIDER WATCH Screenshot](preview.png)

## Features

- 🏛️ **Congress Watchlist** — Track STOCK Act filings from House & Senate members
- 🇺🇸 **Trump Circle** — Monitor public trades by political insiders
- 📺 **News Traders** — Watch notable media figures' disclosed positions
- ➕ **Custom Watchlist** — Add any trader you want to follow
- 🔔 **Browser Notifications** — Real-time alerts on new trades
- 🔍 **Filters** — Filter by trade type (buy/sell), amount ($100K+, $1M+), and time period
- 📈 **3 Views** — Trade feed, by-ticker frequency chart, and trader activity cards
- 🔄 **Auto-refresh** — Polls for new disclosures every 60 seconds

## Live Data Sources

To replace demo data with real disclosures, connect to these APIs:

| Source | URL | Coverage |
|--------|-----|----------|
| House Disclosures | https://disclosures.house.gov | House members (45-day window) |
| Senate eFiling | https://efts.sec.gov | Senate members |
| SEC EDGAR Form 4 | https://www.sec.gov/cgi-bin/browse-edgar | Corporate insiders & execs |
| Capitol Trades | https://www.capitoltrades.com | Aggregated Congress data |
| Quiver Quantitative | https://www.quiverquant.com | Cleaned API for Congress trades |

## Quick Start

```bash
# Clone the repo
git clone https://github.com/tobystic/insider-watch.git
cd insider-watch

# Open directly in browser — no build step required
open index.html
```

Or deploy instantly to GitHub Pages:

1. Go to your repo **Settings → Pages**
2. Set source to **main branch / root**
3. Your app will be live at `https://tobystic.github.io/insider-watch`

## Connecting Real Data (Example)

```javascript
// Replace the static `trades` array with a live API call
async function fetchTrades() {
  // Quiver Quantitative Congress trading API
  const res = await fetch('https://api.quiverquant.com/beta/live/congresstrading', {
    headers: { 'Authorization': 'Token YOUR_API_KEY' }
  });
  const data = await res.json();
  trades = data.map(t => ({
    id:     t.id,
    trader: t.Representative,
    group:  'congress',
    ticker: t.Ticker,
    type:   t.Transaction.toLowerCase().includes('purchase') ? 'buy' : 'sell',
    amount: t.Range,
    date:   t.TransactionDate,
    filed:  t.DisclosureDate,
    delay:  `${t.Delay}d delay`,
    source: 'house.gov',
    new:    false
  }));
  renderFeed();
}
```

## Roadmap

- [ ] Connect Quiver Quantitative API for live Congress data
- [ ] Email / SMS notifications via Twilio or SendGrid
- [ ] Webhook support for Discord / Slack alerts
- [ ] Historical performance tracking per trader
- [ ] Export to CSV / JSON
- [ ] Mobile-responsive layout

## Legal Note

All trade data is sourced from **public disclosures** required by law (STOCK Act, SEC Form 4). This tool is for informational purposes only and does not constitute financial advice.

## Built With

- Vanilla HTML / CSS / JavaScript — zero dependencies, no build step
- [Space Mono](https://fonts.google.com/specimen/Space+Mono) + [Syne](https://fonts.google.com/specimen/Syne) fonts
- Web Notifications API for browser alerts

---

Built with ❤️ using [Claude](https://claude.ai)
