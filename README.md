# D.V.S. Industries Website

A modern, responsive website for D.V.S. Industries, an ISO 9001:2015-certified manufacturing firm.

## 🚀 Quick Start

### Prerequisites
- Node.js 14+ and npm
- MySQL 8.0+

### Backend Setup
1. Navigate to backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment:
   ```bash
   cp .env.example .env
   # Edit .env with your database credentials
   ```

4. Initialize database:
   ```bash
   node initDb.js
   ```

5. Start the server:
   ```bash
   npm start
   ```

### Frontend Setup
1. Navigate to frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start development server:
   ```bash
   npm start
   ```

## 🏗 Project Structure

### Backend
```
backend/
├── config/          # Configuration files
├── controllers/     # Request handlers
├── models/          # Database models
├── routes/          # API routes
├── server.js        # Entry point
└── database.sql     # Database schema
```

### Frontend
```
frontend/
├── public/          # Static files
└── src/
    ├── assets/      # Images and media
    ├── components/  # Reusable UI components
    ├── pages/       # Page components
    └── styles/      # CSS files
```

## 🔧 API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| /api/contact | POST | Submit contact form |
| /api/products | GET | Get all products |
| /api/about | GET | Get company info |
| /api/achievements | GET | Get achievements |

## 🎨 Features

- Responsive design using Bootstrap 5
- Modern React components
- Contact form with email notifications
- Product showcase
- Company achievements timeline
- Quality certifications display
- Image optimization
- SEO-friendly

## 🚀 Deployment

1. Build frontend:
   ```bash
   cd frontend
   npm run build
   ```

2. Deploy frontend to Netlify
3. Deploy backend to Render/Railway
4. Configure environment variables on hosting platforms

## 📝 License

Copyright © 2025 D.V.S. Industries