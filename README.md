# SkillSwap – Learn Locally, Grow Together

SkillSwap is a Local Skill Exchange Platform where users can exchange skills without money. Built with React, Node.js, Express, and MongoDB.

## Features
- **User Authentication**: JWT-based secure login and registration.
- **Skill Listings**: Post skills you want to teach or learn.
- **Local Matching**: Find users in your same city.
- **Exchange Requests**: Send, accept, or reject skill swap requests.
- **Chat System**: Message users after a request is accepted.
- **Ratings & Feedback**: Rate other users after completing a swap.
- **Admin Dashboard**: Manage users, view platform stats.

## Tech Stack
- **Frontend**: React, React Router, Axios, Lucide-react, Vanilla CSS.
- **Backend**: Node.js, Express.js, MongoDB + Mongoose.
- **Security**: JWT, Bcryptjs.

## Prerequisites
- Node.js (v16+)
- MongoDB (Running locally or MongoDB Atlas URI)

## Setup Instructions

### 1. Clone & Install Dependencies
```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 2. Configure Environment
Create a `.env` file in the `backend` folder:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/skillswap
JWT_SECRET=your_secret_key
```

### 3. Seed Database (Optional)
To populate the database with sample users and skills:
```bash
cd backend
npm run seed
```

### 4. Run the Application
Open two terminals:

**Terminal 1: Backend**
```bash
cd backend
npm run dev
```

**Terminal 2: Frontend**
```bash
cd frontend
npm run dev
```

## Default Admin Credentials (after seeding)
- **Email**: `admin@skillswap.com`
- **Password**: `password123`

## Future Improvements
- Notification system (Email/In-app).
- Image uploads for profile and skills.
- Real-time chat using Socket.io.
- More granular availability scheduling.
