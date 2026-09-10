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
