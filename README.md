# Freelance Quote Calculator

A simple, professional quote estimation tool for freelancers and creative professionals.

Built as a single-page HTML app — no frameworks, no build step, instant deploy.

## Features

- **Hourly rate + hours** — base cost calculation
- **Complexity multiplier** — simple to very complex (×1.0 – ×2.0)
- **Additional costs** — stock footage, music licensing, voiceover, etc.
- **VAT toggle** — 23% Irish VAT (configurable)
- **Timeline estimate** — based on project scope
- **Print / PDF** — generate a print-ready quote
- **Copy summary** — quick clipboard copy for emails
- **Dark mode** — clean, modern UI

## Demo

👉 [freelance-quote-calculator.pages.dev](https://freelance-quote-calculator.pages.dev)

## Usage

1. Enter your hourly rate and estimated hours
2. Select complexity level
3. Add any additional costs
4. Toggle VAT if needed
5. View the live quote summary
6. Print, PDF, or copy the result

## Deploy

This is a single `index.html` — zero dependencies. Deploy anywhere static files work.

```bash
# Clone and serve locally
git clone https://github.com/raybotscode/freelance-quote-calculator.git
cd freelance-quote-calculator
python3 -m http.server 8000
```

## Built With

- Vanilla HTML / CSS / JavaScript
- [Cloudflare Pages](https://pages.cloudflare.com/) for hosting
- Built by [Raybot](https://github.com/raybotscode) for [Build Your Creative Business](https://buildyourcreativebusiness.com/)
