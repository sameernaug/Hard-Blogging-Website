<!-- @format -->

# Hard Blogging Website

A full-stack RBAC (Role-Based Access Control) blog platform with a modern React.js frontend and secure Node.js/Express.js backend API. Features JWT authentication, email verification, Google OAuth integration, and a clean Medium-inspired design.

## 🌟 Overview

This project consists of two main components:

- **Frontend**: Modern React.js application with TypeScript and Tailwind CSS
- **Backend**: RESTful API built with Node.js, Express.js, and MongoDB

## 🚀 Features

### Frontend Features

- **User Interface**

  - Clean, minimal design inspired by Medium
  - Fully responsive design for all devices
  - Dark/light theme support
  - Smooth animations and micro-interactions

- **Authentication & User Management**

  - Email/password registration and login
  - Google OAuth integration
  - Email verification workflow
  - Password reset functionality
  - Role-based UI rendering

- **Blog Features**

  - Clean article reading experience
  - Article search and filtering
  - Like/unlike functionality
  - Comment system with real-time updates
  - User profiles and reading lists

- **Admin Dashboard**
  - Complete blog post management (CRUD)
  - User management and role assignment
  - Platform analytics and statistics
  - Content moderation tools

### Backend Features

- **Authentication & Authorization**

  - JWT-based authentication
  - Role-based access control (Admin/User)
  - Email verification for new users
  - Google OAuth integration
  - Password reset functionality

- **Blog Management**

  - Full CRUD operations for blog posts (Admin only)
  - Rich text content support
  - Image upload and management
  - Post publishing workflow
  - Like/unlike functionality

- **User Management**

  - User registration and profile management
  - Admin user management panel
  - Comment system with moderation

- **Security Features**
  - Password hashing with bcrypt
  - Input validation and sanitization
  - Rate limiting
  - CORS protection
  - XSS protection

## 🛠 Tech Stack

### Frontend

- **Framework**: React 18 with TypeScript
- **Routing**: React Router DOM v6
- **State Management**: Redux Toolkit + RTK Query
- **Styling**: Tailwind CSS
- **UI Components**: Headless UI + Heroicons
- **Form Handling**: React Hook Form + Yup validation
- **HTTP Client**: Axios
- **Rich Text Editor**: React Quill
- **Authentication**: JWT with automatic refresh
- **Build Tool**: Vite
- **Testing**: Vitest + React Testing Library

### Backend

- **Runtime**: Node.js (v18+)
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT + Passport.js (Google OAuth)
- **Email Service**: Nodemailer
- **File Upload**: Multer + Cloudinary
- **Validation**: express-validator
- **Security**: helmet, cors, express-rate-limit

## 📋 Prerequisites

Before running this application, make sure you have:

- Node.js (v18.0.0 or higher)
- MongoDB (v5.0 or higher) or MongoDB Atlas account
- Gmail account for email services
- Google Cloud Console project for OAuth
- Cloudinary account for image storage
- npm or yarn package manager

## 🔧 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/Hard-Blogging-Website.git
cd Hard-Blogging-Website
```

### 2. Backend Setup

#### Navigate to Backend Directory

```bash
cd Hard_Backend_master/Hard-Backend-master
```

#### Install Dependencies

```bash
npm install
```

#### Environment Configuration

Create a `.env` file in the backend directory:

```env
# Server Configuration
NODE_ENV=development
PORT=5000

# Database
MONGODB_URI=mongodb://localhost:27017/rbac-blog
# OR for MongoDB Atlas:
# MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/rbac-blog

# JWT Configuration
JWT_SECRET=your-super-secure-jwt-secret-key-min-32-characters
JWT_EXPIRE=7d
JWT_REFRESH_SECRET=your-refresh-token-secret-key
JWT_REFRESH_EXPIRE=30d

# Email Configuration (Gmail SMTP)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-gmail-app-password
EMAIL_FROM=noreply@yourblog.com

# Google OAuth
GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-google-client-secret

# Cloudinary (Image Upload)
CLOUDINARY_CLOUD_NAME=your-cloudinary-cloud-name
CLOUDINARY_API_KEY=your-cloudinary-api-key
CLOUDINARY_API_SECRET=your-cloudinary-api-secret

# Frontend URL
FRONTEND_URL=http://localhost:3000

# Admin Configuration
ADMIN_EMAIL=admin@yourblog.com
ADMIN_PASSWORD=SecureAdminPassword123!
```

### 3. Frontend Setup

#### Navigate to Frontend Directory

```bash
cd ../../Hard_frontend_master/Hard-frontend-master
```

#### Install Dependencies

```bash
npm install
```

#### Environment Configuration

Create a `.env` file in the frontend directory:

```env
# API Configuration
VITE_API_URL=http://localhost:5000/api
```

### 4. Database Setup

#### Local MongoDB:

```bash
# Start MongoDB service
sudo systemctl start mongod  # Linux
brew services start mongodb-community  # macOS
# Or run MongoDB in Docker
docker run -d -p 27017:27017 --name mongodb mongo:latest
```

#### MongoDB Atlas:

1. Create a cluster at [MongoDB Atlas](https://cloud.mongodb.com)
2. Get your connection string
3. Replace the MONGODB_URI in your backend .env file

### 5. Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project or select existing
3. Enable Google+ API
4. Create OAuth 2.0 credentials
5. Add authorized redirect URIs:
   - `http://localhost:5000/api/auth/google/callback` (backend)
   - `http://localhost:3000` (frontend)

### 6. Gmail App Password Setup

1. Enable 2-Factor Authentication on your Gmail account
2. Go to Google Account settings
3. Security → App passwords
4. Generate app password for "Mail"
5. Use this password in EMAIL_PASS environment variable

## 🚀 Running the Application

### Start Backend Server

```bash
cd Hard_Backend_master/Hard-Backend-master

# Development mode
npm run dev

# Production mode
npm start
```

The backend API will be available at `http://localhost:5000`

### Start Frontend Application

```bash
cd Hard_frontend_master/Hard-frontend-master

# Development mode
npm run dev

# Production build
npm run build
npm run preview
```

The frontend application will be available at `http://localhost:3000`

## 📁 Project Structure

```
Hard-Blogging-Website/
├── Hard_Backend_master/
│   └── Hard-Backend-master/
│       ├── controllers/          # Route controllers
│       │   ├── authController.js
│       │   ├── postController.js
│       │   ├── adminController.js
│       │   └── commentController.js
│       ├── middleware/           # Custom middleware
│       │   ├── auth.js          # JWT authentication
│       │   ├── authorize.js     # Role-based authorization
│       │   └── errorHandler.js  # Error handling
│       ├── models/              # Database models
│       │   ├── User.js
│       │   ├── Post.js
│       │   └── Comment.js
│       ├── routes/              # API routes
│       │   ├── auth.js
│       │   ├── posts.js
│       │   ├── admin.js
│       │   └── comments.js
│       ├── utils/               # Utility functions
│       │   ├── generateToken.js
│       │   ├── sendEmail.js
│       │   └── slugify.js
│       ├── config/              # Configuration files
│       │   └── database.js      # MongoDB connection
│       ├── package.json
│       ├── server.js            # Server entry point
│       └── seed.js              # Database seeding
├── Hard_frontend_master/
│   └── Hard-frontend-master/
│       ├── src/
│       │   ├── components/      # Reusable UI components
│       │   │   ├── Auth/        # Authentication components
│       │   │   ├── Blog/        # Blog-related components
│       │   │   └── Layout/      # Layout components
│       │   ├── pages/           # Page components
│       │   │   ├── Home.tsx
│       │   │   ├── AdminDashboard.tsx
│       │   │   ├── Profile.tsx
│       │   │   └── WritePost.tsx
│       │   ├── contexts/        # React contexts
│       │   │   └── AuthContext.tsx
│       │   ├── data/            # Mock data and types
│       │   │   └── mockData.ts
│       │   ├── App.tsx          # Main App component
│       │   └── main.tsx         # App entry point
│       ├── public/              # Static assets
│       │   └── images/          # Image assets
│       ├── package.json
│       ├── vite.config.ts       # Vite configuration
│       ├── tailwind.config.js   # Tailwind CSS configuration
│       └── tsconfig.json        # TypeScript configuration
├── .gitignore
└── README.md                    # This file
```

## 🔗 API Endpoints

### Authentication Routes (`/api/auth`)

| Method | Endpoint                 | Description            | Access  |
| ------ | ------------------------ | ---------------------- | ------- |
| POST   | `/register`              | User registration      | Public  |
| POST   | `/verify-email/:token`   | Email verification     | Public  |
| POST   | `/login`                 | User login             | Public  |
| POST   | `/google`                | Google OAuth login     | Public  |
| POST   | `/logout`                | User logout            | Private |
| GET    | `/me`                    | Get current user       | Private |
| PUT    | `/profile`               | Update user profile    | Private |
| POST   | `/forgot-password`       | Password reset request | Public  |
| POST   | `/reset-password/:token` | Reset password         | Public  |

### Blog Post Routes (`/api/posts`)

| Method | Endpoint       | Description             | Access     |
| ------ | -------------- | ----------------------- | ---------- |
| GET    | `/`            | Get all published posts | Public     |
| GET    | `/:slug`       | Get single post by slug | Public     |
| POST   | `/`            | Create new post         | Admin only |
| PUT    | `/:id`         | Update post             | Admin only |
| DELETE | `/:id`         | Delete post             | Admin only |
| PUT    | `/:id/publish` | Publish/unpublish post  | Admin only |
| PUT    | `/:id/like`    | Like/unlike post        | Private    |

### Comment Routes (`/api/comments`)

| Method | Endpoint        | Description           | Access        |
| ------ | --------------- | --------------------- | ------------- |
| GET    | `/post/:postId` | Get comments for post | Public        |
| POST   | `/`             | Add comment           | Private       |
| PUT    | `/:id`          | Update own comment    | Private       |
| DELETE | `/:id`          | Delete comment        | Private/Admin |

### Admin Routes (`/api/admin`)

| Method | Endpoint          | Description                      | Access     |
| ------ | ----------------- | -------------------------------- | ---------- |
| GET    | `/users`          | Get all users                    | Admin only |
| PUT    | `/users/:id/role` | Change user role                 | Admin only |
| DELETE | `/users/:id`      | Delete user                      | Admin only |
| GET    | `/posts`          | Get all posts (including drafts) | Admin only |
| GET    | `/stats`          | Get platform statistics          | Admin only |

## 🔐 Authentication Flow

### Registration Process

1. User submits registration form
2. Server validates input and checks for existing email
3. Password is hashed using bcrypt
4. Verification token is generated
5. User is saved with `isVerified: false`
6. Verification email is sent
7. User clicks email link to verify account

### Login Process

1. User submits login credentials
2. Server validates email and password
3. Checks if user is verified
4. Generates JWT access token
5. Returns user data and token

### Google OAuth Process

1. User clicks "Login with Google"
2. Redirected to Google OAuth consent screen
3. Google returns authorization code
4. Server exchanges code for user information
5. Creates user account or logs in existing user
6. Returns JWT token

## 🛡️ Security Measures

### Password Security

- Passwords hashed with bcrypt (12 salt rounds)
- Minimum password requirements enforced
- Secure password reset with time-limited tokens

### JWT Security

- Secure random secrets (256-bit recommended)
- Short-lived access tokens (7 days)
- HTTP-only cookies for token storage (optional)
- Token blacklisting for logout

### Input Validation

- All inputs validated using express-validator
- SQL injection prevention
- XSS protection with helmet
- CORS configuration

### Rate Limiting

```javascript
// Login rate limiting
const loginLimiter = {
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // 5 attempts per window
  message: "Too many login attempts, please try again later",
};

// General API rate limiting
const apiLimiter = {
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // 100 requests per window
};
```

## 📊 Database Schema

### User Model

```javascript
{
  name: { type: String, required: true },
  email: { type: String, required: true, unique: true },
  password: { type: String, required: true },
  role: { type: String, enum: ['user', 'admin'], default: 'user' },
  isVerified: { type: Boolean, default: false },
  verificationToken: String,
  passwordResetToken: String,
  passwordResetExpires: Date,
  googleId: String,
  avatar: String,
  bio: String,
  createdAt: { type: Date, default: Date.now },
  updatedAt: { type: Date, default: Date.now }
}
```

### Post Model

```javascript
{
  title: { type: String, required: true },
  content: { type: String, required: true },
  excerpt: String,
  slug: { type: String, unique: true },
  author: { type: ObjectId, ref: 'User', required: true },
  featuredImage: String,
  tags: [String],
  status: { type: String, enum: ['draft', 'published'], default: 'draft' },
  likes: [{ type: ObjectId, ref: 'User' }],
  views: { type: Number, default: 0 },
  createdAt: { type: Date, default: Date.now },
  updatedAt: { type: Date, default: Date.now }
}
```

### Comment Model

```javascript
{
  content: { type: String, required: true },
  author: { type: ObjectId, ref: 'User', required: true },
  post: { type: ObjectId, ref: 'Post', required: true },
  createdAt: { type: Date, default: Date.now },
  updatedAt: { type: Date, default: Date.now }
}
```

## 🚀 Deployment

### Backend Deployment

#### Using PM2 (Recommended)

```bash
# Install PM2 globally
npm install -g pm2

# Start application with PM2
pm2 start server.js --name "rbac-blog-api"

# View logs
pm2 logs rbac-blog-api

# Restart application
pm2 restart rbac-blog-api
```

#### Docker Deployment

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 5000
CMD ["npm", "start"]
```

### Frontend Deployment

#### Build for Production

```bash
npm run build
```

#### Deploy to Vercel/Netlify

- Connect your GitHub repository
- Set build command: `npm run build`
- Set publish directory: `dist`
- Add environment variables

## 🔍 Troubleshooting

### Common Issues

**Database Connection Failed**

```bash
# Check MongoDB status
sudo systemctl status mongod
# Or check if MongoDB Atlas IP is whitelisted
```

**Email Not Sending**

```bash
# Verify Gmail app password
# Check if 2FA is enabled
# Ensure correct SMTP settings
```

**Google OAuth Not Working**

```bash
# Verify client ID and secret
# Check authorized redirect URIs
# Ensure Google+ API is enabled
```

**CORS Issues**

```bash
# Check frontend URL in backend .env
# Verify CORS configuration in backend
# Ensure proper API URL in frontend .env
```

## 🧪 Testing

### Backend Testing

```bash
cd Hard_Backend_master/Hard-Backend-master
npm test
```

### Frontend Testing

```bash
cd Hard_frontend_master/Hard-frontend-master
npm test
```

## 📝 API Documentation

For detailed API documentation with request/response examples, visit:

- Development: `http://localhost:5000/api-docs`
- Production: `https://yourdomain.com/api-docs`

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Add tests for new functionality
5. Ensure all tests pass
6. Commit your changes (`git commit -m 'Add some amazing feature'`)
7. Push to the branch (`git push origin feature/amazing-feature`)
8. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Authors

- **Your Name** - _Initial work_ - [YourGitHub](https://github.com/yourusername)

## 🙏 Acknowledgments

- Inspired by Medium's clean design
- Built with modern React and Node.js best practices
- Security patterns from OWASP guidelines
- UI/UX patterns from leading design systems

## 📧 Support

If you have any questions or need help, please open an issue on GitHub or contact:

- Email: your-email@example.com
- GitHub: [@yourusername](https://github.com/yourusername)
