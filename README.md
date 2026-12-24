# Task Management System
Live Link-https://take-management-system.onrender.com

A simple and efficient Task Management System developed using Node.js, Express.js, and MongoDB. This project provides REST API endpoints to manage tasks and organize daily activities.

## 🚀 Features

- Create and manage tasks
- RESTful API architecture
- MongoDB database integration
- Express.js backend
- JSON request and response handling
- Environment variable configuration
- Cloud deployment using Render

## 🛠️ Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- JavaScript
- GitHub
- Render

## 📂 Project Structure

```text
Task-Management-System/
│
├── config/
│   └── db.js
│
├── controllers/
├── middleware/
├── models/
├── routes/
│
├── server.js
├── package.json
├── .gitignore
└── .env
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to Project Folder

```bash
cd Task-Management-System
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory.

```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
```

### 5. Start the Server

```bash
npm start
```

## 🌐 Live Demo

**Backend Live URL:**

https://take-management-system.onrender.com

**API Health Check:**

https://take-management-system.onrender.com/

### Expected Response

```json
{
  "message": "Task Management API is Running"
}
```

## 📡 API Endpoint

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check API server status |
| Other task routes | `/api/tasks` | Task management APIs |

*Refer to the routes and controllers for the complete task API functionality.*

## ☁️ Deployment

The backend application is deployed on Render and uses MongoDB Atlas for database management.

## 👩‍💻 Author

**Jyothi**

## 📄 License

This project is developed for educational purposes.
