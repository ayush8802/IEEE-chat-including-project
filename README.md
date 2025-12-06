# IEEE Match Making Platform

A full-stack application for IEEE conference attendees to find research collaborators and relevant sessions through an intelligent matching system.

## 📁 Project Structure

```
ieee match making/
├── backend/              # Express.js API server
│   ├── src/
│   │   ├── config/      # Configuration files
│   │   ├── controllers/ # Business logic
│   │   ├── middleware/  # Express middleware
│   │   ├── routes/      # API routes
│   │   ├── services/    # External services
│   │   ├── utils/       # Utility functions
│   │   └── server.js    # Server entry point
│   ├── package.json
│   ├── railway.json
│   └── .env.example
│
├── frontend/            # React application
│   ├── public/         # Static assets
│   ├── src/
│   │   ├── components/ # Reusable components
│   │   ├── config/     # Configuration
│   │   ├── contexts/   # React contexts
│   │   ├── data/       # Static data
│   │   ├── pages/      # Page components
│   │   ├── services/   # API services
│   │   ├── styles/     # CSS files
│   │   ├── utils/      # Utilities
│   │   ├── App.js      # Main app component
│   │   └── index.js    # Entry point
│   ├── package.json
│   ├── railway.json
│   └── .env.example
│
└── README.md           # This file
```

## 🚀 Quick Start

### Prerequisites

- Node.js >= 18.x
- npm >= 9.x
- Supabase account (for database and authentication)

### Backend Setup

1. Navigate to backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create `.env` file from example:
   ```bash
   copy .env.example .env  # Windows
   # or
   cp .env.example .env    # Mac/Linux
   ```

4. Edit `.env` and add your Supabase credentials:
   ```env
   PORT=5000
   NODE_ENV=development
   
   SUPABASE_URL=your_supabase_url_here
   SUPABASE_ANON_KEY=your_supabase_anon_key_here
   SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key_here
   
   FRONTEND_URL=http://localhost:3000
   WEBHOOK_URL=
   ```

5. Start the development server:
   ```bash
   npm run dev
   ```

   The backend will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create `.env` file from example:
   ```bash
   copy .env.example .env  # Windows
   # or
   cp .env.example .env    # Mac/Linux
   ```

4. Edit `.env` and add your configuration:
   ```env
   REACT_APP_SUPABASE_URL=your_supabase_url_here
   REACT_APP_SUPABASE_ANON_KEY=your_supabase_anon_key_here
   REACT_APP_API_URL=http://localhost:5000/api/v1
   ```

5. Start the development server:
   ```bash
   npm run dev
   ```

   The frontend will run on `http://localhost:3000`

## 🚂 Railway Deployment

This project is configured for deployment on Railway with separate services for backend and frontend.

### Backend Deployment

1. Create a new Railway project for the backend
2. Connect your GitHub repository
3. Set the root directory to `/backend`
4. Add environment variables in Railway dashboard:
   - `SUPABASE_URL`
   - `SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `FRONTEND_URL` (your frontend Railway URL)
   - `NODE_ENV=production`
   - `WEBHOOK_URL` (optional)

5. Railway will automatically detect `railway.json` and deploy

### Frontend Deployment

1. Create a new Railway project for the frontend
2. Connect your GitHub repository
3. Set the root directory to `/frontend`
4. Add environment variables in Railway dashboard:
   - `REACT_APP_SUPABASE_URL`
   - `REACT_APP_SUPABASE_ANON_KEY`
   - `REACT_APP_API_URL` (your backend Railway URL + /api/v1)

5. Railway will automatically detect `railway.json` and deploy

## 📚 API Documentation

### Base URL
- Development: `http://localhost:5000/api/v1`
- Production: `https://your-backend.up.railway.app/api/v1`

### Endpoints

#### Health Check
```
GET /api/v1/health
```
Returns server status.

#### Save Questionnaire
```
POST /api/v1/questionnaire/save
Authorization: Bearer <token>
Content-Type: application/json

{
  "answers": {
    "role": "Student",
    "affiliation": "MIT",
    ...
  }
}
```

#### Get Questionnaire
```
GET /api/v1/questionnaire/me
Authorization: Bearer <token>
```

## 🏗️ Architecture

### Backend

- **Express.js** - Web framework
- **Supabase** - Database and authentication
- **Configuration** - Centralized config with validation
- **Error Handling** - Global error middleware with consistent responses
- **Logging** - Structured logging with different levels
- **Validation** - Request validation middleware
- **Controllers** - Separated business logic
- **Services** - External service integrations (webhooks)

### Frontend

- **React** - UI library
- **React Router** - Client-side routing
- **Axios** - HTTP client with interceptors
- **Context API** - Global state management (Auth)
- **Error Boundaries** - Graceful error handling
- **Protected Routes** - Route authentication guards
- **Service Layer** - Centralized API calls
- **Validation** - Form validation utilities

## 🔧 Key Features

### Backend
✅ Centralized configuration with environment validation  
✅ Global error handling with custom ApiError class  
✅ Structured logging (error, warn, info, debug levels)  
✅ Request validation middleware  
✅ Authentication middleware with JWT validation  
✅ Controller/service pattern for clean code  
✅ Webhook integration with retry logic  
✅ Graceful shutdown handling  
✅ CORS configuration  
✅ Railway-ready deployment  

### Frontend
✅ Authentication Context for global auth state  
✅ Protected routes with automatic redirects  
✅ Error boundary for React error catching  
✅ Loading states with reusable spinner  
✅ Centralized API service with interceptors  
✅ Automatic token attachment to requests  
✅ Token refresh on 401 errors  
✅ Retry logic for failed requests  
✅ Form validation utilities  
✅ No hardcoded API URLs  
✅ Railway-ready deployment  

## 🛠️ Development

### Running Tests
```bash
# Backend
cd backend
npm test

# Frontend
cd frontend
npm test
```

### Building for Production
```bash
# Frontend
cd frontend
npm run build
```

## 📝 Environment Variables

### Backend Required
- `SUPABASE_URL` - Supabase project URL
- `SUPABASE_ANON_KEY` - Supabase anonymous key
- `SUPABASE_SERVICE_ROLE_KEY` - Supabase service role key

### Backend Optional
- `PORT` - Server port (default: 5000)
- `NODE_ENV` - Environment (development/production)
- `FRONTEND_URL` - Frontend URL for CORS
- `WEBHOOK_URL` - Webhook endpoint for questionnaire submissions

### Frontend Required
- `REACT_APP_SUPABASE_URL` - Supabase project URL
- `REACT_APP_SUPABASE_ANON_KEY` - Supabase anonymous key
- `REACT_APP_API_URL` - Backend API base URL

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

ISC

## 🆘 Troubleshooting

### Backend Issues

**Error: Missing required environment variables**
- Make sure all required env vars are set in your `.env` file
- Check the `.env.example` for reference

**Port already in use**
- Change the `PORT` in `.env` to a different value

### Frontend Issues

**API calls failing**
- Verify `REACT_APP_API_URL` is set correctly
- Make sure backend is running
- Check browser console for CORS errors

**Authentication not working**
- Verify Supabase credentials are correct
- Check that email confirmation is enabled in Supabase dashboard

## 📞 Support

For issues and questions, please create an issue in the GitHub repository.
