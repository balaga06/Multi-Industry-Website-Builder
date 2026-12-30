# Multi-Industry Website Builder

\<p align="center">   \<strong>A Full-Stack Platform for Building and Managing Industry-Specific Websites\</strong> \</p>

\<p align="center">   A centralized web platform that simplifies website creation through customizable templates, business profile management and subscription-based plans. \</p>

---

## Overview

**Multi-Industry Website Builder** is a full-stack web application designed to help businesses establish their online presence without requiring extensive technical knowledge.

The platform enables users to create an account, submit business information, upload media, explore industry-specific website templates, select subscription plans and manage their website through an intuitive dashboard.

By integrating a React-based frontend, a Python Flask backend and a MySQL database, the application provides a structured environment for business information management and website creation.

## Core Features

### Authentication and Account Management

- User registration and login.
- Email OTP verification.
- Password recovery and reset functionality.
- Protected dashboard access.
- Account and profile management.

### Business Profile Management

- Capture and manage company information.
- Add business descriptions, industry and contact details.
- Upload company logos and founder photographs.
- Manage services, portfolio items and gallery images.
- Update previously submitted business information.

### Client Dashboard

- Centralized business management interface.
- Access and update submitted information.
- Manage account settings.
- View notifications and relevant updates.

### Website Template Management

- Industry-oriented website templates.
- Template previews and demonstrations.
- Display business information through selected templates.
- Public-facing website pages.

### Subscription Plans

The platform provides four website plan categories:

| Plan         | Description                     |
| ------------ | ------------------------------- |
| Basic        | Essential website features      |
| Standard     | Additional website capabilities |
| Professional | Advanced website features       |
| Premium      | Expanded website capabilities   |

### Payment Management

- Razorpay payment integration interface.
- Subscription plan selection workflow.
- Payment testing support.

### Additional Capabilities

- Google Maps location preview.
- Image upload and preview.
- Form validation and error handling.
- Responsive user interface.
- Notification management.

## Technology Stack

| Layer               | Technologies         |
| ------------------- | -------------------- |
| Frontend            | React.js, JavaScript |
| Frontend Build Tool | Vite                 |
| Styling             | CSS, Tailwind CSS    |
| UI Icons            | Lucide React         |
| Routing             | React Router DOM     |
| API Communication   | Axios                |
| Backend             | Python, Flask        |
| API Architecture    | REST APIs            |
| Database            | MySQL                |
| Database Hosting    | Railway              |
| Backend Deployment  | Render               |
| Frontend Deployment | Vercel               |
| Production Server   | Gunicorn             |
| Version Control     | Git, GitHub          |

## Application Architecture

The application follows a three-layer architecture consisting of the presentation layer, application layer and data layer.

```text
                 CLIENT
                   |
                   v
          PRESENTATION LAYER
             React + Vite
                   |
                   v
             API CLIENT
                Axios
                   |
                   v
          APPLICATION LAYER
             Python Flask
              REST APIs
                   |
                   v
               DATA LAYER
                MySQL
               Railway
```

**Presentation Layer:** Handles user interactions, application pages, forms and dashboard interfaces.

**Application Layer:** Processes API requests, applies business logic, validates information and manages application operations.

**Data Layer:** Stores and retrieves user information, business details and other application records.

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

*The structure is presented as a high-level overview. Refer to the repository for the current implementation.*

## Getting Started

Follow these instructions to set up the application in a local development environment.

### Prerequisites

Ensure the following tools are installed:

- Python
- Node.js and npm
- MySQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/balaga06/Multi-Industry-Website-Builder.git

cd Multi-Industry-Website-Builder
```

### 2. Configure the Frontend

Navigate to the frontend directory:

```bash
cd frontend
```

Install the project dependencies:

```bash
npm install
```

Create a `.env` file in the frontend directory:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the Vite development server:

```bash
npm run dev
```

Frontend development URL:

`http://localhost:5173`

### 3. Configure the Backend

Open a separate terminal and navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

Install the backend dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables using the provided `.env.example` file.

Start the Flask application using its configured entry point.

Backend development URL:

`http://127.0.0.1:5000`

### 4. Database Configuration

1. Set up a MySQL database.
2. Configure the database connection using the backend environment variables.
3. Initialize the required database schema.
4. Run the available seed scripts if needed.
5. Verify the database connection before using the application.

## Environment Configuration

The application uses environment variables to separate configuration from source code.

**Frontend configuration:**

```env
VITE_API_URL=http://localhost:5000/api
```

**Backend configuration:**

Refer to `backend/.env.example` for the required application and database environment variables.

> **Security Notice:** Do not commit actual environment files, passwords, secret keys, database credentials or payment gateway secrets to the repository.

## Deployment

The application uses the following deployment infrastructure:

| Application Component | Hosting Platform |
| --------------------- | ---------------- |
| Frontend              | Vercel           |
| Backend               | Render           |
| Database              | Railway          |

### Production URLs

| Service               | URL                                                                                             |
| --------------------- | ----------------------------------------------------------------------------------------------- |
| Frontend Application  | [Open Application](https://multi-industry-website-builder.vercel.app)                           |
| Backend Service       | [Backend URL](https://multi-industry-website-builder-ny0j.onrender.com)                         |
| Database Health Check | [Check Database Connection](https://multi-industry-website-builder-ny0j.onrender.com/health/db) |

**Production Configuration:** The frontend API environment variable should point to the deployed Flask backend API URL.

## Future Scope

The platform can be extended with additional capabilities, including:

- AI-assisted website content generation.
- Intelligent industry-based template recommendations.
- AI-powered customer support chatbot.
- Advanced website customization tools.
- SEO content and optimization assistance.
- Additional industry-specific templates.
- Website performance analytics and reporting.

## Project Objectives

- Simplify the process of creating business websites.
- Provide a centralized business information management system.
- Offer reusable templates for different business industries.
- Enable users to manage website-related information through a dashboard.
- Establish a scalable foundation for future website-building capabilities.

## Conclusion

The Multi-Industry Website Builder brings together business profile management, website templates, subscription plans and web application technologies into a unified platform.

Built using React.js, Python Flask and MySQL, the application provides a foundation for simplifying website creation and supporting businesses in establishing their digital presence.

---

\<p align="center">
&#x20; \<strong>Multi-Industry Website Builder\</strong>\<br/>
&#x20; Full-Stack Web Application
\</p>

\<p align="center">
&#x20; \<a href="[https://github.com/balaga06/Multi-Industry-Website-Builder](https://github.com/balaga06/Multi-Industry-Website-Builder)">GitHub Repository\</a>
\</p>
