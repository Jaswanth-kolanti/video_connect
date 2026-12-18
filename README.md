<div align="center">

# ConnectSpace

### Real-Time Video Conferencing Platform

**A production-inspired MERN application built with WebRTC and Socket.IO for secure, real-time video communication.**

Host meetings, manage participants through a waiting room, share screens, exchange live reactions, chat in real time, and record calls directly from the browser.

<br/>

<img src="https://img.shields.io/badge/Frontend-React_18-61DAFB?style=for-the-badge&logo=react&logoColor=white" />
<img src="https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white" />
<img src="https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />

<br/><br/>

<img src="https://img.shields.io/badge/Real--Time-WebRTC_%2B_Socket.IO-black?style=flat-square" />
<img src="https://img.shields.io/badge/Authentication-JWT_%2B_bcrypt-blue?style=flat-square" />
<img src="https://img.shields.io/badge/Testing-Jest_%2B_Supertest-success?style=flat-square" />
<img src="https://img.shields.io/badge/Deployment-Vercel_%2B_Render-purple?style=flat-square" />

</div>

---

## 🚀 Project Overview

**ConnectSpace** is a full-stack real-time video conferencing platform designed to replicate core collaboration features found in modern applications such as Zoom and Google Meet.

The project focuses on solving the engineering challenges behind real-time communication:

* Peer-to-peer video streaming using **WebRTC**
* Real-time signaling and collaboration using **Socket.IO**
* Secure authentication and protected application routes
* Host-controlled participant admission
* Dynamic screen-sharing layouts
* Synchronization of participant state across connected clients
* Persistent meeting history using MongoDB

Unlike a basic CRUD application, ConnectSpace combines **frontend development, backend APIs, authentication, real-time event systems, WebRTC networking, and deployment infrastructure** into one application.

---

# ✨ Key Features

### 🎥 Real-Time Video Meetings

Create or join meetings instantly using a unique meeting link.

* Peer-to-peer video communication
* Real-time participant synchronization
* Camera and microphone controls
* Dynamic participant grid

---

### 🚪 Meeting Lobby

Participants enter a pre-meeting lobby before joining.

* Camera preview
* Microphone preview
* Device readiness check
* Join meeting flow

---

### 🧑‍🤝‍🧑 Host-Controlled Waiting Room

Hosts control who enters the meeting.

* Participants request admission
* Host can approve participants
* Host can deny participants
* Real-time waiting list updates

This prevents unauthorized users from immediately entering active meetings.

---

### 🖥️ Zoom-Style Screen Sharing

When a participant starts sharing their screen:

* The shared screen becomes the primary stage
* Other participants move to a thumbnail layout
* Screen-sharing state synchronizes across clients
* Recursive screen previews are prevented

---

### 💬 Real-Time Chat

Participants can communicate without interrupting the video call.

* Instant message delivery
* Socket.IO-powered communication
* Sender identification
* In-call messaging

---

### 😀 Live Reactions

Participants can send emoji reactions during meetings.

* Real-time reaction events
* Sender-specific animations
* Temporary floating reaction display

---

### 📹 Call Recording

Meetings can be recorded directly from the browser.

* Local recording
* Browser MediaRecorder API
* No server-side video storage required

---

### 🔗 Easy Meeting Invitations

Invite participants using:

* Shareable meeting links
* One-click copy
* QR code invitations

---

### 📜 Meeting History

Authenticated users can manage their previous meetings.

* View past meetings
* Rejoin meetings quickly
* Avoid repeatedly entering meeting details
* Clear meeting history

---

### 🔐 Authentication & Security

Security features include:

* JWT-based authentication
* bcrypt password hashing
* Protected routes
* Token expiration handling
* Automatic logout
* CORS origin allowlisting
* API rate limiting

---

# 🧠 System Architecture

```text
                         ┌──────────────────┐
                         │   React Client   │
                         │                  │
                         │ Video • Chat     │
                         │ Screen Sharing   │
                         └────────┬─────────┘
                                  │
                    REST API      │      Socket Events
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │ Node.js + Express       │
                    │                         │
                    │ REST APIs               │
                    │ Authentication          │
                    │ Socket.IO Signaling     │
                    └───────────┬─────────────┘
                                │
                    ┌───────────┴───────────┐
                    ▼                       ▼
             ┌─────────────┐        ┌─────────────┐
             │ MongoDB     │        │ WebRTC P2P  │
             │             │        │ Media Flow  │
             │ Users       │        │             │
             │ Meetings    │        │ Peer ↔ Peer │
             └─────────────┘        └─────────────┘
```

---

# ⚡ WebRTC Architecture

ConnectSpace uses **WebRTC for peer-to-peer media streaming**.

The backend does **not process video streams**.

Instead:

```text
                 SIGNALING

Peer A ───────────────► Socket.IO Server ───────────────► Peer B
       ◄─────────────── Offer / Answer / ICE ────────────────


                   MEDIA STREAM

Peer A ═══════════════════════════════════════════════════ Peer B
                       Direct P2P Connection
```

### How it works

1. A user joins a meeting.
2. Socket.IO identifies participants in the room.
3. WebRTC peers exchange SDP offers and answers.
4. ICE candidates are exchanged through the signaling server.
5. Once the connection is established, media streams directly between peers.

### Architecture Decision

The application uses a **mesh topology**.

Each participant connects directly with every other participant.

```text
        A
       / \
      B───C
       \ /
        D
```

### Trade-off

Mesh connections grow approximately as **O(n²)**.

Therefore, ConnectSpace limits meetings to **8 participants**.

For larger-scale production systems, the architecture should move to an **SFU (Selective Forwarding Unit)** using technologies such as:

* mediasoup
* LiveKit

---

# 🛠️ Tech Stack

| Layer                       | Technology                          |
| --------------------------- | ----------------------------------- |
| **Frontend**                | React 18, Material UI, React Router |
| **Backend**                 | Node.js, Express.js                 |
| **Database**                | MongoDB, Mongoose                   |
| **Real-Time Communication** | Socket.IO                           |
| **Video Streaming**         | WebRTC                              |
| **Authentication**          | JWT, bcrypt                         |
| **Testing**                 | Jest, Supertest                     |
| **Testing Database**        | mongodb-memory-server               |
| **Deployment**              | Vercel, Render                      |
| **Cloud Database**          | MongoDB Atlas                       |

---

# 📂 Project Structure

```text
ConnectSpace/
│
├── backend/
│   └── src/
│       ├── app.js
│       ├── server.js
│       │
│       ├── controllers/
│       │   ├── socketManager.js
│       │   └── user.controller.js
│       │
│       ├── models/
│       │   ├── user.model.js
│       │   └── meeting.model.js
│       │
│       ├── routes/
│       │   └── users.routes.js
│       │
│       ├── middleware/
│       │   └── authMiddleware.js
│       │
│       └── __tests__/
│           └── auth.test.js
│
└── frontend/
    └── src/
        ├── pages/
        │   ├── VideoMeet.jsx
        │   ├── landing.jsx
        │   ├── authentication.jsx
        │   ├── home.jsx
        │   └── history.jsx
        │
        ├── contexts/
        │   └── AuthContext.jsx
        │
        ├── styles/
        │   └── videoComponent.module.css
        │
        ├── environment.js
        ├── App.js
        └── App.css
```

---

# 🔐 Security Considerations

ConnectSpace implements several security measures:

### Authentication

* Passwords are hashed using **bcrypt**
* Authentication uses **JWT tokens**
* Protected routes verify tokens before granting access
* Expired tokens trigger logout behavior

### API Protection

* Rate limiting reduces abusive requests
* CORS uses an explicit origin allowlist
* Wildcard origins are avoided

### Environment Security

Sensitive credentials are stored in environment variables:

```env
MONGO_URI=
JWT_SECRET=
FRONTEND_URL=
```

**No production credentials should ever be committed to the repository.**

---

# 🧪 Testing

The backend includes automated tests using:

* Jest
* Supertest
* mongodb-memory-server

Test coverage focuses on core authentication and API behavior, including:

* User registration
* User login
* Authentication validation
* Meeting history functionality

Run tests:

```bash
cd backend
npm test
```

---

# ⚙️ Local Installation

## 1. Clone the repository

```bash
git clone https://github.com/Jaswanth-kolanti/video_connect.git
cd ConnectSpace
```

## 2. Install dependencies

### Backend

```bash
cd backend
npm install
```

### Frontend

```bash
cd ../frontend
npm install
```

---

## 3. Configure environment variables

### Backend

Create:

```text
backend/.env
```

```env
PORT=8000
FRONTEND_URL=http://localhost:3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_random_secret
```

### Frontend

Create:

```text
frontend/.env
```

```env
REACT_APP_SERVER_URL=http://localhost:8000
```

---

## 4. Run the application

### Terminal 1 — Backend

```bash
cd backend
npm run dev
```

Backend:

```text
http://localhost:8000
```

### Terminal 2 — Frontend

```bash
cd frontend
npm start
```

Frontend:

```text
http://localhost:3000
```

---

# 🌐 Deployment Architecture

```text
                    ┌───────────────┐
                    │    Vercel     │
                    │ React Frontend│
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │    Render     │
                    │ Node Backend  │
                    │ + Socket.IO   │
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ MongoDB Atlas │
                    │   Database    │
                    └───────────────┘
```

---

# 🔮 Future Improvements

### 📡 SFU-Based Video Architecture

Replace mesh networking with an SFU architecture using:

* mediasoup
* LiveKit

This would support significantly larger meetings.

---

### 🖥️ Camera + Screen Sharing Simultaneously

Currently, screen sharing replaces the camera track.

A future implementation could:

* Send multiple video tracks
* Keep the presenter's camera visible
* Support picture-in-picture layouts

---

### ⚡ Horizontal Scaling

The current real-time state is maintained in memory.

Future improvements:

* Redis adapter for Socket.IO
* Multiple backend instances
* Shared real-time state
* Load balancing

---

### 🔐 Advanced Authentication

* Refresh-token rotation
* Two-factor authentication
* Signed meeting invitations
* Expiring invite links

---

# 🎯 Engineering Challenges Solved

This project required solving several non-trivial engineering problems:

* Establishing WebRTC peer connections through Socket.IO signaling
* Managing participant admission through a waiting room
* Synchronizing camera state across multiple clients
* Managing dynamic screen-sharing layouts
* Preventing recursive screen-sharing previews
* Handling real-time participant join and leave events
* Limiting mesh topology to a practical participant capacity
* Separating Express application logic from server bootstrap for testability
* Implementing secure authentication and protected routes
* Deploying frontend, backend, and database as independent services

---

# 📌 Resume Description

**ConnectSpace | MERN, WebRTC, Socket.IO**

Built a real-time video conferencing platform using **React, Node.js, WebRTC, and Socket.IO**, implementing peer-to-peer video communication, host-controlled waiting rooms, screen sharing, live chat, reactions, JWT authentication, meeting history, and automated backend testing.

## 👤 Author

Jaswanth Kolanti

---

<div align="center">

### ⭐ If you found this project useful, consider starring the repository.

**Built to explore real-time systems, WebRTC networking, and full-stack software engineering.**

</div>
