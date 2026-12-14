# Taiwan Nursing Credit Tracker

A free, privacy-first, offline-first tool for nurses in Taiwan to track continuing-education credits before they appear in official systems.

> Status: early public release candidate. This is a personal tracking aid, not an official government system. Always verify credits in the official registry.

![Preview with fictional sample data](docs/screenshot.png)

## Why this exists

Nursing continuing-education credits in Taiwan are often posted weeks or months after a course ends. Nurses may finish courses, pass tests, and still be unsure whether credits were uploaded, which category they belong to, or how far they are from the 120-credit renewal target.

This project helps nurses:

- Record completed courses immediately
- Separate estimated credits from officially recognised credits
- Track professional, quality, ethics, and regulations categories
- Flag infection-control and gender-topic requirements
- See pending uploads and expected posting dates
- Export records as JSON or CSV for backup and review
- Keep personal data on their own device by default

## Features

- Single-file HTML app, no build step
- Works offline in a modern browser
- Local storage only; no account, no server, no analytics
- Sample data included for evaluation
- Credit summary against a 120-credit target
- Category totals and pending-credit list
- JSON / CSV export
- Accessible, mobile-friendly layout

## Quick start

Open `index.html` in a browser. Use **Load sample data** to explore, or add your own course records.

No installation, account, or internet connection is required after downloading the file.

## Privacy

- Do not enter national ID numbers, passwords, or patient information.
- Records stay in your browser's local storage unless you export them.
- Exported files may contain personal education history; store them privately.
- The sample data in this repository is fictional.

## Roadmap

- Import from CSV
- Category-cap warnings with configurable rules
- Expected-upload reminders
- Traditional Chinese / English interface toggle
- Optional self-hosted sync guide
- Automated tests for credit calculations

## Contributing

Issues and pull requests are welcome, especially from nurses, nursing educators, and healthcare informatics contributors. Please do not include real personal data in issues, screenshots, or test fixtures.

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).

## Disclaimer

Credit rules, category caps, and posting schedules can change. This tool provides estimates for personal planning only and does not replace official records or professional advice.
