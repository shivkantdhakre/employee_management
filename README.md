# 🚀 EmployeeHub - Modern Employee Management System

A **beautiful, modern** full-stack employee management application built with React 19, Node.js, Express, MongoDB, and Tailwind CSS. Features a stunning glassmorphism design with advanced functionality.

![EmployeeHub](https://img.shields.io/badge/React-19.1.0-blue?style=for-the-badge&logo=react)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.1.11-38B2AC?style=for-the-badge&logo=tailwind-css)
![Node.js](https://img.shields.io/badge/Node.js-18+-green?style=for-the-badge&logo=node.js)
![MongoDB](https://img.shields.io/badge/MongoDB-8.17.0-47A248?style=for-the-badge&logo=mongodb)

## ✨ Features

### 🎨 **Modern UI/UX**
- **Glassmorphism Design** - Beautiful translucent cards with backdrop blur
- **Gradient Backgrounds** - Stunning color transitions throughout
- **Smooth Animations** - Hover effects and transitions
- **Responsive Design** - Perfect on all devices
- **Professional Typography** - Modern fonts and spacing

### 🔐 **Authentication & Security**
- **JWT Token Authentication** - Secure user sessions
- **Password Hashing** - bcryptjs encryption
- **Protected Routes** - Role-based access control
- **Auto-logout** - Session management

### 👥 **Employee Management**
- **CRUD Operations** - Create, Read, Update, Delete employees
- **Advanced Search** - Search by name or position
- **Department Filtering** - Filter by department
- **Card-based Layout** - Modern employee cards with avatars
- **Bulk Operations** - Efficient management tools

### 📊 **Enhanced Features**
- **Real-time Search** - Instant search results
- **Loading States** - Beautiful spinners and progress indicators
- **Error Handling** - User-friendly error messages
- **Form Validation** - Comprehensive input validation
- **Confirmation Dialogs** - Safe delete operations

## 🛠️ Tech Stack

### **Frontend**
- **React 19** - Latest React with modern hooks
- **React Router DOM 7** - Client-side routing
- **Tailwind CSS 4** - Utility-first CSS framework
- **Axios** - HTTP client for API calls
- **Vite** - Fast build tool and dev server

### **Backend**
- **Node.js** - JavaScript runtime
- **Express.js 5** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JWT** - JSON Web Token authentication
- **bcryptjs** - Password hashing
- **CORS** - Cross-origin resource sharing

## 📁 Project Structure

```
Employee-Management/
├── backend/                 # Node.js/Express API
│   ├── controllers/         # Route handlers
│   │   ├── auth.controller.js
│   │   └── employee.controller.js
│   ├── middleware/          # Authentication middleware
│   │   └── auth.middleware.js
│   ├── models/             # MongoDB schemas
│   │   ├── employee.model.js
│   │   └── user.model.js
│   ├── routes/             # API routes
│   │   ├── auth.routes.js
│   │   └── employee.routes.js
│   ├── config.env          # Environment variables
│   └── server.js           # Express server
└── frontend/               # React application
    ├── src/
    │   ├── components/     # React components
    │   │   ├── Login.jsx
    │   │   ├── Signup.jsx
    │   │   ├── EmployeeList.jsx
    │   │   ├── AddEmployee.jsx
    │   │   ├── EditEmployee.jsx
    │   │   └── NavBar.jsx
    │   ├── api.js          # API configuration
    │   ├── App.jsx         # Main app component
    │   └── index.css       # Tailwind CSS imports
    ├── tailwind.config.js  # Tailwind configuration
    ├── postcss.config.js   # PostCSS configuration
    └── package.json
```

## 🚀 Quick Start

### **Prerequisites**
- Node.js (v16 or higher)
- MongoDB (local or cloud)
- npm or yarn

### **1. Clone & Setup**
```bash
git clone <repository-url>
cd Employee-Management
```

### **2. Backend Setup**
```bash
cd backend
npm install
```

Create `config.env` file:
```env
MONGO_URI=mongodb://localhost:27017/employee-management
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
PORT=5000
```

Start backend:
```bash
npm start
# or for development
npm run dev
```

### **3. Frontend Setup**
```bash
cd frontend
npm install
npm run dev
```

### **4. Access Application**
- **Frontend:** http://localhost:5173
- **Backend API:** http://localhost:5000

## 📋 API Endpoints

### **Authentication**
```
POST /api/auth/signup    # Register new user
POST /api/auth/login     # Login user
```

### **Employees** (requires authentication)
```
GET    /api/employees           # Get all employees
GET    /api/employees/:id       # Get employee by ID
POST   /api/employees           # Create new employee
PUT    /api/employees/:id       # Update employee
DELETE /api/employees/:id       # Delete employee
```

## 🎨 UI Components

### **Modern Design Features**
- **Glassmorphism Cards** - Translucent backgrounds with blur effects
- **Gradient Buttons** - Beautiful color transitions
- **Hover Animations** - Scale and color transitions
- **Loading Spinners** - Professional loading indicators
- **Icon Integration** - SVG icons throughout the interface

### **Responsive Layout**
- **Mobile-first** approach
- **Flexible grid** layouts
- **Adaptive navigation** with mobile support
- **Touch-friendly** buttons and interactions

## 🔧 Development

### **Backend Development**
```bash
cd backend
npm run dev  # Uses nodemon for auto-restart
```

### **Frontend Development**
```bash
cd frontend
npm run dev  # Vite development server
```

### **Building for Production**
```bash
cd frontend
npm run build  # Creates optimized build
```

## 🌟 Key Features

### **Authentication System**
- Secure user registration and login
- JWT token-based authentication
- Protected API routes
- Auto-logout on token expiration

### **Employee Management**
- Add new employees with detailed information
- View all employees in beautiful card layout
- Edit employee information with form validation
- Delete employees with confirmation dialogs
- Search and filter functionality

### **User Experience**
- Intuitive navigation with modern navbar
- Smooth page transitions
- Loading states for all operations
- Error handling with user-friendly messages
- Responsive design for all devices

## 🔒 Security Features

- **Password Hashing** with bcryptjs
- **JWT Token Authentication**
- **Protected API Routes**
- **Input Validation**
- **CORS Configuration**
- **Error Handling**

## 📱 Responsive Design

The application is fully responsive and optimized for:
- **Desktop** - Full feature set with side-by-side layouts
- **Tablet** - Adaptive layouts with touch-friendly controls
- **Mobile** - Mobile-first design with optimized navigation

## 🚀 Deployment

### **Frontend Deployment**
1. Build the application: `npm run build`
2. Deploy to Vercel, Netlify, or any static hosting service
3. Configure environment variables for production

### **Backend Deployment**
1. Set up environment variables for production
2. Deploy to Heroku, Railway, or any Node.js hosting service
3. Configure MongoDB connection for production

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the ISC License.

## 🙏 Acknowledgments

- **React Team** for the amazing framework
- **Tailwind CSS** for the utility-first CSS framework
- **Vite** for the fast build tool
- **MongoDB** for the flexible database

---

**Built with ❤️ using modern web technologies**
