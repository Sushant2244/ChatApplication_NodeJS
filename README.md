# 🗨️ Realtime Chat Application (Node.js + Socket.io)

This is a **Realtime Chat Application** built using **Node.js**, **Socket.io**, HTML, CSS, and JavaScript. It allows multiple users to join a chat room and send messages in real time using WebSocket connections.

## 🔧 Tech Stack

- **Frontend:** HTML, CSS, JavaScript  
- **Backend:** Node.js  
- **WebSocket Library:** Socket.io  

## 🚀 Features

- Real-time bi-directional communication
- Live broadcast of messages to all connected users
- Simple and responsive user interface

## 📁 Project Structure

project-folder/
├── public/
│ ├── style.css
│ ├── client.js
│ └── wassup.png
├── views/
│ └── index.html
├── server.js
└── package.json


## 🛠️ Installation & Usage

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Sushant2244/ChatApplication_NodeJS.git
cd realtime-chat-app
```

### 2️⃣ Install dependencies

```bash
npm install
```

### 3️⃣ Start the server

```bash
npm run dev
```

### 4️⃣ Open the app

```bash
http://localhost:3000
```

## ⚙️ How It Works
- Users connect to the server via WebSockets using Socket.io.
- When a message is sent, the server receives it and emits it to all connected clients.
- Each client listens for incoming messages and displays them instantly.