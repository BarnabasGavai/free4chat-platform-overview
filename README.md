# Free4Chat

## Real-Time Social Communication Platform

Free4Chat is a real-time communication platform designed to help people connect instantly through topic-based public rooms and private conversations. The platform focuses on simplicity, privacy, and real-time interaction while allowing users to explore communities based on shared interests.

**Live Platform:**  
https://free4chat.online

---

## Core Features

### Private Instant Rooms

• Create temporary private rooms without signup  
• Share link to start chatting instantly  
• No message persistence for privacy  
• Real-time one-to-one communication  

### Public Discussion Rooms

• Topic-based public communities  
• Real-time group messaging  
• Room creation by authenticated users  
• YouTube watch-together functionality  

### Authentication System

• Google OAuth login  
• Optional password setup  
• Secure token-based authentication  
• User profile management  

### Social Features

• Friend request system  
• Direct messaging between friends  
• Friend presence tracking  
• Ability to join rooms where friends are active  

### User Dashboard

• Room discovery  
• Notifications  
• Profile editing  
• Friends management  
• Activity overview  

---

## Architecture Overview

### Frontend

Built using **Next.js (React framework)** for UI rendering, routing, and client-side interactions.

### Backend

Built using **Node.js and Express** handling REST APIs, authentication logic, and application workflows.

### Database

**MongoDB** used for storing users, rooms, friendships, and message data.

### Real-time Communication

WebSocket-based communication used for live messaging and presence tracking.

### Authentication

Google OAuth and JWT based session handling.

---

## System Flow

User visits platform  
→ Authentication  
→ Dashboard access  
→ Join or create room  
→ WebSocket connection established  
→ Real-time messaging  

---

## Engineering Challenges Solved

Some technical challenges addressed while building the platform:

• Designing real-time messaging architecture  
• Structuring authentication flows  
• Managing user presence tracking  
• Designing backend APIs for social features  
• Implementing privacy-focused temporary chat rooms  

---

## Technology Stack

### Frontend
- Next.js
- React
- TailwindCSS

### Backend
- Node.js
- Express.js

### Database
- MongoDB

### Real-time Communication
- WebSockets (Socket.io)

### Authentication
- Google OAuth
- JWT

---

## Design Decisions

Important architectural decisions made:

• Allow instant private communication without signup  
• Separate public community interaction and private communication  
• Keep private rooms temporary for privacy  
• Use Google authentication for simple onboarding  
• Use WebSockets for real-time interaction  

---

## Possible Future Improvements

Potential enhancements include:

• Improved moderation tools  
• Mobile application version  
• Performance optimizations  
• Enhanced notification system  
• Advanced room discovery features  

---

## Notes

The full source code is private.  
This repository documents the architecture, features, and design decisions of the platform.

---

## Author

**Barnabas Gavai**

GitHub:  
https://github.com/BarnabasGavai  

LinkedIn:  
https://in.linkedin.com/in/barnabas-gavai01

---
