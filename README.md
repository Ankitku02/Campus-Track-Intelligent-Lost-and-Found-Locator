Campus-Track-intelligent-Lost-and-Found-Locator

## ✨ Features

### Core Functionality

- **Lost Item Management**: Submit, track, and manage lost items with detailed metadata
- **Found Item Management**: Report found items and track their status
- **Intelligent Matching**: Fuzzy logic algorithm matches lost and found items based on multiple attributes
- **Advanced Search**: Query items using fuzzy search across name, brand, color, category, and location
- **Item Status Tracking**: Mark items as found/claimed with real-time status updates

### User Experience

- **Role-Based Access**: Separate interfaces for Students and Admins
- **Real-Time Chat**: WebSocket-powered messaging system for communication
- **Responsive UI**: Modern interface built with React, Tailwind CSS, and Bootstrap
- **Theme Support**: Dark/Light mode toggle for personalized experience
- **Image Support**: Upload and display images for lost/found items
- **User Profiles**: Manage personal information and view submission history

### Admin Features

- **Student Management**: View and manage student accounts
- **System Reports**: Access comprehensive lost and found reports
- **Global Oversight**: Monitor all items across the campus

## 🛠 Tech Stack

### Backend

- **Framework**: Spring Boot 3.3.0
- **Language**: Java 17
- **Database**: MySQL 8.0
- **Security**: Spring Security
- **WebSocket**: Spring WebSocket (STOMP) for real-time chat
- **ORM**: Spring Data JPA / Hibernate
- **Matching Algorithm**: Apache Commons Text (Jaro-Winkler Similarity)

### Frontend

- **Framework**: React 19
- **Build Tool**: Vite 7
- **Routing**: React Router 7
- **Styling**: Tailwind CSS 4, Bootstrap 5
- **HTTP Client**: Axios
- **WebSocket Client**: SockJS, STOMP.js
- **Animations**: GSAP 3
- **Icons**: Lucide React, React Icons
  


## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                       Frontend (React)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Components  │  │   Services   │  │   Context    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│         │                  │                  │              │
│         └──────────────────┼──────────────────┘              │
│                            │                                 │
│                    REST API + WebSocket                       │
└────────────────────────────┼─────────────────────────────────┘
                             │
┌────────────────────────────┼─────────────────────────────────┐
│                    Backend (Spring Boot)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Controllers  │  │   Services   │  │     DAO      │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│         │                  │                  │              │
│         │                  │                  │              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │    Beans     │  │ Fuzzy Logic  │  │  WebSocket   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                            │                                 │
│                       Spring Security                        │
└────────────────────────────┼─────────────────────────────────┘
                             │
                    ┌────────┴────────┐
                    │   MySQL 8.0     │
                    └─────────────────┘
```

## 🎯 Usage

### For Students

1. **Sign Up/Login**: Create an account or log in with existing credentials
2. **Report Lost Item**: Submit details including name, category, brand, color, location, and image
3. **Track Lost Items**: Monitor the status of your reported items and view matches
4. **Report Found Item**: Report items you've found on campus
5. **Search Items**: Use the fuzzy search to find items that might match yours
6. **Chat**: Communicate with other users through the real-time chat feature
7. **Mark as Found**: Claim your found items when successfully matched

### For Admins

1. **Admin Dashboard**: Access comprehensive system overview
2. **Manage Students**: View and manage all student accounts
3. **System Reports**: Generate reports for all lost and found items
4. **Oversight**: Monitor all campus items and facilitate matches

---

## 📚 API Documentation

### Authentication Endpoints

- `POST /lost-found/auth/register` - Register new user
- `POST /lost-found/auth/login` - User login
- `POST /lost-found/auth/logout` - User logout
- `GET /lost-found/auth/user` - Get current user details

### Lost Items Endpoints

- `POST /lost-found/lost-items` - Create lost item
- `GET /lost-found/lost-items` - Get all lost items
- `GET /lost-found/lost-items/{id}` - Get lost item by ID
- `GET /lost-found/lost-items/user` - Get user's lost items
- `DELETE /lost-found/lost-items/{id}` - Delete lost item

### Found Items Endpoints

- `POST /lost-found/found-items` - Create found item
- `GET /lost-found/found-items` - Get all found items
- `GET /lost-found/found-items/{id}` - Get found item by ID
- `GET /lost-found/found-items/user` - Get user's found items
- `DELETE /lost-found/found-items/{id}` - Delete found item

### Fuzzy Logic Endpoints

- `GET /lost-found/fuzzy/match-found/{lostItemId}` - Match lost item with found items
- `GET /lost-found/fuzzy/match-lost/{foundItemId}` - Match found item with lost items
- `GET /lost-found/fuzzy/search-found` - Search found items
- `GET /lost-found/fuzzy/search-lost` - Search lost items

### WebSocket Endpoints

- `ws://localhost:9999/ws` - WebSocket connection endpoint
- `/app/message` - Send message
- `/topic/public` - Public message broadcast
- `/user/{username}/queue/messages` - Private messages

---
