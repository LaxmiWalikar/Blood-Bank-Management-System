# BloodLink — Frontend Only

This ZIP contains **only the frontend** for the Blood Bank Management & Analytics System. It does not contain Flask backend code, SQL schema, sample data, or database configuration.

## Contents
- `index.html` — dashboard and all frontend pages
- `css/style.css` — responsive layout and styling
- `js/config.js` — backend base URL and API endpoint configuration
- `js/app.js` — navigation, forms, API requests, tables, alerts and charts

## Run the frontend
1. Extract the ZIP.
2. Open `js/config.js`.
3. Set `API_BASE_URL` to the URL where your teammate runs Flask. Default: `http://127.0.0.1:5000`.
4. Start your teammate's backend.
5. Open `index.html` using VS Code Live Server (recommended), or serve this folder with any static web server.

## Backend integration notes
The frontend expects these routes by default:
- `GET /api/donors`, `POST /api/donors`
- `GET /api/donations`, `POST /api/donations`
- `GET /api/requests`, `POST /api/requests`
- `POST /api/issue`
- `GET /api/stock`
- `GET /api/available-units`
- `GET /api/analytics`
- `GET /api/hospitals`, `POST /api/hospitals`

The hospitals endpoints are included as a frontend integration placeholder. If your backend uses different routes, change `API_ENDPOINTS` in `js/config.js`.

The frontend accepts either a JSON array or a JSON object containing a common list key (`data`, `results`, `items`, etc.). If your teammate uses different field names or response formats, adjust the mapping in `js/app.js`.

## Important
- The browser must be allowed to call the Flask API. If the frontend is served from a different origin/port, the backend may need CORS enabled.
- This is a frontend-only deliverable. Your teammate remains responsible for Flask routes, MySQL tables, SQL queries, validation and business rules.
- Blood compatibility, expiry checks and issuing rules must be validated by the backend, not trusted to the browser.
- Chart.js and Google Fonts are loaded from CDNs and require an internet connection.
