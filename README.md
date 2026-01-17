# 🌍 SocialMapReels - Connect, Explore, Belong

> **A revolutionary social platform to combat loneliness through immersive 3D chat and location-based connections**

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)](https://thendxcz.web.app)
[![Backend](https://img.shields.io/badge/backend-render-blue)](https://theendxcz.onrender.com)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)](https://reactjs.org/)
[![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=three.js&logoColor=white)](https://threejs.org/)

---

## 📖 Table of Contents
- [What is SocialMapReels?](#-what-is-socialmapReels)
- [Key Features](#-key-features)
- [Getting Started](#-getting-started)
- [3D Chat Guide](#-3d-chat-guide)
- [Location Features](#-location-features)
- [Reels & Content](#-reels--content)
- [Profile & Social](#-profile--social)
- [Technical Details](#-technical-details)
- [Troubleshooting](#-troubleshooting)

---

## 🎯 What is SocialMapReels?

**SocialMapReels** is more than just a social network—it's a virtual space designed to help people overcome loneliness by connecting with others in meaningful ways. Whether you're exploring our immersive 3D chat world, discovering people nearby through our location features, or sharing moments through reels, we're here to help you build genuine connections.

### 🌟 Our Mission
Combat social isolation by creating a platform where:
- **Real connections** happen through face-to-face 3D interactions
- **Local communities** form based on shared locations
- **Authentic moments** are shared without filters or facades
- **Loneliness fades** as friendships grow

---

## ✨ Key Features

### 🎮 Immersive 3D Chat World
- Walk around in a fully 3D environment as your character
- Real-time voice chat with other players
- Text chat with floating message bubbles
- Explore underwater rooms, houses, and unique landmarks
- Swimming mechanics in the lake area
- Jump and navigate through multi-level structures

### 🗺️ **Interactive Map & Location Discovery**
- Send and receive connection requests
- View followers and following lists
- User profiles with customizable information

### 🔐 **Secure Authentication**
- Email/Password authentication
- Google OAuth integration
- Email verification for security
- Firebase Authentication powered

---

## 🛠️ Tech Stack

### **Frontend**
- **React** - UI library
- **TypeScript** - Type-safe development
- **Vite** - Fast build tool and dev server
- **Tailwind CSS** - Utility-first styling
- **Wouter** - Lightweight routing
- **Radix UI** - Accessible component primitives
- **React Query** - Data fetching and caching
- **Google Maps API** - Interactive maps

### **Backend**
- **Express.js** - Node.js web framework
- **Firebase Admin SDK** - Server-side Firebase integration
- **TypeScript** - Type-safe server code
- **CORS** - Cross-origin resource sharing

### **Database & Services**
- **Firebase Firestore** - NoSQL cloud database
- **Firebase Storage** - File and media storage
- **Firebase Authentication** - User authentication
- **Firebase Hosting** - Frontend deployment
- **Render** - Backend API deployment

### **UI Components**
- Accordion, Alert Dialog, Avatar, Badge
- Button, Calendar, Card, Carousel, Chart
- Checkbox, Dialog, Dropdown Menu, Forms
- Navigation Menu, Pagination, Progress
- Tabs, Toast Notifications, Tooltips
- And many more Radix UI components

---

## 📂 Project Structure

```
SocialMapReels/
├── client/                    # Frontend React application
│   ├── src/
│   │   ├── components/        # Reusable UI components
│   │   │   ├── ui/           # Radix UI component library
│   │   │   ├── BottomNav.tsx # Mobile bottom navigation
│   │   │   └── TopBar.tsx    # App header/top bar
│   │   ├── hooks/            # Custom React hooks
│   │   │   ├── useAuth.ts    # Authentication hook
│   │   │   └── use-toast.ts  # Toast notifications
│   │   ├── lib/              # Utility libraries
│   │   │   ├── api.ts        # API client functions
│   │   │   ├── firebase.ts   # Firebase configuration
│   │   │   └── utils.ts      # Helper utilities
│   │   ├── pages/            # Page components
│   │   │   ├── Home.tsx      # Map and user discovery
│   │   │   ├── Chat.tsx      # Messaging interface
│   │   │   ├── Reels.tsx     # Reels feed
│   │   │   ├── CreateReel.tsx # Create new reel
│   │   │   ├── Social.tsx    # Social connections
│   │   │   ├── Profile.tsx   # User profile
│   │   │   ├── Login.tsx     # Login page
│   │   │   └── Register.tsx  # Registration page
│   │   └── App.tsx           # Main app component
│   ├── public/               # Static assets
│   └── index.html            # HTML entry point
├── functions/                 # Backend Express server
│   ├── src/
│   │   └── index.ts          # Express server entry
│   ├── lib/                  # Compiled JavaScript
│   └── package.json          # Backend dependencies
├── server/                    # Development server
│   ├── index.ts              # Server setup
│   ├── routes.ts             # API routes
│   ├── services/             # Business logic
│   └── middleware/           # Auth middleware
├── shared/                    # Shared code
│   └── schema.ts             # Data schemas
├── firebase.json              # Firebase configuration
├── vite.config.ts            # Vite configuration
└── package.json              # Root dependencies
```

---

## 🔧 Installation & Setup

### **Prerequisites**
- Node.js 18+ installed
- Firebase account
- Google Maps API key
- Git

### **1. Clone the Repository**
```bash
git clone https://github.com/XOZ3E/theendxcz.git
cd SocialMapReels
```

### **2. Install Dependencies**
```bash
# Install root dependencies
npm install

# Install backend dependencies
cd functions
npm install
cd ..
```

### **3. Environment Variables**

Create a `.env` file in the root directory:

```env
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_APP_ID=your_app_id
VITE_FIREBASE_API_KEY=your_api_key
SESSION_SECRET=your_session_secret
```

### **4. Firebase Setup**
```bash
# Login to Firebase
firebase login

# Initialize Firebase (if not already done)
firebase init

# Select Hosting and Functions
```

### **5. Run Development Server**
```bash
# Start the development server
npm run dev
```

Visit `http://localhost:5173` to see the app running locally.

---

## 🚀 Deployment

### **Frontend (Firebase Hosting)**
```bash
# Build the frontend
npm run build

# Deploy to Firebase Hosting
firebase deploy --only hosting
```

### **Backend (Render)**

**Render Configuration:**
- **Root Directory:** `functions`
- **Build Command:** `npm install && npm run build`
- **Start Command:** `npm start`
- **Environment Variables:** Set all required variables in Render dashboard

---

## 📡 API Endpoints

### **User Management**
- `POST /api/users` - Create user profile
- `GET /api/users/:id` - Get user by ID
- `GET /api/users` - Get all users
- `PATCH /api/users/:id` - Update user profile
- `POST /api/users/:id/online` - Update online status

### **Messaging**
- `POST /api/messages` - Send message
- `GET /api/messages/:userId` - Get messages with user
- `GET /api/conversations` - Get all conversations

### **Reels**
- `POST /api/reels` - Create reel
- `GET /api/reels` - Get reels feed
- `POST /api/reels/:id/like` - Like reel
- `DELETE /api/reels/:id/like` - Unlike reel

### **Social**
- `POST /api/follow/:userId` - Follow user
- `DELETE /api/follow/:userId` - Unfollow user
- `GET /api/followers/:userId` - Get followers
- `GET /api/following/:userId` - Get following
- `POST /api/connection-requests` - Send connection request
- `POST /api/connection-requests/:id/accept` - Accept request
- `POST /api/connection-requests/:id/reject` - Reject request
- `GET /api/connection-requests` - Get pending requests

---

## 🎨 Design System

### **Color Palette**
- **Primary:** Purple (`#8B5CF6`) - Main brand color
- **Background:** Dark theme with subtle gradients
- **Card:** Subtle gray background for content cards
- **Muted:** Secondary text and UI elements
- **Status Colors:** 
  - 🟢 Green (online)
  - ⚪ Gray (offline)

### **Typography**
- Multiple Google Fonts integrated
- Responsive font sizes
- System font fallbacks

### **Components**
- 40+ pre-built UI components
- Accessible and keyboard-friendly
- Mobile-first responsive design
- Smooth animations and transitions

---

## 🔐 Security Features

- ✅ Firebase Authentication with email verification
- ✅ JWT token-based API authentication
- ✅ CORS protection
- ✅ Input validation and sanitization
- ✅ Secure environment variable management
- ✅ HTTPS-only in production

---

## 📱 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🌟 Acknowledgments

- **Firebase** for backend services
- **Radix UI** for accessible components
- **Google Maps** for mapping functionality
- **Tailwind CSS** for styling utilities
- **Vite** for blazing-fast development

---

## 📞 Contact & Support

### **Join our Telegram Channel**
Stay updated with the latest news, updates, and support:

📢 **[Join THENCXCZ on Telegram](https://t.me/your_channel_name)**

For bug reports and feature requests, please open an issue on GitHub.

---

<div align="center">

**Made with ❤️ by THENCXCZ Team**

[![Live Demo](https://img.shields.io/badge/🌐%20Live%20Demo-theendxcz.web.app-6366f1?style=for-the-badge)](https://theendxcz.web.app)

</div>
