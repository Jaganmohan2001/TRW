# 🔧 MechanicGo – Roadside Assistance Platform

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=ff5c2b&height=200&section=header&text=MechanicGo&fontSize=80&fontColor=ffffff&fontAlignY=35&desc=Roadside%20Assistance%2C%20Redefined&descAlignY=60&descSize=22" width="100%"/>

**A roadside assistance platform connecting stranded drivers with mechanics.**

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.x-000000?style=for-the-badge&logo=flask)](https://flask.palletsprojects.com)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql)](https://mysql.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

</div>

---

## 📌 Project Overview

**MechanicGo** is a full-stack roadside assistance application designed to help vehicle owners find nearby mechanics when they experience vehicle breakdowns.

The application provides a platform where users can submit roadside assistance requests, mechanics can manage assigned jobs, and administrators can monitor platform activities.

The system uses GPS-based location information to support mechanic selection and roadside assistance management.

## ✨ Features

### 🚗 Car Owner Features

- One-tap SOS assistance request.
- GPS-based location sharing.
- Nearby mechanic matching.
- Vehicle issue selection.
- Request status tracking.
- Request history.
- Ratings and reviews.
- Request cancellation.

### 🔧 Mechanic Features

- Online/offline availability management.
- Location sharing.
- Assigned job management.
- Customer and request information.
- Job status updates.
- Earnings tracking.

### 👑 Admin Features

- Analytics dashboard.
- User management.
- Mechanic management.
- Assistance request monitoring.
- Request status management.
- Search and filtering.

## 🏗️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, Flask |
| Database | MySQL |
| Database Connector | mysql-connector-python |
| Maps | OpenStreetMap |
| Charts | Chart.js |
| Deployment | Render |
| Database Hosting | Railway |
| WSGI Server | Gunicorn |

## 🗄️ Database Structure

The project uses the following database tables:

1. `users` – Stores user account information.
2. `sessions` – Manages authentication sessions.
3. `mechanics` – Stores mechanic information and availability.
4. `sos_requests` – Stores roadside assistance requests.
5. `ratings` – Stores user ratings and reviews.
6. `notifications` – Stores application notifications.
7. `payments` – Stores payment-related information.

Database initialization is handled by the application.

## 📁 Project Structure

```text
MechanicGo/
│
├── app.py
├── database.py
├── requirements.txt
├── README.md
├── LICENSE
├── .gitignore
│
├── templates/
│   ├── index.html
│   ├── dashboard.html
│   ├── mechanic.html
│   └── admin.html
│
└── static/
    └── CSS, JavaScript and image assets (if present)
```

## ⚙️ Installation and Local Setup

### Prerequisites

- Python 3.8 or later.
- MySQL 8.0 or later.
- pip.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/Jaganmohan2001/TRW.git
cd TRW
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
```

Activate it on Linux/macOS:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory if the application requires environment variables.

Example configuration:

```env
SECRET_KEY=your_secure_secret_key
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=mechanicgo
DB_PORT=3306
```

Use your actual database configuration. Never upload passwords, API keys, or private credentials to GitHub.

### 5. Run the Application

```bash
python app.py
```

Open the application in your browser:

```text
http://localhost:5000
```

## ☁️ Deployment

The application can be deployed using cloud hosting platforms.

### Backend Deployment – Render

1. Push the project to GitHub.
2. Open Render.
3. Create a new Web Service.
4. Connect the GitHub repository.
5. Configure the build command:

```bash
pip install -r requirements.txt
```

6. Configure the start command:

```bash
gunicorn app:app
```

7. Add the required environment variables.
8. Deploy the application.

### Database Deployment – Railway

1. Create a Railway project.
2. Add a MySQL database.
3. Obtain the database connection details.
4. Configure the database environment variables in the hosting platform.
5. Verify the database connection.

**Note:** Deployment settings and environment variables must match the actual application configuration.

## 🔐 Security Considerations

- Keep database credentials private.
- Store sensitive configuration in environment variables.
- Do not commit `.env` files.
- Use secure passwords.
- Protect authentication credentials.
- Configure appropriate access controls.

## 🚀 Future Enhancements

- Real-time notifications.
- Online payment integration.
- Progressive Web Application support.
- Enhanced mechanic tracking.
- Additional analytics.
- Multi-language support.

## 📄 License

This project is distributed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

<div align="center">

**MechanicGo – Roadside Assistance, Redefined.**

Made with ❤️

</div>