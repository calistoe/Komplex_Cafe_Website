# ☕ Komplex Cafe – Full-Stack Cafe Management & Ordering System

A full-stack, web-based cafe management and online ordering platform designed to streamline customer ordering experiences and simplify cafe operations through two interconnected applications: a **Customer-Facing Guest Application** and an **Administrative Dashboard**.

<p align="center">
  <a href="https://komplex-guest.web.app/">
    <strong>Guest Application</strong>
  </a>
  &nbsp; | &nbsp;
  <a href="https://komplex-admin.web.app/admin/menu">
    <strong>Admin Dashboard</strong>
  </a>
</p>

---

## 📌 Project Overview

**Komplex Cafe** is an integrated cafe management and ordering system built to digitize the cafe's ordering workflow and administrative operations.

The platform consists of two separate but interconnected web applications:

1. **Guest Application (Customer Interface)** – A mobile-friendly web application that allows customers to browse the cafe menu, select products, place orders, complete checkout, and access order-related information.

2. **Admin Dashboard (Management Interface)** – A centralized administrative application that enables authorized administrators and staff to manage menu items, monitor orders, handle payments, manage users, and oversee other cafe operations.

Both applications integrate with Firebase services to support application data, authentication, and backend functionality.

## 🌐 Live Applications

| Application | Description | Live Link |
|---|---|---|
| Guest Application | Customer-facing mobile-friendly ordering platform | [Visit Guest App](https://komplex-guest.web.app/) |
| Admin Dashboard | Administrative and cafe management platform | [Visit Admin Dashboard](https://komplex-admin.web.app/admin/menu) |

## ✨ Key Features

### 1. Guest Application – Customer Interface

Designed to provide customers with a convenient and accessible digital cafe ordering experience.

- **Menu Browsing** – Explore available food, beverages, and other cafe products.
- **Product Details** – View menu item information and customize selections where supported.
- **Cart Management** – Review, modify, and manage selected items before checkout.
- **Checkout Process** – Complete order details through a guided checkout workflow.
- **Payment Options** – Access available payment methods and submit payment-related information.
- **Receipt Upload** – Upload payment receipts where applicable.
- **Order Confirmation** – View order confirmation and transaction-related information.
- **QR Code Integration** – Support QR-based access to the ordering platform.
- **Customer Feedback** – Submit feedback about the cafe experience.
- **Contact Information** – Access cafe contact details and communication channels.
- **Responsive Design** – Provide a mobile-friendly interface accessible across different screen sizes.

### 2. Admin Dashboard – Management Interface

Designed to centralize cafe operations and provide administrators and staff with tools to manage daily activities.

- **Dashboard Management** – View administrative information and operational summaries.
- **Menu Management** – Create, update, and manage cafe menu items and product information.
- **Order Management** – Monitor and manage incoming customer orders.
- **Payment Management** – Access and manage payment-related records.
- **Feedback Management** – Review and manage customer feedback.
- **Notification Management** – Handle administrative notifications.
- **User Management** – Manage user and staff information.
- **Table and QR Management** – Manage table-related QR code functionality.
- **Authentication** – Provide controlled access to administrative features.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js |
| Build Tool | Vite |
| Programming Language | JavaScript |
| UI Styling | CSS |
| Backend Services | Firebase |
| Database | Cloud Firestore |
| Authentication | Firebase Authentication |
| Cloud Functions | Firebase Cloud Functions |
| Hosting | Firebase Hosting |
| Routing | React Router |
| Data Visualization | Recharts |
| QR Code Integration | qrcode.react, react-qr-code |
| Icons | React Icons |

## 🏗️ System Architecture

The project follows a multi-application architecture where the Guest Application and Admin Dashboard serve different user roles while utilizing shared backend infrastructure.

```text
                  KOMPLEX CAFE SYSTEM
                          |
             +------------+------------+
             |                         |
             v                         v
      GUEST APPLICATION          ADMIN DASHBOARD
      (Customer Interface)       (Management Interface)
             |                         |
             |                         |
      - Browse Menu              - Manage Menu
      - Select Products          - Manage Orders
      - Manage Cart              - Manage Payments
      - Checkout                 - Manage Users
      - Upload Receipt           - View Feedback
      - Order Confirmation      - Notifications
             |                         |
             +------------+------------+
                          |
                          v
                   FIREBASE SERVICES
                          |
             +------------+------------+
             |            |            |
             v            v            v
         Firestore    Authentication  Cloud
          Database                     Functions
             |
             v
        Application Data
```

## 📁 Project Structure

```text
Komplex_Cafe_Website/
│
├── admin-app/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── css/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   ├── firebase.js
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
├── guest-app/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── css/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   ├── firebase.js
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
├── functions/
│   ├── index.js
│   └── package.json
│
├── firebase.json
├── .firebaserc
├── package.json
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Ensure that the following tools are installed:

- [Node.js](https://nodejs.org/)
- npm
- [Git](https://git-scm.com/)
- [Firebase Account](https://firebase.google.com/)

### 1. Clone the Repository

```bash
git clone https://github.com/calistoe/Komplex-Cafe-Website.git
```

Navigate to the project directory:

```bash
cd Komplex-Cafe-Website
```

### 2. Configure the Guest Application

Navigate to the guest application:

```bash
cd guest-app
```

Install dependencies:

```bash
npm install
```

Create a `.env.local` file and configure the required environment variables:

```env
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
VITE_FIREBASE_PROJECT_ID=your_firebase_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_FIREBASE_APP_ID=your_firebase_app_id

VITE_API_URL=your_api_url
VITE_APP_URL=your_app_url
VITE_NODE_ENV=development
```

Start the development server:

```bash
npm run dev
```

### 3. Configure the Admin Dashboard

Open another terminal and navigate to the admin application:

```bash
cd admin-app
```

Install dependencies:

```bash
npm install
```

Create an `.env.local` file and configure the required Firebase and application environment variables using the appropriate project configuration.

Start the development server:

```bash
npm run dev
```

### 4. Configure Firebase Cloud Functions

Navigate to the functions directory:

```bash
cd functions
```

Install dependencies:

```bash
npm install
```

Configure Firebase authentication and project access before deploying backend functions.

## 🚀 Production Build

Both applications use Vite for development and production builds.

**Build Guest Application:**

```bash
cd guest-app
npm run build
```

**Build Admin Dashboard:**

```bash
cd admin-app
npm run build
```

The generated production files are stored in each application's `dist/` directory.

## ☁️ Deployment

The project uses Firebase Hosting for deployment.

Live applications:

- Guest Application: https://komplex-guest.web.app/
- Admin Dashboard: https://komplex-admin.web.app/admin/menu

Firebase configuration and hosting settings are managed through the root Firebase configuration files.

## 🔐 Security

- Environment-specific configuration is managed through environment variables.
- Firebase Authentication supports controlled access to administrative functionality.
- Firebase security rules should enforce appropriate database access permissions.
- Private credentials and service account keys must never be committed to the repository.
- Administrative access should be restricted to authorized users.

## 👥 Development Team

**CODEPLAY DEVELOPERS**

**Team Members:**
- Mico Gutang
- Ysa Casanova
- Ella Enriquez
- Isabel Macamus
- Alexandra Rodriguez
- Daniel de Guzman

## 📄 License

This project is maintained as a software development project. Please contact the repository owner for permissions regarding reuse, distribution, or modification.

---

<p align="center">
  <strong>Komplex Cafe</strong><br/>
  A connected digital platform for customer ordering and cafe management.
</p>
