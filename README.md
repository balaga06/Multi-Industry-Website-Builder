# Multi-Industry Website Builder

### A Full-Stack Platform for Building and Managing Industry-Specific Websites

A centralized web platform that simplifies website creation through customizable templates, business profile management, and subscription-based plans.

\<p align="left">   \<img src="[https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB](https://img.shields.io/badge/React-20232A?style=for-the-badge\&logo=react\&logoColor=61DAFB)" alt="React" />   \<img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python" />   \<img src="[https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white](https://img.shields.io/badge/Flask-000000?style=for-the-badge\&logo=flask\&logoColor=white)" alt="Flask" />   \<img src="[https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge\&logo=mysql\&logoColor=white)" alt="MySQL" />   \<img src="[https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge\&logo=vite\&logoColor=white)" alt="Vite" /> \</p>

---

## Overview

**Multi-Industry Website Builder** is a full-stack web application designed to help businesses establish their digital presence without requiring extensive technical knowledge.

The platform provides a centralized environment where users can register, manage business information, upload media, explore industry-specific website templates, select subscription plans, and manage their website through an intuitive dashboard.

The application combines a React frontend, Python Flask backend, and MySQL database to deliver an integrated website-building experience.

## Key Features

### Authentication and Account Management

- User registration and login.
- Email OTP verification.
- Password recovery and reset.
- Protected dashboard access.
- Account and profile management.

### Business Profile Management

- Company information and business descriptions.
- Industry and contact information.
- Company logo and founder photo uploads.
- Services, portfolio, and gallery management.
- Business information editing.

### Client Dashboard

- Centralized business management.
- Access to submitted business information.
- Account settings.
- Notifications and updates.

### Website Template Management

- Industry-specific website templates.
- Template previews and demonstrations.
- Dynamic display of business information.
- Public-facing website pages.

### Subscription Plans

| Plan         | Description                     |
| ------------ | ------------------------------- |
| Basic        | Essential website features      |
| Standard     | Additional website capabilities |
| Professional | Advanced website features       |
| Premium      | Expanded website capabilities   |

### Payment Management

- Razorpay payment integration interface.
- Subscription plan selection.
- Payment testing support.

### Additional Capabilities

- Google Maps location preview.
- Image upload and preview.
- Form validation and error handling.
- Responsive user interface.
- Notification management.

## Technology Stack

| Category          | Technologies         |
| ----------------- | -------------------- |
| Frontend          | React.js, JavaScript |
| Build Tool        | Vite                 |
| Styling           | CSS, Tailwind CSS    |
| UI Icons          | Lucide React         |
| Routing           | React Router DOM     |
| HTTP Client       | Axios                |
| Backend           | Python, Flask        |
| API Architecture  | REST APIs            |
| Database          | MySQL                |
| Database Hosting  | Railway              |
| Backend Hosting   | Render               |
| Frontend Hosting  | Vercel               |
| Production Server | Gunicorn             |
| Version Control   | Git, GitHub          |

## Application Architecture

The application follows a three-layer architecture.

```text
                  USER
                    |
                    v
             REACT FRONTEND
               (Vite + CSS)
                    |
                    v
                  AXIOS
              HTTP Requests
                    |
                    v
              FLASK BACKEND
                (REST APIs)
                    |
                    v
              MYSQL DATABASE
                 (Railway)
```

- **Presentation Layer:** Manages the user interface, forms, pages, and dashboard.
- **Application Layer:** Handles API requests, validation, and business logic.
- **Data Layer:** Stores and retrieves user and business information.

## Project Structure

```text
Multi-Industry-Website-Builder/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   ├── forms/
│   │   │   ├── layout/
│   │   │   └── website/
│   │   ├── context/
│   │   ├── data/
│   │   ├── hooks/
│   │   ├── pages/
│   │   │   ├── auth/
│   │   │   ├── dashboard/
│   │   │   └── public/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── .env.example
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── app.py
│   ├── db_config.py
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   ├── services/
│   ├── utils/
│   └── .env.example
│
├── database/
│   └── seed_data.sql
│
├── .gitignore
└── README.md
```

*This is a high-level representation of the project structure. Refer to the repository for the actual implementation.*

## Installation and Setup

### Prerequisites

Make sure the following tools are installed:

- Python
- Node.js and npm
- MySQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/balaga06/Multi-Industry-Website-Builder.git

cd Multi-Industry-Website-Builder
```

### 2. Frontend Setup

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the development server:

```bash
npm run dev
```

Frontend URL:

`http://localhost:5173`

### 3. Backend Setup

Open a separate terminal and navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables using the provided `.env.example` file.

Start the Flask application using its configured entry point.

Backend URL:

`http://127.0.0.1:5000`

### 4. Database Configuration

1. Set up a MySQL database.
2. Configure the database connection details.
3. Initialize the required database schema.
4. Execute the seed SQL script if required.
5. Verify the database connection.

## Environment Configuration

The application uses environment variables to manage configuration separately from application code.

**Frontend `.env`:**

```env
VITE_API_URL=http://localhost:5000/api
```

**Backend configuration:**

Refer to `backend/.env.example` for the required application and database environment variables.

> **Security:** Never commit actual `.env` files, passwords, API keys, database credentials, or payment gateway secrets to GitHub.

## Deployment

The application uses the following deployment infrastructure:

| Component | Platform |
| --------- | -------- |
| Frontend  | Vercel   |
| Backend   | Render   |
| Database  | Railway  |

### Live Application

- **Frontend:** [Open Application](https://multi-industry-website-builder.vercel.app)
- **Backend:** [Backend Service](https://multi-industry-website-builder-ny0j.onrender.com)
- **Database Health Check:** [Check Database Connection](https://multi-industry-website-builder-ny0j.onrender.com/health/db)

For production deployment, configure the frontend `VITE_API_URL` environment variable with the deployed backend API URL.

## Future Enhancements

- AI-assisted website content generation.
- Intelligent industry-based template recommendations.
- AI-powered customer support chatbot.
- Advanced website customization.
- SEO optimization assistance.
- Additional industry-specific templates.
- Website analytics and reporting.

## Project Objectives

- Simplify website creation for businesses.
- Provide centralized business information management.
- Offer reusable templates across different industries.
- Enable convenient website management through a dashboard.
- Build a foundation for scalable website-building capabilities.

## Conclusion

Multi-Industry Website Builder brings business profile management, industry-specific templates, subscription plans, and website management capabilities together in one platform.

Built with React.js, Python Flask, and MySQL, the application aims to simplify website creation and help businesses establish their digital presence.

---

**Repository:** [Multi-Industry Website Builder – GitHub](https://github.com/balaga06/Multi-Industry-Website-Builder)
