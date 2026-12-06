# NEUPay UI (frontend only, no database yet)
Four separate pages that share one stylesheet and one temporary data layer.
Open `index.html` (or `login.html`) in a browser. Data is demo data kept in your browser.

| Page            | Who         | Script            |
|-----------------|-------------|-------------------|
| login.html      | everyone    | js/login.js       |
| student.html    | students    | js/student.js     |
| cashier.html    | cashier / admin | js/cashier.js |
| canteen.html    | canteen POS | js/canteen.js     |

Each page checks the signed-in role and sends you back to sign-in (or to your own page) if it does not match.
Sign-in sends every account to its own page. Open each role in its own browser tab to watch balances sync.

Demo accounts (username / password)
- Cashier / Admin: cashier or admin / cashier123
- Canteen POS:     canteen / canteen123
- Student:         2026-00125 / student123  (also 2026-00126 to 2026-00128)
Demo card UIDs: 04A1B2C310 to 04A1B2C313

Shared files
- css/style.css     styling, light and dark theme
- js/common.js      helpers, session guard, theme toggle, school banner, page shell
- js/mock-api.js    temporary in-browser data. The only file to swap when the database is added.
