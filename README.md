# Spotify Backend Clone 🚀

## Overview
A scalable, production-ready backend API mimicking Spotify's core functionality. Built with Node.js, Express.js, MongoDB, and modern authentication patterns.

## ✨ Features
- User authentication & authorization (JWT + bcrypt)
- Music & Album CRUD operations
- File upload/storage integration (ImageKit)
- RESTful API design
- MongoDB with Mongoose ODM
- Error handling & validation middleware

## 🛠 Tech Stack
```
Frontend: None (Backend API only)
Backend: Node.js + Express.js
Database: MongoDB + Mongoose
Auth: JWT + bcryptjs
File Storage: ImageKit
Validation: Express middleware
```
## 📋 API Endpoints

### Authentication
```
POST  /api/auth/register      - Create new user
POST  /api/auth/login         - User login
GET   /api/auth/profile       - Get user profile
```

### Music Management
```
GET    /api/music             - Get all music
GET    /api/music/:id         - Get music by ID
POST   /api/music             - Create new music track
PUT    /api/music/:id         - Update music
DELETE /api/music/:id         - Delete music
```

### Album Management  
```
GET    /api/albums            - Get all albums
POST   /api/albums            - Create album
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- MongoDB (local or Atlas)
- ImageKit account (for file storage)

### Installation
```bash
# Clone the repository
git clone <your-repo-url>
cd spotify-backend

# Install dependencies
npm install

# Create .env file
cp .env.example .env
```

### Environment Variables
```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_URL_ENDPOINT=your_imagekit_url_endpoint
```

### Run Locally
```bash
# Development (with nodemon)
npm run dev

# Production
npm start
```

Server runs on `http://localhost:5000`

## 🏗 Project Structure
```
src/
├── app.js              # Express app setup
├── controllers/        # Business logic
├── middleware/         # Auth, validation middleware
├── models/             # Mongoose schemas
├── routes/             # API routes
└── services/           # External services (storage)
├── server.js           # Entry point
└── package.json
```

## 🤝 Contributing
1. Fork the project
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

## 📄 License
This project is open source and available under the ISC License.
```

