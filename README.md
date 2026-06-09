# Digital Garage - Comprehensive Garage Management System

A modern, full-stack garage management system built with React, Node.js, and PostgreSQL. Designed to streamline all aspects of garage operations including vehicle management, service scheduling, customer relations, billing, and analytics.

## 🚀 Features

- **Vehicle Inventory Management** - Track all vehicles in the garage with detailed specifications
- **Service Scheduling** - Manage appointments and service bookings
- **Customer Management** - Maintain customer profiles and history
- **Billing & Invoicing** - Generate invoices and manage payments
- **Service History Tracking** - Complete maintenance records for each vehicle
- **Parts Inventory** - Manage spare parts stock and ordering
- **Employee Management** - Track staff assignments and performance
- **Reports & Analytics** - Generate insights and performance metrics
- **User Authentication** - Secure login system with role-based access control

## 🛠️ Tech Stack

### Frontend
- React 18+
- TypeScript
- Redux Toolkit (State Management)
- Tailwind CSS (Styling)
- Axios (HTTP Client)

### Backend
- Node.js
- Express.js
- PostgreSQL
- Sequelize ORM
- JWT Authentication
- Joi Validation

### DevOps & Tools
- Docker & Docker Compose
- Git
- ESLint & Prettier
- Jest (Testing)

## 📋 Project Structure

```
digital-garage/
├── frontend/                 # React TypeScript application
│   ├── src/
│   │   ├── components/      # Reusable React components
│   │   ├── pages/           # Page components
│   │   ├── services/        # API services
│   │   ├── store/           # Redux store
│   │   ├── styles/          # Global styles
│   │   └── App.tsx
│   ├── package.json
│   └── Dockerfile
│
├── backend/                  # Express.js API server
│   ├── src/
│   │   ├── controllers/     # Route controllers
│   │   ├── models/          # Database models
│   │   ├── routes/          # API routes
│   │   ├── middleware/      # Custom middleware
│   │   ├── services/        # Business logic
│   │   ├── validators/      # Input validation
│   │   ├── config/          # Configuration files
│   │   └── app.js
│   ├── migrations/          # Database migrations
│   ├── seeders/            # Database seeders
│   ├── package.json
│   └── Dockerfile
│
├── database/
│   └── schema.sql          # Database schema
│
├── docker-compose.yml      # Docker Compose configuration
├── .gitignore
└── README.md
```

## 🚀 Quick Start

### Prerequisites
- Node.js 16+
- PostgreSQL 12+
- Docker (optional)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/mysticportfolio/digital-garage.git
cd digital-garage
```

2. **Using Docker Compose (Recommended)**
```bash
docker-compose up -d
```

3. **Manual Setup**

#### Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# Update .env with your database credentials
npm run migrate
npm run seed
npm start
```

#### Frontend Setup
```bash
cd frontend
npm install
cp .env.example .env
# Update .env with API URL
npm start
```

## 📚 API Documentation

### Authentication
```
POST /api/auth/login
POST /api/auth/register
POST /api/auth/logout
GET /api/auth/profile
```

### Vehicles
```
GET /api/vehicles
POST /api/vehicles
GET /api/vehicles/:id
PUT /api/vehicles/:id
DELETE /api/vehicles/:id
```

### Services
```
GET /api/services
POST /api/services
GET /api/services/:id
PUT /api/services/:id
DELETE /api/services/:id
```

### Customers
```
GET /api/customers
POST /api/customers
GET /api/customers/:id
PUT /api/customers/:id
DELETE /api/customers/:id
```

### Invoices
```
GET /api/invoices
POST /api/invoices
GET /api/invoices/:id
PUT /api/invoices/:id
DELETE /api/invoices/:id
```

### Parts
```
GET /api/parts
POST /api/parts
GET /api/parts/:id
PUT /api/parts/:id
DELETE /api/parts/:id
```

### Employees
```
GET /api/employees
POST /api/employees
GET /api/employees/:id
PUT /api/employees/:id
DELETE /api/employees/:id
```

### Reports
```
GET /api/reports/revenue
GET /api/reports/services
GET /api/reports/customers
```

## 🔐 Environment Variables

### Backend (.env)
```
NODE_ENV=development
PORT=5000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=digital_garage
DB_USER=postgres
DB_PASSWORD=your_password
JWT_SECRET=your_jwt_secret
JWT_EXPIRY=7d
```

### Frontend (.env)
```
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_ENV=development
```

## 🧪 Testing

```bash
# Backend tests
cd backend
npm test

# Frontend tests
cd frontend
npm test
```

## 📦 Database Schema

The system uses PostgreSQL with the following main tables:
- **users** - System users
- **customers** - Customer information
- **vehicles** - Vehicle inventory
- **services** - Service records
- **invoices** - Billing information
- **parts** - Spare parts inventory
- **employees** - Staff members
- **service_history** - Service tracking
- **invoiceItems** - Line items for invoices

## 🚀 Deployment

### Docker Deployment
```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### Manual Deployment
Refer to deployment documentation (coming soon)

## 📝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Support

For support, email support@digitalgarage.com or open an issue on GitHub.

## 👥 Team

- **Project Lead**: mysticportfolio
- **Contributors**: To be updated

## 🗺️ Roadmap

- [ ] Mobile app (React Native)
- [ ] Advanced analytics dashboard
- [ ] SMS notifications
- [ ] Email notifications
- [ ] Multi-branch support
- [ ] Integration with payment gateways
- [ ] API rate limiting
- [ ] Audit logs

---

**Made with ❤️ by the Digital Garage Team**
