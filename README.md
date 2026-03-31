Looking at the codebase compared to the existing README, I can see several discrepancies and missing information. The README needs updates to accurately reflect the actual implementation.

# Smart Greenhouse IoT System

A responsive web application for monitoring and controlling a smart greenhouse environment using IoT sensors and Firebase Firestore with real-time data synchronization.

## Features

- **User Authentication**: Complete registration and login system using Firebase Authentication
- **Real-time Data Monitoring**: Live temperature, humidity, and soil moisture tracking with automatic updates
- **Interactive Data Visualization**: Dynamic charts powered by Chart.js for historical data analysis
- **Connection Management**: Robust offline/online detection with automatic reconnection
- **Error Handling**: Advanced error recovery including SID error detection and session management
- **System Setup Requests**: Users can request greenhouse system installation
- **Mobile-Responsive Design**: Optimized for all screen sizes
- **Debug Tools**: Built-in debugging utilities for development and troubleshooting

## Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript (ES6 modules)
- **Backend**: Firebase (Authentication + Firestore)
- **Charts**: Chart.js for data visualization
- **Database**: Firebase Firestore with real-time listeners
- **Authentication**: Firebase Authentication (Email/Password)

## Prerequisites

- Firebase project with Authentication and Firestore enabled
- Modern web browser with ES6 module support
- Web server (local development server or hosting platform)
- Active internet connection for Firebase services

## Installation & Setup

### 1. Firebase Project Setup

1. Create a Firebase project at [https://console.firebase.google.com/](https://console.firebase.google.com/)

2. **Enable Authentication**:
   - Navigate to Authentication → Sign-in method
   - Enable "Email/Password" provider

3. **Configure Firestore Database**:
   - Go to Firestore Database
   - Create database in production mode
   - Select your preferred region

4. **Set up Security Rules**:
   - Replace the default Firestore rules with the contents of `firestore.rules`:
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{userId} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
       }
       match /sensorData/{document} {
         allow read: if request.auth != null;
         allow write: if false; // Only IoT devices should write sensor data
       }
       match /setupRequests/{document} {
         allow read, write: if request.auth != null;
       }
     }
   }
   ```

### 2. Application Configuration

1. **Firebase Configuration**:
   - Go to Project Settings → General → Your apps
   - Copy your Firebase config object
   - Update `js/firebase-config.js` with your credentials:
   ```javascript
   const firebaseConfig = {
     apiKey: "your-api-key",
     authDomain: "your-project.firebaseapp.com",
     projectId: "your-project-id",
     storageBucket: "your-project.appspot.com",
     messagingSenderId: "your-sender-id",
     appId: "your-app-id"
   };
   ```

2. **Deploy the Application**:
   - Upload all files to your web server
   - Ensure proper MIME types for JavaScript modules
   - **Note**: The app requires HTTPS in production due to Firebase requirements

## Project Structure

```
├── index.html                 # Landing/home page
├── register.html             # User registration
├── login.html               # User login
├── dashboard.html           # Main application dashboard
├── logout-fix.html          # Logout utility page
├── add-demo-data.html       # Demo data insertion tool
├── add-test-data.html       # Test data generation
├── debug-firestore.html     # Firestore debugging interface
├── firestore.rules          # Database security rules
├── favicon.ico              # Application icon
├── css/
│   └── style.css           # Main stylesheet
└── js/
    ├── firebase-config.js   # Firebase configuration
    ├── auth.js             # Authentication & connection management
    └── dashboard.js        # Dashboard functionality & data visualization
```

## Usage

### For End Users

1. **Getting Started**:
   - Navigate to the application URL
   - Register a new account or log in with existing credentials
   - Access the dashboard to view real-time greenhouse data

2. **Dashboard Features**:
   - View current sensor readings (temperature, humidity, soil moisture)
   - Analyze historical data using interactive charts
   - Use time range filters for specific data periods
   - Request system setup for new greenhouse installations

3. **Connection Status**:
   - Monitor real-time connection status in the top-right corner
   - Automatic reconnection when network issues are resolved

### For Developers

1. **Debug Tools**:
   - Use `debug-firestore.html` for database debugging
   - `add-demo-data.html` and `add-test-data.html` for testing with sample data

2. **Connection Management**:
   - The system includes advanced error handling for Firebase connection issues
   - Automatic retry logic with exponential backoff
   - SID error detection and recovery

## Key Features Implementation

- **Real-time Updates**: Uses Firestore onSnapshot listeners for live data
- **Error Recovery**: Comprehensive error handling including network failures and Firebase session issues
- **Responsive Design**: Mobile-first CSS approach with flexible layouts
- **Security**: Firestore security rules ensure data access control
- **Performance**: Efficient data queries with proper indexing and limits

## Development Notes

- Uses Firebase SDK v10.8.0
- Implements ES6 modules for better code organization
- Includes Firestore debug logging in development
- Connection status monitoring with visual feedback
- Automatic cleanup of listeners to prevent memory leaks

## Troubleshooting

- **Connection Issues**: Check browser console for detailed error messages
- **Authentication Problems**: Verify Firebase configuration and enabled providers  
- **Data Not Loading**: Use the debug tools to verify Firestore connectivity
- **Module Loading Errors**: Ensure the application is served over HTTPS/localhost

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.