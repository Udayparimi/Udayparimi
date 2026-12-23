<a href="#selected-work" title="Browse selected work"><picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="docs/flipdot/display-mobile-still.svg"><source media="(prefers-reduced-motion: reduce)" srcset="docs/flipdot/display-still.svg"><source media="(max-width: 600px)" srcset="docs/flipdot/display-mobile.svg"><img width="100%" src="docs/flipdot/display.svg" alt="Udaya Raghavendra, data analytics and full-stack development. A 19-by-7 flip-dot display turns from JSX to Python to SQL."></picture></a>

## Hi, I’m Uday

I’m an MCA student at CHRIST in Bengaluru, pursuing data analyst roles. I work with Python, SQL and statistics to compare forecasts, rank customer risk and explain what drives a result. I also build web applications for students and campus organizers.

[LinkedIn](https://www.linkedin.com/in/udaya-raghavendra-9a846137b/) · [Portfolio source](docs/index.html) · [Interactive explorer source](docs/project-explorer.html)

## Selected work

Each project links to its review branch with examples, verification steps and limitations.

| Project | Question and result |
| --- | --- |
| **[Grocery demand](https://github.com/Udayparimi/sales-forecasting-arima-prophet-lstm/tree/codex/analytics-evaluation)** | SARIMAX reduced mean absolute error by 55.76% against a weekday baseline on a 90-day holdout. |
| **[Telecom churn](https://github.com/Udayparimi/customer-churn-prediction/tree/codex/analytics-evaluation)** | A logistic model ranked 102 of 374 holdout churners within a 141-contact budget. |
| **[Exam performance](https://github.com/Udayparimi/student-performance-system/tree/codex/private-session-analytics)** | Compare a filtered group with 6,607 sample students and check the counts behind the distributions. |
| **[CampusWalk](https://github.com/Udayparimi/CampusWalk/tree/codex/private-session-analytics)** | Plan when to leave for class using 54 directional estimates and the median of recorded walks. |
| **[Campus Events](https://github.com/Udayparimi/Campus-event-management/tree/codex/event-calendar)** | Browse workshops, reserve a seat and verify attendance with role-based access. |
| **[Hotel payments](https://github.com/Udayparimi/FSD-Lab9-10/tree/codex/local-hotel-demo)** | Search a server-rendered ledger and separate outstanding bills from collected revenue. |

<details>
<summary>Coursework and earlier implementations</summary>

- **Browser ledgers** · [Booking payments](https://github.com/Udayparimi/Payment-Tracking-dashboard/tree/codex/payment-ledger) · [Read-only statement](https://github.com/Udayparimi/hotel-payment-tracking-system/tree/codex/payment-summary) · [Entry](https://github.com/Udayparimi/Hotel-Payment-Tracker-Lab2/tree/codex/payment-summary) · [Registration](https://github.com/Udayparimi/Hotel-Payment-Tracker-Lab3/tree/codex/private-guest-demo) · [Corrections](https://github.com/Udayparimi/Hotel-Payment-Tracker-Lab4/tree/codex/private-guest-demo)
- **Storage and APIs** · [File storage](https://github.com/Udayparimi/hotel-payment-tracker-Lab7/tree/codex/local-hotel-demo) · [MongoDB](https://github.com/Udayparimi/FSD-Lab4/tree/codex/local-hotel-demo) · [Guest records](https://github.com/Udayparimi/FSD-Lab5-and-6/tree/codex/local-hotel-demo) · [Test email](https://github.com/Udayparimi/FSD-Lab8/tree/codex/local-hotel-demo) · [React payments](https://github.com/Udayparimi/FSD-Lab08/tree/codex/local-hotel-demo)
- **Campus systems** · [Project tracker](https://github.com/Udayparimi/FSD-CIA-3/tree/codex/project-tracker) · [Event operations](https://github.com/Udayparimi/FSD-ETE/tree/codex/event-calendar)

</details>

## Inside this portfolio

<a href="docs/review/desktop.webp"><img width="75%" src="docs/review/desktop.webp" alt="Forecasting project open in the interactive explorer"></a> <a href="docs/review/mobile.webp"><img width="22%" src="docs/review/mobile.webp" alt="Forecasting project open in the interactive explorer on a phone"></a>

*Local project explorer showing the public forecasting results · [Desktop](docs/review/desktop.webp) · [Mobile](docs/review/mobile.webp)*

The static landing page and explorer are written in HTML, CSS and JavaScript. The landing scene uses local Three.js modules. The explorer pairs project summaries with SVG illustrations and optional 3D interaction. The review branch may differ from the published website.

<details>
<summary>Run the portfolio and check accessibility</summary>

With Python 3 installed, run this from the repository root.

```sh
python -m http.server 8000 --bind 127.0.0.1 --directory docs
```

Open `http://127.0.0.1:8000/`. Follow Interactive explorer, open the sales project and compare the rounded 41K display with the full SARIMAX MAE of 41,354. Try keyboard navigation and reduced motion. Check the static illustration with WebGL unavailable. Check the project links at phone, tablet and desktop widths.

No account or private database is required. The optional activity section requests public statistics from third-party services only when expanded. Keep credentials and personal datasets out of the Pages directory. Git tracks the source and local artwork. After release, update these links to the approved versions.

### Media and license

The screenshots show this project running locally. The illustrations and interactive scenes are bundled under `docs/`. The local Three.js bundle retains its MIT notice in `geometry.module.js`. Public profile facts come from this account. Dependencies retain their own licenses. No standalone project license is included. Ask the author before redistribution.

</details>
