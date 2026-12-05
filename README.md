# 💬 Chat Room Application — Backend

Backend server for a **real-time Chat Room Application** built on the **MERN stack** (MongoDB, Express.js, React.js, Node.js). This repository contains the **Node.js + Express REST API** and **MongoDB (Mongoose)** data layer that power the chat rooms.

---

## 🚀 Features

- 🌐 RESTful API built with Express.js
- 🗄️ Persistent message storage with MongoDB via Mongoose
- 🧩 Modular route structure (`/api/chats`)
- 🔧 Environment-based configuration with `dotenv`
- ⚡ Live-reload development workflow using `nodemon`

---

## 🛠️ Tech Stack

**Runtime & Framework**
- Node.js
- Express.js (v5)

**Database**
- MongoDB
- Mongoose (ODM)

**Tooling**
- dotenv
- nodemon

---

## 📂 Project Structure

```
backend/
│
├── routes/          # Express route handlers (e.g. Chats)
├── models/          # Mongoose schemas
├── index.js         # App entry point — server + DB connection
├── .env             # Environment variables (not committed)
├── package.json
└── package-lock.json
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/hardeepvk18-cloud/chat-room-application.git
cd chat-room-application
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory:

```env
MONGO_URL=your_mongodb_connection_string
PORT=5000
```

### 4. Run the server

```bash
npm start
```

The API will be available at `http://localhost:5000`.

---

## 📡 API

| Method | Endpoint      | Description            |
| ------ | ------------- | ---------------------- |
| *      | `/api/chats`  | Chat room endpoints    |

> More endpoints will be documented as the API grows.

---

## 🗺️ Roadmap

- [ ] Flesh out chat message CRUD endpoints
- [ ] Add real-time messaging (Socket.IO / WebSockets)
- [ ] Add authentication
- [ ] Connect the React frontend

---

## 👤 Author

**Hardeep Singh**
- GitHub: [@hardeepvk18-cloud](https://github.com/hardeepvk18-cloud)

---

⭐ If you find this project useful, consider giving it a star!
