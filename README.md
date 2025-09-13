# CivicVoice - Community Conservation Platform

A comprehensive multi-platform application that empowers communities to protect and monitor environmental ecosystems through collaborative reporting and conservation efforts.

## 🌿 About CivicVoice

CivicVoice is a community-driven conservation platform designed to protect environmental ecosystems by enabling citizens, NGOs, government officials, and environmental researchers to report incidents, monitor conservation efforts, and collaborate on protecting vital natural resources through civic engagement.

## ✨ Key Features

### 🔐 User Authentication & Management
- **Multi-role Registration**: Support for Citizens, NGO Representatives, Government Officials, Local Community Leaders, Students/Academics, Journalists/Media, and Others
- **Email Verification**: Secure OTP-based verification system
- **Profile Management**: Comprehensive user profiles with role-based access
- **JWT Authentication**: Secure token-based authentication system

### 📱 Incident Reporting System
- **Photo Documentation**: Camera integration and gallery access for evidence collection
- **GPS Location Tracking**: Automatic location detection with manual override options
- **Incident Categories**: 
  - Environmental Violations
  - Infrastructure Issues
  - Public Service Complaints
  - Community Concerns
- **Real-Time Tracking**: Users can track the status of their reported issues
- **Community Engagement**: Allows citizens to upvote and comment on reported concerns

### 🗺️ Location Services
- **GPS Integration**: Automatic location detection using device GPS
- **Custom Location Input**: Manual location entry with coordinate validation
- **Geolocation Accuracy**: High-precision location tracking for incident reports

### 📊 Dashboard & Analytics
- **Personal Impact Tracking**: Monitor your conservation contributions
- **Statistics Display**: Reports submitted, community engagement metrics
- **Quick Actions**: Easy access to reporting and monitoring features
- **Admin Dashboard**: For local authorities to monitor, categorize, and resolve complaints efficiently

### 🏛️ Hierarchical Admin System
- **Admin (District Level)**: Manages district-level issues and reports
- **Super Admin (State Level)**: Oversees all district-level admins, monitors activities, and can modify deadlines for reported issues

### 🔗 Backend Integration
- **RESTful API**: Comprehensive backend integration for all app features
- **Real-time Sync**: Automatic data synchronization with cloud servers
- **Secure Communication**: HTTPS-based secure data transmission

## 🛠️ Technical Stack

### Mobile App (Flutter)
- **Framework**: Flutter 3.7.0+
- **Language**: Dart
- **UI/UX**: Material Design with custom theming
- **Typography**: Google Fonts (Poppins)

### Web Frontend (React)
- **Framework**: React 18.3.1
- **Build Tool**: Vite 6.0.5
- **Styling**: Tailwind CSS 4.0.0
- **Animations**: Framer Motion 12.23.12
- **Charts**: Chart.js, Recharts
- **Icons**: React Icons 5.4.0

### Backend (Node.js)
- **Runtime**: Node.js with Express.js 4.21.2
- **Database**: MongoDB with Mongoose 8.9.5
- **Authentication**: JWT (jsonwebtoken 9.0.2)
- **File Upload**: Multer 1.4.5
- **Email Service**: Nodemailer 6.10.0
- **Scheduling**: Node-cron 3.0.3

### Key Dependencies

#### Flutter App Dependencies
```yaml
dependencies:
  flutter: sdk
  google_fonts: ^6.1.0      # Typography
  flutter_svg: ^2.0.9       # SVG support
  image_picker: ^1.0.4      # Image selection
  shared_preferences: ^2.2.2 # Local storage
  cupertino_icons: ^1.0.8   # iOS style icons
```

#### React Web Dependencies
```json
{
  "react": "^18.3.1",
  "react-router-dom": "^7.1.3",
  "framer-motion": "^12.23.12",
  "chart.js": "^4.4.7",
  "react-chartjs-2": "^5.3.0",
  "tailwindcss": "^4.0.0",
  "react-icons": "^5.4.0"
}
```

#### Backend Dependencies
```json
{
  "express": "^4.21.2",
  "mongoose": "^8.9.5",
  "jsonwebtoken": "^9.0.2",
  "multer": "^1.4.5-lts.1",
  "nodemailer": "^6.10.0",
  "cors": "^2.8.5",
  "dotenv": "^16.4.7"
}
```

## 📱 System Architecture

### Project Structure
```
CivicVoice/
├── civicvoice/              # Flutter Mobile Application
│   ├── lib/
│   │   ├── main.dart        # App entry point
│   │   ├── screens/         # UI screens (10 files)
│   │   ├── utils/           # Utility functions
│   │   └── widgets/         # Reusable UI components
│   ├── android/             # Android-specific configuration
│   ├── ios/                 # iOS-specific configuration
│   └── pubspec.yaml         # Flutter dependencies
├── my-app/                  # React Web Frontend
│   ├── src/
│   │   ├── components/      # React components
│   │   ├── pages/           # Page components
│   │   └── assets/          # Static assets
│   ├── public/              # Public assets
│   └── package.json         # Web dependencies
├── backend/                 # Node.js Backend API
│   ├── src/
│   │   ├── controllers/     # API controllers (6 files)
│   │   ├── models/          # Database models (6 files)
│   │   ├── routes/          # API routes (4 files)
│   │   ├── middlewares/     # Custom middlewares (2 files)
│   │   ├── services/        # Business logic (2 files)
│   │   ├── utils/           # Utility functions (3 files)
│   │   └── db/              # Database configuration
│   └── package.json         # Backend dependencies
└── README.md                # Project documentation
```

### User Roles & Permissions
- **Citizen**: Basic reporting and monitoring capabilities
- **NGO Representative**: Enhanced reporting with organizational context
- **Government Official**: Administrative oversight and validation
- **Local Community Leader**: Community coordination features
- **Student/Academic**: Research-focused data collection
- **Journalist/Media**: Documentation and awareness features
- **Other**: Flexible role for specialized users

## 🚀 Getting Started

### Prerequisites
- Flutter SDK 3.7.0 or higher
- Node.js 16.0 or higher
- MongoDB database
- Android Studio / VS Code with Flutter extensions
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/HemanshuTala/civicvoice_sensor_squad.git
   cd civicvoice_sensor_squad
   ```

2. **Backend Setup**
   ```bash
   cd backend
   npm install
   
   # Create .env file with required configurations
   # DATABASE_URL, JWT_SECRET, EMAIL_CONFIG, etc.
   
   npm run dev
   ```

3. **Web Frontend Setup**
   ```bash
   cd my-app
   npm install
   npm run dev
   ```

4. **Flutter Mobile App Setup**
   ```bash
   cd civicvoice
   flutter pub get
   flutter run
   ```

### Configuration

#### Environment Variables (Backend)
Create a `.env` file in the backend directory:
```env
DATABASE_URL=mongodb://localhost:27017/civicvoice
JWT_SECRET=your_jwt_secret_key
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
```

#### Permissions Setup (Mobile App)
The Flutter app requires the following permissions:
- **Camera**: For capturing incident photos
- **Storage**: For accessing device gallery
- **Internet**: For API communication

## 📋 Usage Guide

### 1. Registration Process
1. Launch the app/website and tap "Create Account"
2. Fill in personal details (name, email, phone)
3. Select your user type from the dropdown
4. Create a secure password
5. Agree to terms and conditions
6. Verify your email with the OTP sent

### 2. Reporting an Issue
1. Navigate to the "Report" section
2. Choose location (GPS or manual entry)
3. Select incident type from predefined categories
4. Add a detailed description
5. Capture or select a photo as evidence
6. Submit the report for review

### 3. Dashboard Features
- View your impact statistics
- Track submitted reports and their status
- Access quick action buttons
- Monitor community engagement

### 4. Admin Functions
- Review and categorize reported issues
- Assign priorities and deadlines
- Monitor resolution progress
- Generate analytics reports

## 🎨 Design System

### Color Palette
- **Primary**: Modern blue/green gradient scheme
- **Secondary**: Complementary accent colors
- **Background**: Clean white with subtle gradients
- **Text**: High contrast for accessibility

### Typography
- **Font Family**: Poppins (Google Fonts)
- **Weights**: Regular (400), Medium (500), Semi-Bold (600), Bold (700)

### UI Components
- **Rounded Corners**: 8px-12px border radius for modern look
- **Shadows**: Subtle elevation with opacity-based shadows
- **Icons**: Material Design and React Icons
- **Animations**: Smooth transitions with Framer Motion

## 🔧 Development

### API Endpoints
- **Authentication**: `/api/auth/register`, `/api/auth/login`
- **Reports**: `/api/reports/create`, `/api/reports/list`
- **Users**: `/api/users/profile`, `/api/users/update`
- **Admin**: `/api/admin/dashboard`, `/api/admin/manage`

### Code Quality
- **Linting**: ESLint for JavaScript/React, Flutter lints for Dart
- **Error Handling**: Comprehensive try-catch blocks
- **User Feedback**: Toast notifications and loading states
- **Security**: Input validation and sanitization

## 🌍 Environmental & Social Impact

CivicVoice contributes to community development by:
- **Community Engagement**: Empowering local communities to voice concerns
- **Transparency**: Providing visibility into issue resolution processes
- **Data Collection**: Gathering valuable data for policy decisions
- **Awareness Building**: Educating users about civic responsibility
- **Collaborative Action**: Connecting various stakeholders for unified action

## 🔮 Future Enhancements

- Integration with AI for automated issue categorization
- GIS-based heatmaps for visualizing issue density
- Push notifications for status updates
- Multi-language support
- Offline functionality for mobile app
- Advanced analytics and reporting
- Integration with government databases

## 👥 Contributors

<<<<<<< HEAD
- **Hemanshu Tala** - Full Stack Developer
- **Manish Kumar** - Backend Developer
- **Jagrav Naik** - Frontend Developer
- **Jay Movaliya** - Mobile App Developer
=======
- **Jay Movaliya** - Full Stack Developer
- **Hemanshu Tala** - Full Stack Developer
- **Manish Kumar** - Backend Developer
- **Jagrav Naik** - Frontend Developer
>>>>>>> b7e3c99e81adbcfdf989b53f9af5a2563e4834b0

**Together, we can build stronger, more responsive communities! 🏛️**



