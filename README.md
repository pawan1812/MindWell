# MindWell 🌿(Web Application)

A comprehensive web application designed to support mental well-being through guided meditations, mood tracking, and stress management.

![Project Banner](https://images.unsplash.com/photo-1545205597-3d9d02c29597?w=1200&h=400&fit=crop)

## 📸 Gallery

<div align="center">

### Key Features
| Dashboard | Meditation Player |
|:---:|:---:|
| ![Dashboard](Screenshot/dashboard.png) | ![Meditation Player](Screenshot/meditation_player.png) |

| Mobile View | Dark Mode |
|:---:|:---:|
| ![Mobile](Screenshot/mobile_view.png) | ![Dark Mode](Screenshot/dark_mode.png) |

### App Tour
| | | |
|:---:|:---:|:---:|
| ![App Shot 1](Screenshot/screenshot_1.png) | ![App Shot 2](Screenshot/screenshot_2.png) | ![App Shot 3](Screenshot/screenshot_3.png) |
| ![App Shot 4](Screenshot/screenshot_4.png) | ![App Shot 5](Screenshot/screenshot_5.png) | ![App Shot 6](Screenshot/screenshot_6.png) |
| ![App Shot 7](Screenshot/screenshot_7.png) | ![App Shot 8](Screenshot/screenshot_8.png) | ![App Shot 9](Screenshot/screenshot_9.png) |
| ![App Shot 10](Screenshot/screenshot_10.png) | ![App Shot 11](Screenshot/screenshot_11.png) | ![App Shot 12](Screenshot/screenshot_12.png) |
| ![App Shot 13](Screenshot/screenshot_13.png) | | |

</div>

## 🚀 Features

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

### Admin Accounts
| Role | Email | Password |
|------|-------|----------|
| **Main Admin** | `admin@mentalhealthapp.com` | `Admin@123456` |
| **Super Admin** | `superadmin@mentalhealthapp.com` | `Admin@123456` |
| **Content Mgr** | `content@mentalhealthapp.com` | `Admin@123456` |

### User Accounts
**Password for all users:** `User@123456`

| Name | Email |
|------|-------|
| John Doe | `user@example.com` |
| Sarah Johnson | `sarah@example.com` |
| Michael Chen | `michael@example.com` |
| Emily Watson | `emily@example.com` |
| David Kim | `david@example.com` |
| Amanda Rodriguez | `amanda@example.com` |
| James Wilson | `james@example.com` |
| Lisa Thompson | `lisa@example.com` |
| Robert Martinez | `robert@example.com` |
| Jennifer Lee | `jennifer@example.com` |
| Christopher Brown | `chris@example.com` |
| Maria Garcia | `maria@example.com` |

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
