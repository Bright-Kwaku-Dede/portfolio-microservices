# DevPortfolio Microservices Architecture

A complete microservices-based portfolio management system built with Node.js, featuring authentication, project management, blogging, contact forms, user profiles, and analytics.

## 🏗️ System Architecture

\\\
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend (Next.js)                       │
│                     http://localhost:3000                         │
└────────────┬────────────────────────────────────────────────────┘
             │
             │ HTTP/REST API
             │
┌────────────▼─────────────────────────────────────────────────────┐
│                         API Gateway / NGINX                       │
│                     (Load Balancer - Optional)                    │
└─┬──────┬──────┬──────┬──────┬──────────────────────────────────┘
  │      │      │      │      │
  │      │      │      │      │
┌─▼──────▼──────▼──────▼──────▼──────────────────────────────────┐
│                    Microservices Layer                           │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────┐  ┌─────────────────┐  ┌────────────────┐ │
│  │  Auth Service   │  │ Project Service │  │  Blog Service  │ │
│  │   Port: 3001    │  │   Port: 3003    │  │  Port: 3004    │ │
│  │   PostgreSQL    │  │    MongoDB      │  │   MongoDB      │ │
│  └────────┬────────┘  └────────┬────────┘  └────────┬───────┘ │
│           │                    │                     │          │
│  ┌────────▼────────┐  ┌───────▼──────────┐ ┌───────▼────────┐ │
│  │ Contact Service │  │ Profile Service  │ │ Analytics Svc  │ │
│  │   Port: 3005    │  │   Port: 5000     │ │  Port: 3006    │ │
│  │   PostgreSQL    │  │   PostgreSQL     │ │     Redis      │ │
│  └─────────────────┘  └──────────────────┘ └────────────────┘ │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
                              │
                              │
┌─────────────────────────────▼─────────────────────────────────┐
│                      Data Layer                                │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │  PostgreSQL  │  │   MongoDB    │  │    Redis     │       │
│  │              │  │              │  │              │       │
│  │ • auth_db    │  │ • project_db │  │ • Analytics  │       │
│  │ • contact_db │  │ • blog_db    │  │ • Caching    │       │
│  │ • profile_db │  │              │  │              │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
│                                                                │
└────────────────────────────────────────────────────────────────┘
\\\

## 🎯 Services Overview

### 1. Auth Service (Port 3001)
**Database:** PostgreSQL  
**Repository:** [auth-service](https://github.com/bright-kwaku-dede/auth-service)

**Responsibilities:**
- User registration and login
- JWT token generation and validation
- Password reset
- Email verification
- User authentication

**Key Endpoints:**
- \POST /api/auth/register\
- \POST /api/auth/login\
- \POST /api/auth/forgot-password\
- \GET /api/auth/profile\

---

### 2. Project Service (Port 3003)
**Database:** MongoDB  
**Repository:** [project-service](https://github.com/bright-kwaku-dede/project-service)

**Responsibilities:**
- Project CRUD operations
- Technology stack management
- Project categorization
- Featured projects
- Search functionality

**Key Endpoints:**
- \GET /api/projects\
- \POST /api/projects\
- \PUT /api/projects/:id\
- \DELETE /api/projects/:id\

---

### 3. Blog Service (Port 3004)
**Database:** MongoDB  
**Repository:** [blog-service](https://github.com/bright-kwaku-dede/blog-service)

**Responsibilities:**
- Blog post management
- Categories and tags
- SEO-friendly slugs
- Draft/published status
- Reading time calculation

**Key Endpoints:**
- \GET /api/blogs\
- \POST /api/blogs\
- \GET /api/blogs/:slug\
- \PUT /api/blogs/:id\

---

### 4. Contact Service (Port 3005)
**Database:** PostgreSQL  
**Repository:** [contact-service](https://github.com/yourusername/contact-service)

**Responsibilities:**
- Contact form submissions
- Email notifications
- Message management
- Spam prevention
- Status tracking

**Key Endpoints:**
- \POST /api/contact/send\
- \GET /api/contact/messages\
- \PATCH /api/contact/messages/:id/status\

---

### 5. Profile Service (Port 5000)
**Database:** PostgreSQL  
**Repository:** [profile-service](https://github.com/yourusername/profile-service)

**Responsibilities:**
- User profile management
- Skills and expertise
- Work experience
- Education history
- Social links

**Key Endpoints:**
- \GET /api/profile\
- \PUT /api/profile\
- \POST /api/profile/skills\
- \POST /api/profile/experience\

---

### 6. Analytics Service (Port 3006)
**Database:** Redis  
**Repository:** [analytics-service](https://github.com/yourusername/analytics-service)

**Responsibilities:**
- Page view tracking
- User activity monitoring
- Real-time analytics
- Popular content tracking
- Performance metrics

**Key Endpoints:**
- \POST /api/analytics/track\
- \GET /api/analytics/stats\
- \GET /api/analytics/popular\

---

## 🛠️ Technology Stack

### Backend
- **Runtime:** Node.js v18+
- **Framework:** Express.js
- **Authentication:** JWT (JSON Web Tokens)
- **Validation:** express-validator

### Databases
- **PostgreSQL:** Auth, Contact, Profile services
- **MongoDB:** Project, Blog services
- **Redis:** Analytics, Caching

### Security
- Helmet (HTTP headers)
- CORS
- Rate limiting
- Input validation
- Password hashing (bcrypt)

### Frontend
- **Framework:** Next.js 14
- **Styling:** Tailwind CSS
- **State Management:** React Context / Redux (optional)

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v14+)
- PostgreSQL (v12+)
- MongoDB (v4.4+)
- Redis (v6+)
- npm or yarn

### Local Development Setup

1. **Clone all repositories:**
\\\ash
git clone https://github.com/yourusername/auth-service.git
git clone https://github.com/yourusername/project-service.git
git clone https://github.com/yourusername/blog-service.git
git clone https://github.com/yourusername/contact-service.git
git clone https://github.com/yourusername/profile-service.git
git clone https://github.com/yourusername/analytics-service.git
git clone https://github.com/yourusername/frontend.git
\\\

2. **Install dependencies for each service:**
\\\ash
cd auth-service && npm install
cd ../project-service && npm install
cd ../blog-service && npm install
cd ../contact-service && npm install
cd ../profile-service && npm install
cd ../analytics-service && npm install
cd ../frontend && npm install
\\\

3. **Set up databases:**
\\\sql
-- PostgreSQL
CREATE DATABASE auth_db;
CREATE DATABASE contact_db;
CREATE DATABASE profile_db;
\\\

\\\ash
# MongoDB (automatically creates databases)
mongod --dbpath /path/to/data

# Redis
redis-server
\\\

4. **Configure environment variables:**
Copy \.env.example\ to \.env\ in each service and fill in your values.

5. **Start all services:**
\\\ash
# Terminal 1 - MongoDB
mongod --dbpath C:\\data\\db

# Terminal 2 - Redis
redis-server

# Terminal 3 - Auth Service
cd auth-service && npm start

# Terminal 4 - Project Service
cd project-service && npm start

# Terminal 5 - Blog Service
cd blog-service && npm start

# Terminal 6 - Contact Service
cd contact-service && npm start

# Terminal 7 - Profile Service
cd profile-service && npm start

# Terminal 8 - Analytics Service
cd analytics-service && npm start

# Terminal 9 - Frontend
cd frontend && npm run dev
\\\

6. **Access the application:**
- Frontend: http://localhost:3000
- Auth Service: http://localhost:3001
- Project Service: http://localhost:3003
- Blog Service: http://localhost:3004
- Contact Service: http://localhost:3005
- Profile Service: http://localhost:5000
- Analytics Service: http://localhost:3006

---

## 🔐 Security Features

- **Authentication:** JWT-based authentication with refresh tokens
- **Authorization:** Role-based access control (RBAC)
- **Rate Limiting:** Prevents abuse and DDoS attacks
- **Input Validation:** All inputs validated and sanitized
- **SQL Injection Prevention:** Parameterized queries
- **XSS Protection:** Input sanitization and CSP headers
- **CORS:** Configured for specific origins
- **HTTPS:** SSL/TLS encryption in production

---

## 📊 Database Design

### PostgreSQL (Relational Data)
- **auth_db:** Users, roles, permissions
- **contact_db:** Contact messages, status tracking
- **profile_db:** User profiles, skills, experience, education

### MongoDB (Document Store)
- **project_db:** Projects with flexible schema
- **blog_db:** Blog posts, tags, categories

### Redis (Cache & Analytics)
- Session storage
- Real-time analytics
- Page view counters
- Rate limiting data

---

## 🚢 Deployment

### Option 1: Railway
Each service deployed separately with automatic HTTPS and database hosting.

### Option 2: Render
Similar to Railway with free tier options.

### Option 3: Docker Compose
All services containerized and orchestrated together.

### Option 4: Kubernetes
Production-grade orchestration with auto-scaling and load balancing.

---

## 📈 Monitoring & Logging

- **Application Logs:** Winston/Morgan
- **Error Tracking:** Sentry (optional)
- **Performance Monitoring:** New Relic / DataDog (optional)
- **Analytics:** Built-in Analytics Service

---

## 🧪 Testing

Each service includes:
- Unit tests
- Integration tests
- API endpoint tests

\\\ash
npm test
\\\

---

## 📝 API Documentation

Full API documentation available at:
- Postman Collection: [Link]
- Swagger/OpenAPI: [Link]

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (\git checkout -b feature/amazing-feature\)
3. Commit your changes (\git commit -m 'Add amazing feature'\)
4. Push to the branch (\git push origin feature/amazing-feature\)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your Profile](https://linkedin.com/in/yourprofile)
- Portfolio: [yourwebsite.com](https://yourwebsite.com)

---

## ⭐ Show Your Support

Give a ⭐️ if this project helped you learn microservices architecture!

---

## 🙏 Acknowledgments

- Inspiration from modern microservices patterns
- Node.js and Express.js communities
- Database communities (PostgreSQL, MongoDB, Redis)
