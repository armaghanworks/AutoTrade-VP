# AutoTrade – Driven Vehicle Marketplace

A web-based marketplace to buy, sell and rent cars and bikes through a simple visual interface.
Visual Programming (VP) Lab Project, Department of Software Engineering, Bahria University Islamabad, Fall 2026.

| Name | Enrollment |
|---|---|
| Muhammad Roman | 09-131242-046 |
| Muhammad Armaghan Khan | 09-131242-052 |

Teacher: Ms Raheela Ambrin

## Features

- Buy and rent listings shown as visual cards, with a Car/Bike toggle
- Keyword search with suggestions, price slider and presets, brand and year filters, and sorting
- Compare two vehicles side by side, full-screen photo view, and Load more
- Location search with place suggestions, "Use my location" and distance filter
- Sell form with drag-and-drop photo upload and live preview card
- My ads page with status tabs, edit, delete, deactivate and Mark as sold
- Saved vehicles (wishlist)
- Offers, counter offers and chat between buyer and seller
- Rental bookings with calendar dates
- AI-assisted recommendations (Google Gemini, with rule-based fallback)
- CNIC verification and admin approval of ads
- Dark mode, instalment (EMI) calculator and password strength meter
- Contact button, share link, recently viewed vehicles and back-to-top button
- Notifications, toast messages, loading placeholders and responsive layout

## Visual Programming concepts used

| Concept | In AutoTrade |
|---|---|
| Visual components | Cards, buttons, badges, tabs, chips and toggles |
| Direct manipulation | Clicking filters and dragging sliders and photos |
| Event-driven programming | Click, input, change and drag-and-drop events update the screen |
| Instant feedback | Live preview, toasts, loading placeholders and status badges |
| Guided input | Icons, labels, hints and place suggestions |

## Technology

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript modules (no framework), Google Fonts |
| Backend | Node.js, Express |
| Database | Oracle (node-oracledb, Thin mode) |
| Security | bcrypt, JSON Web Tokens, HMAC for CNIC numbers |
| AI | Google Gemini API (optional) |
| Tests | Jest and Supertest (187 tests) |

## Project structure

```
frontend/   index.html, css/, js/
backend/    src/ (server code), tests/
database/   SQL scripts
```

## How to run

You need Node.js 18 or newer, Oracle Database (XE is fine) and SQL Developer.

### 1. Create the database user

In SQL Developer, connect as SYSTEM (service `XEPDB1` on XE 21c, `XE` on XE 11g) and run this with your own password:

```sql
CREATE USER autotrade IDENTIFIED BY "your_password"
  DEFAULT TABLESPACE users
  QUOTA UNLIMITED ON users;

GRANT CREATE SESSION, CREATE TABLE, CREATE SEQUENCE, CREATE VIEW TO autotrade;
```

### 2. Create the tables

Connect as `autotrade`, then run these with F5:

1. `database/01_create_tables.sql` (drops old tables first)
2. `database/02_insert_data.sql` (demo data)

`database/03_queries.sql` has queries for checking the data.

### 3. Configure and start

1. Copy `.env.example` to `.env` in the project root.
2. Fill in `DB_USER=autotrade`, `DB_PASSWORD`, `DB_CONNECT_STRING`, `JWT_SECRET`, `CNIC_HASH_SECRET`, `ADMIN_EMAIL` and `ADMIN_PASSWORD`. To make a random secret:
   ```
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   ```
3. Run:
   ```
   cd backend
   npm install
   npm start
   ```
4. Open http://localhost:3000.

Demo logins (password `Demo1234`): `armaghan@autotrade.pk`, `roman@autotrade.pk` and `newuser@autotrade.pk` (not verified). The admin login is the one set in `.env`.

`GEMINI_API_KEY` is optional. Place search needs an internet connection.

### Run the tests

```
cd backend
npm test
```

The tests use an in-memory SQLite database, so Oracle is not needed.