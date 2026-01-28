# MindWell 🌿

A comprehensive web application designed to support mental well-being through guided meditations, mood tracking, and stress management.

![Project Banner](https://images.unsplash.com/photo-1545205597-3d9d02c29597?w=1200&h=400&fit=crop)

## � Screenshots

| Dashboard & Meditation | Feature Overview |
|:---:|:---:|
| ![Dashboard](Screenshot/Screenshot%202026-01-29%20005229.png) | ![Meditation Player](Screenshot/Screenshot%202026-01-29%20005243.png) |
| **User Dashboard** | **Meditation Player** |

| Mobile View | Dark Mode |
|:---:|:---:|
| ![Mobile](Screenshot/Screenshot%202026-01-29%20005352.png) | ![Dark Mode](Screenshot/Screenshot%202026-01-29%20003841.png) |
| **Mobile Responsiveness** | **Dark Mode Interface** |

## �🚀 Features

- **Guided Meditations**: Access a library of soothing audio tracks for sleep, anxiety, and focus (powered by Freesound.org).
- **Mood Tracking**: Log daily stress levels, sleep quality, and energy.
- **Progress Dashboard**: Visualize your mental health journey with interactive charts.
- **Secure Authentication**: User registration and login system.
- **Admin Panel**: Manage content and users.

## 🛠️ Tech Stack

- **Frontend**: React, Vite, Recharts, React Hot Toast
- **Backend**: Node.js, Express, Mongoose
- **Database**: MongoDB

## 🏁 Quick Start

### Prerequisites
- Node.js (v14+)
- MongoDB (Local or Atlas)

### 1. Setup Backend
```bash
cd backend
npm install
# Create .env file (see backend/README.md)
npm run seed  # Populates database with initial data
npm run dev
```

### 2. Setup Frontend
```bash
cd frontend
npm install
npm run dev
```

### 3. Access the App
Open [http://localhost:5173](http://localhost:5173) in your browser.

## 🔐 Default Credentials

Use these credentials to log in and test the application features.

| Role | Email | Password |
|------|-------|----------|
| **Admin** | `admin@mentalhealthapp.com` | `Admin@123456` |
| **User** | `user@example.com` | `User@123456` |

> **Note**: You can create new users via the Sign Up page.

## 📂 Project Structure

- `frontend/`: React application source code
- `backend/`: API server and database models
- `database/`: Database setup scripts and raw data files

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request
