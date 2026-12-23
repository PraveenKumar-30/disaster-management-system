# 🛡️ Disaster Management System

A full-stack, web-based **Disaster Management System** designed for emergency communication, disaster reporting, SOS alerting, and rescue coordination. Citizens and volunteers can report incidents with geocoded map markers and trigger SOS alerts, while administrators monitor live statistics, manage reports, and respond to emergencies from a dedicated dashboard.

---

## ✨ Key Features

### Authentication & Role-Based Access
- User registration and login for **Citizen**, **Volunteer**, and **Administrator** roles.
- Password hashing using **bcrypt** (10 salt rounds).
- Stateless authentication using **JSON Web Tokens (JWT)** with a 2-hour expiry.
- Role-based routing and backend authorization middleware (`authenticateToken`, `requireAdmin`).

### Citizen & Volunteer Dashboard (`dashboard.html`)
- **Emergency SOS Button:** Sends an SOS alert to the backend database (`POST /api/sos`) and plays a 5-second alternating emergency alarm tone via the **Web Audio API**.
- **Disaster Reporting:** Submit reports by type (`Flood`, `Fire`, `Earthquake`, `Storm`, `Landslide`, `Other`), location, description, and affected count. Locations are automatically geocoded into latitude/longitude coordinates via the **Open-Meteo Geocoding API**.
- **Interactive Disaster Map:** Powered by **Leaflet.js (v1.9.4)** and **OpenStreetMap**, displaying disaster reports as red markers (grouped by coordinates with popups) and safe shelters as green markers, with automatic bounds fitting.
- **My Reports & Profile:** View your previously submitted disaster reports with live statuses and your account details.
- **Emergency Alerts & Safe Shelters:** Dedicated dashboard sections for active warnings, quick actions, and nearby shelter information.

### Administrator Dashboard (`admin.html`)
- **Live Statistics Cards:** Displays **Total SOS Alerts**, **Active SOS**, **Disaster Reports**, and **Registered Users** (auto-refreshes every 10 seconds).
- **Disaster Report Management:** View all submitted reports with reporter details and update statuses (`Pending` → `In Progress` → `Resolved`).
- **SOS Emergency Alert Monitoring:** Polls for new SOS alerts every 10 seconds, displays a flashing notification banner, plays a 3-tone audio alert on new emergencies, and allows status updates (`Active` → `Responding` → `Resolved`).
- **User Directory:** View all registered users, roles, contact info, and locations.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript |
| **Mapping & Geocoding** | Leaflet.js `1.9.4`, OpenStreetMap tiles, Open-Meteo Geocoding API |
| **Audio Alerts** | Web Audio API |
| **Backend** | Node.js, Express `5.2.1` |
| **Database** | TiDB Cloud / MySQL (`mysql2` `3.24.4`, TLS `1.2`) |
| **Security & Config** | `bcrypt` `6.0.0`, `jsonwebtoken` `9.0.3`, `dotenv` `18.0.5` |

---

## 📁 Project Structure

```text
disaster-management-system/
├── backend/
│   ├── package.json        # Backend dependencies & start script
│   └── server.js           # Express API server, auth middleware, DB connection & static file serving
├── index.html              # Login & registration page
├── script.js               # Auth UI logic & API calls
├── style.css               # Styles for login/registration page
├── dashboard.html          # Citizen & volunteer dashboard
├── dashboard.js            # Report submission, geocoding, SOS alarm, Leaflet map logic
├── dashboard.css           # Styles for user dashboard
├── admin.html              # Administrator control panel
├── admin.js                # Admin stats, report/SOS status management, 10s polling alerts
├── admin.css               # Styles for admin dashboard
├── package.json            # Root dependency manifest (mysql2)
├── .gitignore              # Ignores node_modules and .env files
└── README.md               # Project documentation
```

---

## ⚙️ Prerequisites

- **Node.js** (v18 or higher recommended) & **npm**
- **TiDB Cloud** (MySQL-compatible serverless database) or a **MySQL** server configured with TLS `1.2+`

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/PraveenKumar-30/disaster-management-system.git
cd disaster-management-system
```

### 2. Install dependencies

Install the backend dependencies (this is where the Express server runs):

```bash
cd backend
npm install
```

### 3. Configure environment variables

Create a `.env` file inside the `backend/` directory (it is already excluded from Git via `.gitignore`):

```env
PORT=5000
JWT_SECRET=replace_with_a_strong_random_secret

DB_HOST=your-tidb-or-mysql-host
DB_PORT=4000
DB_USER=your-database-user
DB_PASSWORD=your-database-password
DB_NAME=your-database-name
```

| Variable | Description | Default |
| :--- | :--- | :--- |
| `PORT` | Port the Express server listens on | `5000` |
| `JWT_SECRET` | Secret key used to sign and verify JWT tokens | *(required)* |
| `DB_HOST` | TiDB Cloud or MySQL hostname | *(required)* |
| `DB_PORT` | Database port | `4000` |
| `DB_USER` | Database username | *(required)* |
| `DB_PASSWORD` | Database password | *(required)* |
| `DB_NAME` | Target database name | *(required)* |

> **Note:** `backend/server.js` connects using SSL with `minVersion: "TLSv1.2"`, which matches TiDB Cloud's requirements out of the box.

### 4. Set up the database schema

Create the following three tables in your MySQL / TiDB database based on the queries used in `backend/server.js`:

```sql
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    phone VARCHAR(30),
    role ENUM('citizen', 'volunteer', 'administrator') NOT NULL DEFAULT 'citizen',
    location VARCHAR(150),
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS disaster_reports (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    disaster_type VARCHAR(50) NOT NULL,
    location VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    people_affected INT NOT NULL DEFAULT 0,
    latitude DOUBLE,
    longitude DOUBLE,
    status ENUM('Pending', 'In Progress', 'Resolved') NOT NULL DEFAULT 'Pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE IF NOT EXISTS sos_alerts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    location VARCHAR(255) DEFAULT 'Not provided',
    message VARCHAR(255) DEFAULT 'Emergency SOS alert',
    status ENUM('Active', 'Responding', 'Resolved') NOT NULL DEFAULT 'Active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 5. Run the application

From the `backend/` directory:

```bash
npm start
```

The Express server serves both the REST API and the static frontend files:

- **App / Login:** `http://localhost:5000`
- **User Dashboard:** `http://localhost:5000/dashboard.html`
- **Admin Dashboard:** `http://localhost:5000/admin.html`
- **Backend Health Check:** `http://localhost:5000/api/test`
- **Database Health Check:** `http://localhost:5000/api/database-test`

---

## 📡 API Reference

Protected routes require the header:

```http
Authorization: Bearer <your_jwt_token>
```

### Health Checks

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/test` | None | Verifies the Express backend is running |
| `GET` | `/api/database-test` | None | Executes `SELECT 1` to verify DB connectivity |

### Authentication

| Method | Endpoint | Auth | Request Body / Notes |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/register` | None | `{ name, email, phone, role, location, password }` |
| `POST` | `/api/login` | None | `{ email, password }` → returns `{ message, token, user }` |

### User Endpoints

| Method | Endpoint | Auth | Request Body / Notes |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/disaster-reports` | JWT | `{ disasterType, location, description, peopleAffected, latitude, longitude }` |
| `GET` | `/api/map/disaster-reports` | JWT | Returns reports with non-null `latitude` and `longitude` |
| `GET` | `/api/my-reports/:userId` | JWT | Returns reports submitted by the authenticated user |
| `POST` | `/api/sos` | JWT | `{ location }` (optional; defaults to `"Not provided"`) |

### Administrator Endpoints

All `/api/admin/*` endpoints require a valid JWT with `role === "administrator"`.

| Method | Endpoint | Auth | Request Body / Notes |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/admin/dashboard-stats` | Admin JWT | Returns `{ totalSOS, activeSOS, totalReports, totalUsers }` |
| `GET` | `/api/admin/disaster-reports` | Admin JWT | Lists all reports joined with reporter name and email |
| `PUT` | `/api/admin/disaster-reports/:id/status` | Admin JWT | `{ status }`: `Pending`, `In Progress`, or `Resolved` |
| `GET` | `/api/admin/sos-alerts` | Admin JWT | Lists all SOS alerts joined with user name and phone |
| `PUT` | `/api/admin/sos-alerts/:id/status` | Admin JWT | `{ status }`: `Active`, `Responding`, or `Resolved` |
| `GET` | `/api/admin/users` | Admin JWT | Lists all users (excluding password hashes) |

---

## 🔄 Application Flow

```text
  index.html (Register / Login)
          │
          ├── POST /api/login ──► JWT + User stored in localStorage
          │
          ├── role === "administrator" ──► admin.html
          │                                 ├── Live stats polling (10s)
          │                                 ├── Manage disaster reports
          │                                 ├── Monitor & respond to SOS alerts (10s + audio)
          │                                 └── View registered users
          │
          └── citizen / volunteer ───────► dashboard.html
                                            ├── Submit report (Open-Meteo Geocoding)
                                            ├── View interactive map (Leaflet + OSM)
                                            ├── Trigger SOS alert (DB + Web Audio alarm)
                                            └── Track personal reports & profile
```

---

## 📌 Current Limitations & Future Enhancements

A few items currently use placeholder UI or are good candidates for hardening before production use:

- **Static sample UI sections:** The summary cards, emergency alerts list, "Recent Disaster Reports" table, and safe shelter cards/markers on `dashboard.html` currently use static sample data.
- **Unwired placeholder controls:** The `Forgot Password?` flow displays a placeholder prompt, and the `Find Shelter` / `Emergency Contact` quick-action handlers are not yet implemented.
- **Security hardening:** Restrict self-registration of the `administrator` role, clear the JWT `token` from `localStorage` on logout (in addition to `loggedInUser`), add server-side input validation/rate limiting, and replace `alert()` popups with inline notifications.

---

## 🙏 Credits

Originally created by [sinchanaranganth-lang/disaster-management-system](https://github.com/sinchanaranganth-lang/disaster-management-system). Documented and published by [PraveenKumar-30](https://github.com/PraveenKumar-30).
