# 🅿️ Smart Parking System

[![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)](https://expressjs.com/)
[![OpenCV](https://img.shields.io/badge/OpenCV-27338e?style=for-the-badge&logo=OpenCV&logoColor=white)](https://opencv.org/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

A **full-stack, location-aware smart parking management system** that enables parking owners to manage their lots and customers to discover and book available parking spaces in real-time. Features optional **AI-powered computer vision** for automated occupancy detection using OpenCV and YOLO.

---

## 📋 Table of Contents

- [Features](#-features)
- [Problem Statement](#-problem-statement)
- [Solution](#-solution)
- [System Architecture](#️-system-architecture)
- [Technology Stack](#-technology-stack)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#️-configuration)
- [Running the Application](#-running-the-application)
- [Project Structure](#-project-structure)
- [API Documentation](#-api-documentation)
- [Deployment](#-deployment)
- [Security](#-security)
- [Limitations](#️-limitations)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

### For Parking Owners
- 🏢 **Parking Lot Management**: Register and manage multiple parking lots
- 📍 **Interactive Map Integration**: Pin exact parking locations using Leaflet maps
- 🎨 **Visual Slot Configuration**: Draw and define parking slots on reference images
- 📷 **AI-Powered Detection**: Optional OpenCV + YOLO-based automated occupancy detection
- 📊 **Real-time Dashboard**: Monitor bookings, revenue, and slot availability
- 💰 **Dynamic Pricing**: Set custom hourly rates per parking lot
- 🔄 **Manual Override**: Toggle between automated and manual slot management

### For Customers
- 🔍 **Location-Based Search**: Find nearest available parking using geolocation
- 🗺️ **Interactive Maps**: View parking locations on an interactive map
- 📱 **Real-time Availability**: See live slot availability before booking
- 🎫 **Instant Booking**: Reserve parking slots with confirmation
- 🧭 **Navigation Integration**: Direct Google Maps navigation to booked parking
- 📧 **Email Notifications**: Booking confirmations and updates
- 🔐 **Secure Authentication**: JWT-based user authentication

### Technical Features
- 🤖 **Computer Vision**: Classical OpenCV + YOLO object detection for slot occupancy
- 🔄 **Real-time Updates**: Automated polling for live slot status
- 🛡️ **Security**: JWT authentication, bcrypt password hashing, protected routes
- 📱 **Responsive Design**: Mobile-friendly interface with Tailwind CSS
- 🌐 **RESTful API**: Well-structured backend API with Express.js
- 🗄️ **Database**: MongoDB for scalable data storage
- ⚡ **Concurrent Services**: Simultaneous frontend, backend, and CV service execution

---

## 🎯 Problem Statement

Urban parking faces critical inefficiencies:

- ❌ **No Real-time Availability**: Drivers waste time searching for parking
- ❌ **Underutilized Spaces**: Private parking lots remain unused
- ❌ **Time & Fuel Waste**: Inefficient parking search increases emissions
- ❌ **High Hardware Costs**: Sensor-based solutions are expensive to deploy
- ❌ **Static Listings**: Traditional systems don't reflect live occupancy

Most existing systems rely on either static listings or expensive sensor infrastructure, limiting widespread adoption.

---

## 💡 Solution

Our Smart Parking System addresses these challenges through:

✅ **Role-Based Access Control**: Separate interfaces for owners and customers  
✅ **Location-Based Discovery**: Geolocation-powered nearest parking search  
✅ **Dual-Mode Management**: Choose between manual or AI-automated detection  
✅ **Unified Availability System**: Single source of truth for slot status  
✅ **Secure Operations**: JWT authentication and encrypted data storage  
✅ **Cost-Effective CV**: Classical OpenCV techniques instead of expensive sensors  
✅ **Scalable Architecture**: Cloud-ready with MongoDB Atlas support

---

## 🏗️ System Architecture

### Actors
- **Parking Owner**: Manages lots, pricing, and slot configuration
- **Parking Customer**: Searches, books, and navigates to parking
- **Camera System** (Optional): Provides automated occupancy detection

### Core Components

| Component | Technology | Port | Description |
|-----------|-----------|------|-------------|
| **Frontend** | React + Vite + Tailwind CSS | 5173 | Responsive SPA with role-based dashboards |
| **Backend** | Node.js + Express.js | 5000 | RESTful API with JWT authentication |
| **Database** | MongoDB (Atlas/Local) | 27017 | User, lot, and booking data storage |
| **CV Service** | Python + Flask + OpenCV + YOLO | 5001 | Real-time parking occupancy detection |

### Data Flow

```mermaid
graph LR
    Owner[Parking Owner] -->|Register Lot| Backend[Node.js Backend]
    Camera[Camera Feed] -->|Video Frames| CV[OpenCV + YOLO Service]
    CV -->|Slot Status| Backend
    Backend -->|Store Data| DB[(MongoDB)]
    Backend -->|Availability| Customer[Customer]
    Customer -->|Book Slot| Backend
    Backend -->|Confirmation| Customer
```

---

## 💻 Technology Stack

### Frontend
- **React 18** - UI library
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first styling
- **React Router** - Client-side routing
- **Leaflet** - Interactive maps
- **Axios** - HTTP client
- **Framer Motion** - Animations
- **Lucide React** - Icon library

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB + Mongoose** - Database and ODM
- **JWT** - Authentication tokens
- **bcryptjs** - Password hashing
- **Nodemailer** - Email notifications
- **Socket.io** - Real-time communication
- **Express Validator** - Input validation

### Computer Vision
- **Python 3.8+** - Programming language
- **Flask** - Lightweight web framework
- **OpenCV** - Image processing
- **Ultralytics YOLO** - Object detection
- **PyTorch** - Deep learning framework
- **NumPy** - Numerical computing

---

## 📦 Prerequisites

Before installation, ensure you have:

- **Node.js** (v16 or higher) - [Download](https://nodejs.org/)
- **npm** (v8 or higher) - Comes with Node.js
- **Python** (v3.8 or higher) - [Download](https://www.python.org/)
- **pip** - Python package manager
- **MongoDB** - [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) (recommended) or local installation
- **Git** - [Download](https://git-scm.com/)

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Apurvasharma1001/Smart-Parking-System.git
cd Smart-Parking-System
```

### 2. Install All Dependencies

#### Option A: Install Everything at Once (Recommended)

```bash
npm run install-all
```

#### Option B: Manual Installation

**Root dependencies:**
```bash
npm install
```

**Backend dependencies:**
```bash
cd server
npm install
cd ..
```

**Frontend dependencies:**
```bash
cd client
npm install
cd ..
```

**Python dependencies (OpenCV Service):**
```bash
cd server/opencv_service
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt
cd ../..
```

---

## ⚙️ Configuration

### 1. Backend Environment Variables

Create a `.env` file in the `server` directory:

```bash
cd server
cp .env.example .env
```

Edit `server/.env` with your configuration:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# MongoDB Connection
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/parkit?retryWrites=true&w=majority

# Security (Generate a strong secret key)
JWT_SECRET=your_super_secret_jwt_key_at_least_32_characters_long

# Frontend URL for CORS
CLIENT_URL=http://localhost:5173

# OpenCV Service URL
OPENCV_SERVICE_URL=http://localhost:5001
```

### 2. MongoDB Setup

#### Option A: MongoDB Atlas (Recommended for Production)

1. Create a free account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Add a database user
4. Whitelist your IP address (or use `0.0.0.0/0` for development)
5. Get your connection string and update `MONGODB_URI` in `.env`

#### Option B: Local MongoDB

1. Install MongoDB locally
2. Start MongoDB service
3. Use connection string: `mongodb://localhost:27017/parkit`

### 3. Email Configuration (Optional)

For password reset functionality, configure Nodemailer in `server/.env`:

```env
EMAIL_HOST=smtp.ethereal.email
EMAIL_PORT=587
EMAIL_USER=your_email@ethereal.email
EMAIL_PASS=your_password
```

---

## 🏃 Running the Application

### Option 1: Start All Services (Recommended)

**Windows:**
```bash
start-all.bat
```

**Cross-platform:**
```bash
npm run dev:all
```

This starts:
- ✅ Backend API (http://localhost:5000)
- ✅ Frontend App (http://localhost:5173)
- ✅ OpenCV Service (http://localhost:5001)

### Option 2: Start Services Individually

**Terminal 1 - Backend:**
```bash
npm run server
```

**Terminal 2 - Frontend:**
```bash
npm run client
```

**Terminal 3 - OpenCV Service:**
```bash
npm run opencv
```

### Access the Application

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:5000
- **OpenCV Service**: http://localhost:5001

---

## 📁 Project Structure

```
Smart-Parking-System/
├── client/                      # React frontend
│   ├── src/
│   │   ├── components/         # Reusable UI components
│   │   ├── pages/              # Page components (Dashboard, Login, etc.)
│   │   ├── services/           # API service layer
│   │   ├── App.jsx             # Main app component
│   │   └── main.jsx            # Entry point
│   ├── public/                 # Static assets
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
│
├── server/                      # Node.js backend
│   ├── config/                 # Configuration files
│   │   └── db.js               # MongoDB connection
│   ├── controllers/            # Route controllers
│   │   ├── authController.js   # Authentication logic
│   │   ├── bookingController.js
│   │   ├── lotController.js
│   │   └── userController.js
│   ├── models/                 # Mongoose schemas
│   │   ├── User.js
│   │   ├── ParkingLot.js
│   │   ├── Booking.js
│   │   └── Slot.js
│   ├── routes/                 # API routes
│   │   ├── auth.js
│   │   ├── bookings.js
│   │   ├── lots.js
│   │   └── users.js
│   ├── middleware/             # Custom middleware
│   │   └── auth.js             # JWT verification
│   ├── services/               # Business logic
│   │   ├── availabilityService.js
│   │   ├── emailService.js
│   │   └── opencvService.js
│   ├── opencv_service/         # Python CV module
│   │   ├── service.py          # Flask API
│   │   ├── occupancy_detector.py
│   │   ├── yolo_detector.py
│   │   ├── requirements.txt
│   │   └── venv/               # Python virtual environment
│   ├── .env.example
│   ├── package.json
│   └── server.js               # Express app entry point
│
├── .gitignore
├── package.json                # Root package.json
├── start-all.bat               # Windows startup script
├── start-services.ps1          # PowerShell startup script
└── README.md
```

---

## 📡 API Documentation

### Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/register` | Register new user | ❌ |
| POST | `/api/auth/login` | User login | ❌ |
| POST | `/api/auth/forgot-password` | Request password reset | ❌ |
| POST | `/api/auth/reset-password/:token` | Reset password | ❌ |
| GET | `/api/auth/me` | Get current user | ✅ |

### Parking Lot Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/lots` | Get all parking lots | ❌ |
| GET | `/api/lots/:id` | Get specific lot | ❌ |
| POST | `/api/lots` | Create new lot | ✅ (Owner) |
| PUT | `/api/lots/:id` | Update lot | ✅ (Owner) |
| DELETE | `/api/lots/:id` | Delete lot | ✅ (Owner) |
| GET | `/api/lots/nearby` | Find nearby lots | ✅ |

### Booking Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/bookings` | Get user bookings | ✅ |
| POST | `/api/bookings` | Create booking | ✅ (Customer) |
| PUT | `/api/bookings/:id` | Update booking | ✅ |
| DELETE | `/api/bookings/:id` | Cancel booking | ✅ |

### OpenCV Service Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/detect` | Process parking lot image |
| POST | `/update-slots` | Update slot definitions |
| GET | `/health` | Service health check |

---

## 🌐 Deployment

### Frontend Deployment (Vercel)

1. **Prepare Frontend:**
   ```bash
   cd client
   npm run build
   ```

2. **Deploy to Vercel:**
   ```bash
   npm i -g vercel
   vercel --prod
   ```

3. **Environment Variables:**
   - Set `VITE_API_URL` to your backend URL

### Backend Deployment (Render)

1. **Create `render.yaml`:**
   ```yaml
   services:
     - type: web
       name: parkit-backend
       env: node
       buildCommand: cd server && npm install
       startCommand: cd server && npm start
   ```

2. **Environment Variables on Render:**
   - Add all variables from `server/.env`
   - Update `CLIENT_URL` to your Vercel URL

### Database (MongoDB Atlas)

- Already cloud-hosted
- Update connection string in backend `.env`

### OpenCV Service (Local/Edge Device)

> ⚠️ **Note**: The OpenCV service is designed to run locally or on edge devices (e.g., Raspberry Pi) due to heavy dependencies. It's not recommended for cloud deployment.

For edge deployment:
```bash
cd server/opencv_service
python service.py
```

Use **ngrok** to expose local service:
```bash
ngrok http 5001
```
Update `OPENCV_SERVICE_URL` in backend `.env` with ngrok URL.

---

## 🔒 Security

### Implemented Security Measures

- ✅ **JWT Authentication**: Secure token-based auth with expiration
- ✅ **Password Hashing**: bcrypt with salt rounds
- ✅ **Protected Routes**: Middleware-based authorization
- ✅ **Input Validation**: Express-validator for request validation
- ✅ **CORS Configuration**: Restricted cross-origin requests
- ✅ **Environment Variables**: Sensitive data in `.env` files
- ✅ **MongoDB Injection Prevention**: Mongoose sanitization
- ✅ **Rate Limiting**: (Recommended for production)

### Security Best Practices

1. **Never commit `.env` files** to version control
2. **Use strong JWT secrets** (minimum 32 characters)
3. **Enable HTTPS** in production
4. **Implement rate limiting** for API endpoints
5. **Regular dependency updates** (`npm audit fix`)
6. **Database backups** (MongoDB Atlas automated backups)

---

## ⚠️ Limitations

### Current Limitations

- 🔧 **Initial Setup**: Manual slot definition required for camera mode
- 📷 **Camera Dependency**: Detection accuracy varies with lighting and angle
- 🌐 **Network Requirement**: Real-time updates need stable connectivity
- 💻 **OpenCV Deployment**: CV service requires local/edge deployment
- 📱 **Mobile App**: Currently web-only (PWA planned)

### Known Issues

- YOLO model download required on first run (~50MB)
- OpenCV service may require GPU for large-scale deployments
- Map API rate limits apply for high-traffic scenarios

---

## 🚀 Future Enhancements

See [README_ROUND2.md](README_ROUND2.md) for detailed roadmap:

- 📱 **Mobile Native App**: PWA/React Native wrapper
- 🗺️ **Advanced Navigation**: Deep linking to Google Maps/Waze
- ⚡ **Edge Computing**: Raspberry Pi deployment guide
- 🔄 **WebSocket Updates**: Real-time slot status via Socket.io
- 📊 **Analytics Dashboard**: Owner revenue and usage insights
- 🎨 **Enhanced Slot Editor**: Rotation and scaling tools
- 🔔 **Push Notifications**: Booking reminders and alerts
- 💳 **Payment Integration**: Stripe/Razorpay for online payments

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. **Commit your changes**
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/AmazingFeature
   ```
5. **Open a Pull Request**

### Contribution Guidelines

- Follow existing code style and conventions
- Write meaningful commit messages
- Add comments for complex logic
- Update documentation for new features
- Test thoroughly before submitting PR

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Apurva Sharma**

- GitHub: [@Apurvasharma1001](https://github.com/Apurvasharma1001)
- Repository: [Smart-Parking-System](https://github.com/Apurvasharma1001/Smart-Parking-System)

---

## 🙏 Acknowledgments

- OpenCV community for computer vision libraries
- Ultralytics for YOLO implementation
- MongoDB Atlas for database hosting
- Leaflet for mapping capabilities
- React and Node.js communities

---

## 📞 Support

If you encounter any issues or have questions:

1. Check existing [Issues](https://github.com/Apurvasharma1001/Smart-Parking-System/issues)
2. Create a new issue with detailed description
3. Include error logs and screenshots if applicable

---

<div align="center">

**⭐ Star this repository if you find it helpful!**

Made with ❤️ by Apurva Sharma

</div>