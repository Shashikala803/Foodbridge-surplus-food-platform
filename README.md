# FoodBridge: Surplus Food Sharing Platform

FoodBridge connects people who have **extra food** (restaurants, hostels, hotels, caterers and individuals) with **NGOs and people nearby** who can use it. Donors post food with a photo, quantity, location, preparation time and expiry time. Receivers find it on a live map, request it, and collect it before it expires.

**Stack:** React 18 (Vite) · Python FastAPI · PostgreSQL · Leaflet + OpenStreetMap · WebSockets · Docker

![Discover food on a live map](docs/screenshots/02_discover.png)

## Features

| Area | What it does |
|---|---|
| **Accounts & roles** | Register / log in with JWT. Roles: **donor** (restaurant, hostel, hotel, caterer, individual), **receiver** (NGO, individual), **admin**. Each role has its own dashboard. |
| **Post surplus food** | Title, description, veg / non-veg / vegan, category, quantity + unit, storage, **image upload**, **preparation and expiry time**, allergens, pickup instructions, and a map pin for the **exact pickup location**. |
| **Food safety checks** | Live checks while the donor types. Expiry must come after preparation and leave at least 30 minutes for pickup. Each category and storage type has a maximum shelf life (e.g. cooked food at room temperature: 4 h). A hygiene declaration is required. Temperature control, sealed packaging and allergens are scored. Unsafe listings are refused; borderline ones are marked *caution* with a 0–100 safety score. |
| **Location-based discovery** | Map + list of food within a chosen radius (1–50 km). Filter by food type, category and keyword; sort by distance, expiry or newest. Uses the browser's location or the user's saved location. |
| **Real-time availability** | WebSocket push: new, claimed, expired or removed listings update every open map and dashboard instantly. Notifications appear as live toasts. |
| **Request management** | Receivers request a quantity with a pickup time. Donors approve or decline. Quantity is reserved atomically (row lock, so food can't be over-allocated). Phone numbers are shared only after approval. Either side confirms pickup. Cancelling an approved request returns the food. |
| **Notifications** | In-app notifications plus live toasts: new food within 10 km, new request, approved / declined, cancelled, pickup confirmed, expiry warnings, listing removed, account verified. |
| **Expiry alerts** | A background job warns donors and approved receivers **60 min before expiry**. At expiry it hides the listing, expires open requests and tells everyone involved. |
| **Admin panel** | Impact stats, users (verify NGOs, deactivate accounts), all listings (remove), and **safety reports** from users (resolve, dismiss, or remove the listing and alert receivers). |
| **Responsive UI** | Clean, modern design that works on phones, tablets and desktops. |

## Screenshots

| Post food with live safety check | Listing detail | Donor dashboard |
|---|---|---|
| ![](docs/screenshots/06_new_listing_passed.png) | ![](docs/screenshots/07_listing_detail.png) | ![](docs/screenshots/09_donor_approved.png) |

| Receiver dashboard | Admin panel | Mobile |
|---|---|---|
| ![](docs/screenshots/10_receiver_approved.png) | ![](docs/screenshots/12_admin_overview.png) | ![](docs/screenshots/15_mobile_discover.png) |

*(Map tiles are blank in these screenshots because the machine that captured them had no access to the tile server; they load normally in a browser.)*

## Quick start (Docker)

```bash
cp .env.example .env              # then set JWT_SECRET, POSTGRES_PASSWORD, ADMIN_PASSWORD
docker compose up -d --build
docker compose exec backend python -m app.seed   # optional: load the sample dataset
```

- App: http://localhost
- API docs (Swagger): http://localhost:8000/docs

Without Docker, see **[docs/INSTALLATION.md](docs/INSTALLATION.md)**. For production, see **[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)**.

### Sample accounts (after `python -m app.seed`)

| Role | Email | Password |
|---|---|---|
| Admin | admin@example.com | `Admin@123` (or your `ADMIN_PASSWORD`) |
| Donor: restaurant | spiceroute@example.org | `Password@123` |
| Donor: hostel | greenleaf@example.org | `Password@123` |
| Donor: hotel | grandorchid@example.org | `Password@123` |
| Donor: individual | priya@example.org | `Password@123` |
| Receiver: NGO (verified) | hopefoundation@example.org | `Password@123` |
| Receiver: NGO (unverified) | littlestars@example.org | `Password@123` |
| Receiver: individual | ravi@example.org | `Password@123` |

The sample data has 10 users, 16 listings around Bengaluru (with images) and 7 requests in different states. Times are relative to when you seed, so the food is always "fresh". The same data is in `database/sample_dataset/*.csv`.

## Project structure

```
foodbridge/
├── backend/                 FastAPI application
│   ├── app/
│   │   ├── main.py          app setup, startup (tables, admin, scheduler), routers
│   │   ├── models.py        SQLAlchemy models (users, food_listings, food_requests, notifications, safety_reports)
│   │   ├── schemas.py       request / response models (Pydantic)
│   │   ├── safety.py        food-safety rules engine
│   │   ├── scheduler.py     expiry warnings + auto-expiry background job
│   │   ├── realtime.py      WebSocket hub
│   │   ├── geo.py           distance (haversine) + bounding box
│   │   ├── security.py      password hashing, JWT, role guards
│   │   ├── routers/         auth, listings, requests, notifications (+ /ws), admin
│   │   ├── seed.py          sample dataset loader
│   │   └── seed_images/     sample food images
│   ├── tests/               pytest suite (runs against PostgreSQL)
│   ├── requirements.txt · Dockerfile · .env.example
├── frontend/                React app (Vite)
│   ├── src/
│   │   ├── pages/           Home, Auth, Discover, ListingDetail, NewListing, Dashboards, Admin, Account
│   │   ├── components/      Navbar, Maps (Leaflet), FoodCard, shared UI
│   │   ├── api.js · auth.jsx · realtime.jsx · utils.js · styles.css
│   ├── nginx.conf · Dockerfile · .env.example
├── database/
│   ├── schema.sql           PostgreSQL DDL (types, tables, constraints, indexes)
│   └── sample_dataset/      users.csv, food_listings.csv, food_requests.csv
├── docs/                    INSTALLATION.md, DEPLOYMENT.md, API.md, screenshots/
└── docker-compose.yml
```

## Food-safety rules

Maximum time from preparation to expiry (hours). Defined in `backend/app/safety.py`:

| Category | Room temp | Kept hot | Refrigerated | Frozen |
|---|---|---|---|---|
| Cooked meal | 4 | 6 | 48 | 720 |
| Dairy | 4 | not allowed | 72 | 720 |
| Bakery | 48 | 6 | 120 | 720 |
| Raw produce | 72 | not allowed | 168 | 2160 |
| Beverages | 24 | 4 | 72 | 720 |
| Packaged | 8760 | not allowed | 8760 | 8760 |
| Other | 6 | 6 | 48 | 720 |

**Errors (listing refused):**
- preparation time in the future;
- expiry not after preparation;
- less than 30 minutes left before expiry;
- shelf-life limit exceeded;
- storage type not allowed for the category;
- no hygiene declaration.

**Warnings (listing marked *caution*, score reduced):**
- more than half the safe window already used;
- temperature control not confirmed for hot, chilled or frozen food;
- perishable food at room temperature;
- not sealed or covered;
- no allergen information;
- under 90 minutes left.

> These limits are conservative **platform defaults** based on common food-safety guidance. They are **not a legal standard**. Review them against your local regulator's rules (in India, FSSAI) before launch.

## Tests

```bash
cd backend
TEST_DATABASE_URL=postgresql+psycopg://foodbridge:foodbridge@localhost:5432/foodbridge_test pytest -q
```

The 12 tests cover:
- registration and login, plus role enforcement;
- the safety rules and image validation;
- distance-based discovery;
- the full request lifecycle (approve, reject, cancel, complete, quantity reservation);
- withdrawing a listing;
- expiry warnings and auto-expiry;
- admin verification, reports and removal;
- WebSocket push.

## License

MIT. Sample images are generated placeholders; replace them with real photos in production.
