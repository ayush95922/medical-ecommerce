# PROJECT_STATE.md
_Last updated: 2026-05-07_

## Project: Ewon Medicare – Full-Stack Medicine E-Commerce

### Original Stack (converted from)
- Node.js + Express backend
- MongoDB database
- Vanilla JS / HTML frontend

### Current Architecture

#### Backend — Spring Boot 3.3
| Layer | Package | Files |
|---|---|---|
| Entity | `com.evon.medicare.entity` | Product, Order, OrderItem, User |
| Repository | `com.evon.medicare.repository` | ProductRepository, OrderRepository, UserRepository |
| DTO | `com.evon.medicare.dto` | ProductDTO, OrderDTO, AuthDTO, RazorpayDTO |
| Service | `com.evon.medicare.service` | ProductService, OrderService, AuthService, PaymentService |
| Controller | `com.evon.medicare.controller` | ProductController, OrderController, AuthController, PaymentController |
| Security | `com.evon.medicare.security` | JwtUtil, JwtAuthFilter, CustomUserDetailsService |
| Config | `com.evon.medicare.config` | SecurityConfig |
| Exception | `com.evon.medicare.exception` | GlobalExceptionHandler, ResourceNotFoundException, BadRequestException |

**Database:** MySQL (configurable via `application.properties`)
**Auth:** Spring Security + JWT (jjwt 0.12.3)
**ORM:** Spring Data JPA + Hibernate

#### Frontend — React + Vite
| Layer | Path |
|---|---|
| Pages | HomePage, LoginPage, RegisterPage, AdminPage, OrderSuccessPage |
| Components | Header, CartDrawer, ProductCard |
| Hooks | useAuth (AuthContext), useCart (CartContext) |
| Services | api.js (Axios + interceptors) |
| CSS | Per-component + global index.css |

**Routing:** React Router v6  
**HTTP:** Axios with JWT interceptor  
**Toast:** react-toastify  
**Icons:** @fortawesome/react-fontawesome

### Integration Status
- ✅ Frontend → Backend via Axios (`/api/*`)
- ✅ Vite proxy configured (dev: port 5173 → 8080)
- ✅ CORS configured in Spring Security
- ✅ JWT passed via `Authorization: Bearer <token>`
- ✅ Admin routes protected (`/admin` frontend + `ROLE_ADMIN` backend)

### Current Progress
**COMPLETE** — Full working application ready to run.
