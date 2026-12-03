# Money and Loans

A calm, mobile-first tracker for your loans, EMIs and money you are owed. Add each loan once, tick off EMIs every month, and always know what is left to pay and what you can safely take on.

> **Live demo:** `https://YOUR-USERNAME.github.io/money-and-loans-tracker/` (replace after enabling GitHub Pages, see [Deploy](#deploy-with-github-pages))

<p align="center">
  <img src="docs/screenshots/home.png" width="230" alt="Home tab with total left to pay and money summary">
  <img src="docs/screenshots/loans.png" width="230" alt="Loans tab sorted by due date">
  <img src="docs/screenshots/home-dark.png" width="230" alt="Home tab in dark mode">
</p>

## Why this exists

Loans are spread across several apps, and it is easy to lose track of what is left and what is due. This app puts everything in one place, in plain language, with no sign-up.

## Features

- **Dashboard.** Total left to pay, EMIs due this month, the next EMI, and a four-number money strip: money you have, money you will get, total, and what is left after this month's EMIs.
- **Loans.** Sorted by due date. Mark an EMI paid (interest-aware if you enter a rate), mark a loan cleared, or change the EMI and amount left when your lender revises them.
- **Money.** Track cash and bank balance, and people who owe you. Mark money received (it is added to your balance) or change the amount.
- **Add and subtract.** Quick `+ Add` and `− Subtract` buttons on balances, amounts owed and amounts left, so part payments take one tap.
- **Affordability check.** Enter income and expenses to see what share of income goes to EMIs and how much new EMI is safe (about 40% of income as a rule of thumb).
- **Cleared loans.** Finished loans move to their own tab so the list stays short.
- **Change log.** Every change is recorded with date and time, newest first.
- **Light and dark mode**, follows your device setting.

<p align="center">
  <img src="docs/screenshots/money.png" width="230" alt="Money tab with add and subtract controls">
  <img src="docs/screenshots/cleared.png" width="230" alt="Cleared loans tab">
  <img src="docs/screenshots/log.png" width="230" alt="Change log tab">
</p>

## Data and privacy

- The app is a single static file. There is no server and no account.
- Your numbers are stored **in your own browser** (`localStorage`) and never sent anywhere.
- Because storage is per browser, data does not sync between devices, and clearing site data erases it. Use the same browser each time.
- The code contains an optional hook for cloud saving that only activates inside Claude artifacts. On GitHub Pages it is inactive and the app falls back to local storage.

This app does **not** connect to banks or loan apps. You enter the numbers yourself from your loan app or SMS.

## Run locally

No build step or dependencies.

```bash
git clone https://github.com/YOUR-USERNAME/money-and-loans-tracker.git
cd money-and-loans-tracker
# open index.html in a browser, or serve it:
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/money-and-loans-tracker/`.

## Project structure

```
.
├── index.html          # The whole app: markup, styles and JavaScript
├── docs/
│   ├── screenshots/    # Images used in this README
│   └── social-preview.png   # Upload in Settings → Social preview
├── CHANGELOG.md
├── LICENSE
└── README.md
```

## Built with

Plain HTML, CSS and JavaScript (no framework), the [Mulish](https://fonts.google.com/specimen/Mulish) web font from Google Fonts, and inline SVG icons.

This project was built with AI assistance (Claude by Anthropic). I designed the features, tested the app and iterated on it through many rounds of feedback.

## Roadmap

- Export and import your data as a file
- Hindi and other languages
- Installable app (PWA) with offline support
- Charts for repayment progress

## Disclaimer

This is a personal tracking tool, not financial advice. Check amounts and dates against your lender's records. It is an independent project and is not affiliated with any bank, lender or payment company.

## License

Released under the [MIT License](LICENSE).
