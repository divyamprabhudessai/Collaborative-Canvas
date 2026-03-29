````markdown
# Real-Time Collaborative Drawing Canvas 🎨

A modern, fast, and visually stunning real-time collaborative whiteboard where multiple users can draw together with live synchronization, cursor tracking, and advanced undo/redo functionality.

---

## 🚀 Live Demo

🔗 https://collaborative-canvas-y4d9.onrender.com  

Try opening it in multiple tabs or devices to experience real-time collaboration.

---

## 🧑‍💻 Author

**Divyam PrabhuDessai**  
- GitHub: https://github.com/divyamprabhudessai  
- Project Repo: https://github.com/divyamprabhudessai/Collaborative-Canvas  

---

## 📌 Table of Contents

- Features  
- Screenshots  
- Quick Start  
- Project Structure  
- How It Works  
- API Reference  
- Deployment  
- Troubleshooting  
- Contributing  
- License  

---

## ✨ Features

### 🎨 Drawing Tools
- Brush with smooth freehand drawing  
- Eraser tool  
- Line, Rectangle, and Circle tools  
- Color picker with live preview  
- Adjustable brush size (1px – 50px)  

### ⚡ Real-Time Collaboration
- Multi-user live drawing synchronization  
- Live cursor tracking with usernames  
- Join/leave notifications  
- Room-based collaboration with unique IDs  
- Instant canvas sync for new users  

### ↩️ Advanced Undo & Redo
- Per-user undo/redo system  
- Server-side history management  
- Atomic stroke operations  
- Full canvas re-rendering for consistency  

### 🎯 User Experience
- Modern glassmorphism UI  
- Responsive design (mobile + desktop)  
- Touch support  
- Fullscreen drawing mode  
- Export canvas as PNG  

### 🔐 Room Management
- Create and join private rooms  
- Custom room names and capacity  
- Real-time user count  
- Automatic room cleanup  

---

## 📸 Screenshots

### 🏠 Landing Page
Modern UI with gradient background and glassmorphism design.

### 🎨 Canvas Interface
Feature-rich drawing board with intuitive sidebar tools.

### 👥 Live Collaboration
Multiple users drawing together in real-time with cursor tracking.

---

## 🛠️ Quick Start (Local Setup)

### Prerequisites
- Node.js (v14 or higher)  
- npm or yarn  

### 1. Clone Repository
```bash
git clone https://github.com/divyamprabhudessai/Collaborative-Canvas
cd Collaborative-Canvas
````

### 2. Install Dependencies

```bash
npm install
```

### 3. Run Server

```bash
npm start
```

### 4. Open Browser

```
http://localhost:3000
```

---

## 📁 Project Structure

```
Collaborative-Canvas/
│
├── client/
│   ├── index.html
│   ├── canvas.html
│   ├── style.css
│   ├── canvas-style.css
│   ├── main.js
│   ├── canvas.js
│   └── websocket.js
│
├── server/
│   └── server.js
│
├── package.json
└── README.md
```

---

## 🔧 How It Works

### 🖌️ Drawing Synchronization

1. User draws locally
2. Stroke data sent via WebSockets
3. Server broadcasts to all users
4. Clients render the same stroke

### Stroke Object

```javascript
{
  fromX, fromY,
  toX, toY,
  color,
  width,
  tool,
  strokeId,
  userId
}
```

---

### ↩️ Undo/Redo System

* Each stroke has a unique ID
* Server maintains history
* Undo removes last user stroke
* Full canvas is re-rendered for all users

---

### 👆 Cursor Tracking

* Mouse/touch positions sent continuously
* Server broadcasts positions
* Users see labeled cursors in real time

---

### 🏠 Room System

* 12-character room IDs
* Stores users, history, and metadata
* Auto-deletes when empty

---

## 📡 API Reference

### Client → Server

| Event        | Description         |
| ------------ | ------------------- |
| join-room    | Join/create room    |
| draw         | Send drawing stroke |
| draw-line    | Send shape          |
| cursor-move  | Update cursor       |
| undo         | Undo stroke         |
| redo         | Redo stroke         |
| clear-canvas | Clear board         |

### Server → Client

| Event               | Description     |
| ------------------- | --------------- |
| users-list          | Active users    |
| user-joined         | New user        |
| user-left           | User exit       |
| draw                | Remote drawing  |
| cursor-move         | Cursor updates  |
| drawing-history     | Initial state   |
| full-history-update | After undo/redo |
| room-error          | Errors          |

---

## 🌐 Deployment (Render)

1. Push code to GitHub
2. Go to Render Dashboard
3. Create new Web Service
4. Configure:

| Field         | Value       |
| ------------- | ----------- |
| Environment   | Node        |
| Build Command | npm install |
| Start Command | npm start   |

---

## 🐛 Troubleshooting

### Connection Issues

* Ensure server is running
* Check WebSocket errors
* Try different browser

### Undo Not Working

* Works only for your strokes
* Requires active connection

### Lag Issues

* Reduce brush size
* Check internet connection
* Free-tier server limits

---

## 🤝 Contributing

Contributions are welcome.

1. Fork repo
2. Create branch
3. Commit changes
4. Push and open PR

---

## 📝 License

MIT License

Copyright (c) 2026 **Divyam PrabhuDessai**

---

## 🙏 Acknowledgments

* Built using **Socket.IO** for real-time communication
* Inspired by tools like Figma and Miro
* Designed with modern UI/UX principles

---

## ⭐ Support

If you found this useful, consider starring the repository ⭐

---

Made with ❤️ by **Divyam PrabhuDessai**

```
```
