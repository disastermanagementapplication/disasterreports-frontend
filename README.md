# Disaster Report Management System - Frontend

A modern React frontend for the Disaster Report Management System with dark theme and neon blue accents.

## Features

- **Dark Theme with Neon Accents**: Professional dark UI with #00BFFF neon blue highlights
- **Mobile-First Responsive Design**: Optimized for all device sizes
- **Smooth Animations**: Framer Motion powered transitions and micro-interactions
- **Authentication System**: Login, registration, and password management
- **Role-Based Access Control**: User, Admin, and Superadmin roles
- **Report Management**: Full CRUD operations for disaster reports
- **File Upload**: Image and video upload support
- **Admin Panel**: User and report management for administrators
- **Profile Management**: User profile editing and password changes

## Tech Stack

- **React 18** - Frontend framework
- **React Router v6** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Animation library
- **React Hook Form** - Form handling
- **Axios** - HTTP client
- **React Hot Toast** - Notifications
- **Lucide React** - Icons

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Backend server running on http://localhost:5000

### Installation

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create environment file:
   ```bash
   echo "REACT_APP_API_URL=http://localhost:5000/api" > .env
   ```

4. Start the development server:
   ```bash
   npm start
   ```

5. Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

### Building for Production

```bash
npm run build
```

This builds the app for production to the `build` folder.

## Project Structure

```
frontend/
├── public/
│   ├── index.html
│   ├── manifest.json
│   └── favicon.ico
├── src/
│   ├── components/
│   │   ├── layout/
│   │   │   └── Navbar.js
│   │   ├── reports/
│   │   │   └── ReportForm.js
│   │   ├── ui/
│   │   │   ├── Button.js
│   │   │   ├── LoadingSpinner.js
│   │   │   └── Modal.js
│   │   └── ProtectedRoute.js
│   ├── context/
│   │   └── AuthContext.js
│   ├── pages/
│   │   ├── SplashScreen.js
│   │   ├── Onboarding.js
│   │   ├── Login.js
│   │   ├── Register.js
│   │   ├── Dashboard.js
│   │   ├── Reports.js
│   │   ├── Profile.js
│   │   └── AdminPanel.js
│   ├── services/
│   │   └── api.js
│   ├── assets/
│   │   └── logo.png
│   ├── App.js
│   ├── index.js
│   └── index.css
├── package.json
├── tailwind.config.js
├── postcss.config.js
└── README.md
```

## Available Scripts

- `npm start` - Runs the app in development mode
- `npm run build` - Builds the app for production
- `npm test` - Launches the test runner
- `npm run eject` - Ejects from Create React App

## API Integration

The frontend integrates with the following backend endpoints:

- **Authentication**: `/api/auth/*`
- **Reports**: `/api/reports/*`
- **Profile**: `/api/profile/*`
- **Admin**: `/api/admin/*`
- **Upload**: `/api/upload/*`

## User Roles

- **User**: Can create and manage their own reports
- **Admin**: Can view all reports and manage users (limited)
- **Superadmin**: Full system access including user role management

## Default Credentials

The system creates a default superadmin account:
- **Email**: courageousjw4life@gmail.com
- **Password**: SuperAdmin@123

## Features Overview

### Authentication Flow
1. **Splash Screen** - Logo animation with auto-redirect
2. **Onboarding** - 3-slide introduction to the app
3. **Login/Register** - Authentication with form validation
4. **Dashboard** - Main application interface

### Report Management
- Create new disaster reports with media upload
- Edit and delete own reports
- Search and filter reports
- Status tracking (Pending, In Progress, Resolved)

### Admin Features
- User management and role assignment
- Report status updates
- System statistics
- User deactivation

### Profile Management
- Edit personal information
- Change password
- View account details

## Styling

The app uses a custom dark theme with:
- **Primary Color**: #00BFFF (Neon Blue)
- **Background**: Dark grays (#0f172a, #1e293b, #334155)
- **Text**: White and light grays
- **Accents**: Neon blue highlights and shadows

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.




