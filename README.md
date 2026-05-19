# 💊 Ewon Medicare — Full-Stack Application

A complete medicine e-commerce platform built with **Spring Boot** (backend) and **React + Vite** (frontend).

---

## 📁 Project Structure

```
evon-medicare/
├── backend/
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/evon/medicare/
│       │   ├── MedicareApplication.java
│       │   ├── config/         SecurityConfig.java
│       │   ├── controller/     ProductController, OrderController, AuthController, PaymentController
│       │   ├── dto/            ProductDTO, OrderDTO, AuthDTO, RazorpayDTO
│       │   ├── entity/         Product, Order, OrderItem, User
│       │   ├── exception/      GlobalExceptionHandler, ResourceNotFoundException, BadRequestException
│       │   ├── repository/     ProductRepository, OrderRepository, UserRepository
│       │   ├── security/       JwtUtil, JwtAuthFilter, CustomUserDetailsService
│       │   └── service/        ProductService, OrderService, AuthService, PaymentService
│       └── resources/
│           └── application.properties
├── frontend/
│   ├── index.html
│   ├── vite.config.js
│   ├── package.json
│   ├── .env
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       ├── components/     Header, CartDrawer, ProductCard
│       ├── hooks/          useAuth.jsx, useCart.jsx
│       ├── pages/          HomePage, LoginPage, RegisterPage, AdminPage, OrderSuccessPage
│       └── services/       api.js
├── PROJECT_STATE.md
├── COMPLETED_TASKS.md
├── NEXT_TASK.md
└── BUGS.md
```

---

## ⚙️ Prerequisites

| Tool | Version |
|------|---------|
| Java | 17+ |
| Maven | 3.8+ |
| MySQL | 8.0+ |
| Node.js | 18+ |
| npm | 9+ |

---

## 🗄️ Database Setup

```sql
-- MySQL (auto-created by Spring Boot if user has permissions)
CREATE DATABASE IF NOT EXISTS ewon_medicare;
```

**Configure credentials** in `backend/src/main/resources/application.properties`:
```properties
spring.datasource.username=root
spring.datasource.password=your_password
```

---

## 🚀 Run the Backend (Spring Boot)

```bash
cd backend

# Option 1: Maven wrapper
./mvnw spring-boot:run

# Option 2: Maven installed
mvn spring-boot:run

# Option 3: Build JAR then run
mvn clean package -DskipTests
java -jar target/medicare-1.0.0.jar
```

Backend starts at: **http://localhost:8080**

### Seed Sample Products
After starting backend, visit once to load sample data:
```
GET http://localhost:8080/api/products/init
```

---

## 🎨 Run the Frontend (React + Vite)

```bash
cd frontend

npm install
npm run dev
```

Frontend starts at: **http://localhost:5173**

---

## 🔗 How Frontend Connects to Backend

The Vite dev server proxies `/api/*` requests to `http://localhost:8080` automatically via `vite.config.js`:

```js
proxy: {
  '/api': { target: 'http://localhost:8080', changeOrigin: true }
}
```

Axios base URL is set in `frontend/.env`:
```
VITE_API_BASE_URL=http://localhost:8080
```

---

## 🔑 REST API Reference

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login, returns JWT |

### Products
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/products` | Public | List all / by category |
| GET | `/api/products/{id}` | Public | Get one product |
| POST | `/api/products` | Admin | Create product |
| PUT | `/api/products/{id}` | Admin | Update product |
| DELETE | `/api/products/{id}` | Admin | Delete product |
| GET | `/api/products/init` | Public | Seed sample data |

### Orders
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/orders` | Public | Place order |
| GET | `/api/orders` | Admin | List all orders |
| GET | `/api/orders/{orderId}` | Public | Get order by ID |

### Payment
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/payment/create-order` | Create Razorpay order |

---

## 👨‍💼 Create Admin User

1. Register normally via the app or API
2. Run this SQL to promote to admin:
```sql
UPDATE users SET role = 'ADMIN' WHERE email = 'your@email.com';
```
3. Login again — you'll see the Admin panel link in the header.

---

## 💳 Razorpay Setup (Optional)

1. Get API keys from https://dashboard.razorpay.com
2. Update `application.properties`:
```properties
razorpay.key.id=rzp_test_XXXXXXXXXXXXXXXX
razorpay.key.secret=YOUR_SECRET_KEY
```

---

## 📦 Create a ZIP of the Project

```bash
# From the parent directory containing evon-medicare/
zip -r evon-medicare.zip evon-medicare/ \
  --exclude "*/node_modules/*" \
  --exclude "*/.git/*" \
  --exclude "*/target/*"
```

---

## 🏗️ Production Build

### Backend
```bash
cd backend
mvn clean package -DskipTests
# Deploy target/medicare-1.0.0.jar to server
```

### Frontend
```bash
cd frontend
npm run build
# Deploy dist/ folder to Nginx/Apache or CDN
```

Update `VITE_API_BASE_URL` in `.env` to your production backend URL before building.
