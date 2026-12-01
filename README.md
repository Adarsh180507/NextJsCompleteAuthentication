# Next.js Complete Authentication

![Next.js](https://img.shields.io/badge/Next.js-16.4-black?logo=next.js)
![React](https://img.shields.io/badge/React-19.3-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9-47A248?logo=mongodb&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

A full-stack authentication system built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, **MongoDB (Mongoose)**, **JWT**, and **Nodemailer**. Implements secure password hashing, cookie-based JWT sessions, route protection middleware, and transactional email workflows.

---

## Features

- **User Registration & Login:** Secure signup and sign-in flows with salted password hashing via `bcryptjs`.
- **Stateless JWT Sessions:** Signs and verifies JWT tokens stored in cookies for authenticated user sessions and logout handling.
- **Route Protection Middleware:** Centralised `src/middleware.ts` intercepting requests to guard private routes and redirect authenticated users away from public auth pages.
- **Transactional Email Workflows:** Automated email dispatch via `nodemailer` for account verification and password reset tokens.
- **Modular Full-Stack Architecture:** Clean separation of database connection pooling (`dbConfig`), Mongoose schemas (`models`), reusable auth/mailer utilities (`helpers`), and Next.js App Router pages & API route handlers (`app`).

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework & Language** | Next.js 16.4 (App Router, Turbopack), React 19, TypeScript 5 |
| **Styling & UI Feedback** | Tailwind CSS 4, `react-hot-toast` |
| **Database & ODM** | MongoDB, Mongoose 9 |
| **Auth & Security** | `bcryptjs`, `jsonwebtoken`, Next.js `middleware.ts` |
| **Email & HTTP Client** | `nodemailer`, `axios` |

---

## Project Structure

```text
src/
├── app/             # Next.js App Router pages and API route handlers
├── dbConfig/        # MongoDB connection setup (Mongoose)
├── helpers/         # JWT helpers, token extraction, and Nodemailer utilities
├── models/          # Mongoose User schema and model definitions
└── middleware.ts    # Route protection & auth redirect middleware
```

---

## Environment Variables

Create a `.env` or `.env.local` file in the root directory:

```env
MONGO_URI=your_mongodb_connection_string
TOKEN_SECRET=your_jwt_secret_key
DOMAIN=http://localhost:3000

# SMTP / Nodemailer credentials (e.g., Mailtrap or Gmail SMTP)
SMTP_HOST=your_smtp_host
SMTP_PORT=2525
SMTP_USER=your_smtp_user
SMTP_PASS=your_smtp_password
```

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Adarsh180507/NextJsCompleteAuthentication.git](https://github.com/Adarsh180507/NextJsCompleteAuthentication.git)
   cd NextJsCompleteAuthentication
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the development server:**
   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create an optimised production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint checks |
