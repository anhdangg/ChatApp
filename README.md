# Mojí - Real-time Chat Platform

## Description

Mojí is a real-time chat platform that allows users to communicate instantly through online messaging.

The project focuses on building a complete chat system with user authentication, conversation management, and real-time message delivery.

## Features

- User authentication system
  - User registration and login
  - Manage user accounts and sessions

- Conversation management
  - Create and manage conversations between users
  - Handle chat history and messages

- Real-time messaging
  - Implemented Socket.io for real-time communication
  - Messages are delivered instantly without requiring page refresh
  - Support real-time online status updates

- RESTful API
  - Built APIs for handling users, conversations, and messages
  - Provides structured communication between frontend and backend

## Technologies Used

### Backend
- RESTful API
- Socket.io
- Real-time server communication

### Frontend
- User interface for chatting
- Real-time message updates

## Project Structure

```
Mojí/
│
├── backend/
│   └── Server-side application
│
├── frontend/
│   └── Client-side application
│
└── README.md
```

## How It Works

1. Users create an account and log in to the platform.
2. The backend authenticates users and manages user sessions.
3. Users can start conversations and send messages.
4. Socket.io maintains a real-time connection between client and server.
5. Messages are instantly delivered to other users without refreshing the page.

## Future Improvements

- Add file and image sharing
- Add group chat functionality
- Improve notification system
- Enhance user profile management
