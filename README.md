# 🚀 One App - Delivery & Marketplace Admin Dashboard

A modern, high-performance Admin Control Panel built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, and **Tailwind CSS v4**. 

This dashboard provides a complete management suite for marketplace operations, including stores, categories, orders, geographic coverage areas, promotional banners, role-based user management, and real-time notifications.

---

## ✨ Features

- 📊 **Dashboard & Analytics**: Real-time overview of key platform metrics, order status, and business performance.
- 🏪 **Stores & Store Types**: Manage vendor listings, store configurations, categories, and business types.
- 📦 **Order Management**: Monitor and track incoming customer orders through their complete lifecycle.
- 🗺️ **Areas & Places**: Configure geographic delivery zones, regions, and location-based coverage.
- 🎯 **Banners & Marketing**: Create, publish, and schedule promotional banners for targeted campaigns.
- 👥 **User & Role Administration**: Enterprise-grade Role-Based Access Control (RBAC), permission management, and user profiles.
- 🔔 **Notification Center**: Send and broadcast administrative alerts and notifications.
- 🌐 **Internationalization (i18n)**: Seamless support for English and Arabic with automated **RTL & LTR** layout switching.
- 🌓 **Theme Management**: Dark and light mode toggle powered by `next-themes`.

---

## 🛠️ Tech Stack

| Category | Technology |
| :--- | :--- |
| **Framework** | [Next.js 16](https://nextjs.org/) (App Router), [React 19](https://react.dev/) |
| **Language** | [TypeScript](https://www.typescriptlang.org/) |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com/), Radix UI Primitives, `clsx`, `tailwind-merge` |
| **Data Fetching** | [TanStack React Query v5](https://tanstack.com/query/latest), Axios |
| **Forms & Validation** | Formik, Yup |
| **Localization (i18n)** | `i18next`, `react-i18next`, Arabic (RTL) & English (LTR) |
| **Icons & UI Components** | Lucide React, Sonner, React Hot Toast, Next Themes |
| **Session & Auth** | Cookie-based authentication (`js-cookie`, `react-cookie`) |

---

## 📁 Project Structure

```text
Dashboard App/
├── app/                      # Next.js App Router pages
│   ├── (main pages)          # Root routes
│   ├── admin/                # Admin module (Stores, Orders, Areas, Banners, Users, Roles, etc.)
│   ├── auth/                 # Authentication pages (Login, Register)
│   ├── globals.css           # Global Tailwind CSS setup
│   └── layout.tsx            # Root application layout
├── components/               # Reusable UI & domain components
│   ├── admin/                # Admin components
│   ├── areas/                # Area management UI
│   ├── banners/              # Banner management UI
│   ├── categories/           # Category UI
│   ├── stores/               # Store UI
│   └── ui/                   # Shared UI primitives (Radix, buttons, inputs)
├── constants/                # Project constants & API configuration
│   └── config.ts             # API Base URL & environment setup
├── context/                  # React context providers (Auth, i18n, Theme, Settings)
├── controllers/              # API controller services (Stores, Orders, Users, Banners, etc.)
├── helper/                   # Helper functions & utility tools
├── hooks/                    # Custom React hooks (React Query queries & mutations)
├── i18n/                     # Localization setup (en.json, ar.json)
├── lib/                      # Common library helpers (Tailwind merge utils)
├── provider/                 # Combined top-level providers wrapper
└── types/                    # TypeScript interfaces & type definitions
```

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed on your machine:
- **Node.js**: `v18.17` or higher
- **npm** or **yarn** / **pnpm** / **bun**

### Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd "Dashboard App"
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure Environment / API Endpoint**:
   Check or modify the API configuration in `constants/config.ts`:
   ```typescript
   export const config = {
       API_URL: "https://one-app-nest-js.onrender.com/api/v1",
       // API_URL: "http://localhost:3000/api/v1",
   };
   ```

4. **Run the Development Server**:
   ```bash
   npm run dev
   ```

5. **Open in Browser**:
   Navigate to [http://localhost:3000](http://localhost:3000) to view the dashboard.

---

## 📜 Available Scripts

In the project directory, you can run:

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Next.js development server. |
| `npm run build` | Compiles and builds the production application. |
| `npm run start` | Starts the production server after building. |
| `npm run lint` | Runs ESLint to check for code quality and style issues. |

---

## 🌐 Localization (i18n)

The dashboard supports full multi-language capabilities. Translation strings are located in `i18n/locales/`:
- `en.json` - English translations
- `ar.json` - Arabic translations (with auto RTL direction switching)

Language switching is handled dynamically through the `i18n` context provider.

---

## 🛡️ License

This project is proprietary software for **One App / Delivery App**. All rights reserved.
