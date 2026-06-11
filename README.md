# RetailPro

A modern retail billing & inventory management system frontend built with React 19, Vite, Tailwind CSS, React Router DOM, Java 21, Spring Boot 3, Hibernate/JPA, Spring Security, JWT, RBAC and MySQL.

## Screenshots

<img width="1920" height="1030" alt="image" src="https://github.com/user-attachments/assets/cd283ef7-c19a-4032-9792-573f1d4289b6" />
<img width="1920" height="1030" alt="image" src="https://github.com/user-attachments/assets/e9704f3e-deed-4a9e-afee-4292068d3a29" />
<img width="1920" height="1030" alt="image" src="https://github.com/user-attachments/assets/2750d9ee-5a14-4144-897a-971c6af84261" />
<img width="1920" height="1030" alt="image" src="https://github.com/user-attachments/assets/a884645b-86af-4723-a728-c969f364632d" />
<img width="1920" height="1030" alt="image" src="https://github.com/user-attachments/assets/133cda3b-82de-40a6-9eda-a1a8e7870e69" />
<img width="1920" height="1030" alt="image" src="https://github.com/user-attachments/assets/ead4f7da-cdd4-4950-a438-61894abd8593" />
<img width="1920" height="1030" alt="image" src="https://github.com/user-attachments/assets/07e07fde-0c24-4f86-9768-00d1f845640b" />


## Setup & Run

### Prerequisites

- Java 21
- Spring Boot backend running at `http://localhost:8080`
- npm

### Install & Start

Run as Spring Boot App

Open [http://localhost:5173](http://localhost:8080)

```bash
cd retailpro/frontend
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

### Build for Production

```bash
npm run build
npm run preview
```

## Project Structure

```
retailpro
├─backend/
  ├── test/
  ├── main/
  │   ├── java/
  │   │   ├── com/
  │   │   │   │── retailpro
  │   │   │   │   ├── controller
  │   │   │   │   ├── dto
  │   │   │   │   ├── entity
  │   │   │   │   ├── enums
  │   │   │   │   ├── exception
  │   │   │   │   ├── repository
  │   │   │   │   ├── security
  │   │   │   │   ├── service
  │   │   │   │   ├── util
  │   │   │   │   ├── RetailproBackendApplication.java
  │   ├── resources/
  │   │   └── application.properties
  ├── pom.xml
  ├── mvnw.cmd
  ├── HELP.md
├─frontend/
  ├── public/
  ├── src/
  │   ├── components/
  │   │   ├── layout/
  │   │   │   ├── DashboardLayout.jsx   # Sidebar + Topbar wrapper
  │   │   │   ├── Sidebar.jsx           # Navigation sidebar
  │   │   │   ├── Topbar.jsx            # Top navigation bar
  │   │   │   └── PublicNavbar.jsx      # Navbar for public pages
  │   │   └── ui/
  │   │       └── index.jsx             # Reusable UI components
  │   ├── context/
  │   │   └── AuthContext.jsx           # Auth state + login/register/logout
  │   ├── pages/
  │   │   ├── HomePage.jsx
  │   │   ├── LoginPage.jsx
  │   │   ├── RegisterPage.jsx
  │   │   ├── AboutPage.jsx
  │   │   ├── ContactPage.jsx
  │   │   ├── DashboardPage.jsx
  │   │   ├── CategoriesPage.jsx
  │   │   ├── ProductsPage.jsx
  │   │   ├── BillingPage.jsx
  │   │   └── InvoicesPage.jsx
  │   ├── services/
  │   │   └── api.js                    # Axios instance with JWT interceptor
  │   ├── App.jsx                       # Router + protected routes
  │   ├── main.jsx
  │   └── index.css
  ├── index.html
  ├── package.json
  ├── tailwind.config.js
  ├── postcss.config.js
  └── vite.config.js
```

## Authentication

- JWT token stored in `localStorage`
- Axios interceptor adds `Authorization: Bearer <token>` to all API calls
- Automatic redirect to `/login` on 401 responses
- Role-based: `ADMIN` and `STAFF` supported

## 📄 Pages

| Route         | Page            | Auth Required               | Authrization Required       |
| ------------- | --------------- | --------------------------- | --------------------------- |
| `/`           | Home            | No                          | No
| `/about`      | About           | No                          | No
| `/contact`    | Contact         | No                          | No
| `/login`      | Login           | No (redirects if logged in) | No
| `/register`   | Register        | No (redirects if logged in) | No
| `/dashboard`  | Dashboard       | Yes                         | ADMIN
| `/categories` | Categories      | Yes                         | ADMIN & STAFF (Limited)
| `/products`   | Products        | Yes                         | ADMIN & STAFF (Limited)
| `/billing`    | Billing (POS)   | Yes                         | ADMIN & STAFF
| `/invoices`   | Invoice History | Yes                         | ADMIN & STAFF
| `/users`      | Invoice History | Yes                         | ADMIN

## Design System

- **Font**: Plus Jakarta Sans
- **Sidebar**: `bg-slate-800`
- **Primary**: `bg-blue-600`
- **Background**: `bg-slate-50`
- **Cards**: `bg-white` with `border-slate-200` and `shadow-sm`
- **Success**: Green variants
- **Danger**: Red variants

## API Base URL

All API calls go to: `http://localhost:8080/api`

To change this, update `src/services/api.js`.
