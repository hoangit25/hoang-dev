# 🛒 E-Commerce Fullstack System

A full-stack e-commerce platform consisting of three independent applications: Backend API, Customer Storefront, and Admin Dashboard. The system provides essential e-commerce features, authentication, payment integration, real-time communication, and administrative management.

## 🌐 Live Demo

The project is deployed on both Vercel and a self-hosted Ubuntu Linux environment.

| Application | Deployment Platform | Live Demo |
|---|---|---|
| Customer Storefront | Vercel and Ubuntu + Cloudflare Tunnel | [View Demo](https://frontend-shop-gamma.vercel.app/) |
| Admin Dashboard | Vercel and Ubuntu + Cloudflare Tunnel | [View Demo](https://admin-managerment.vercel.app/admin) 
Account admin demo : username:hoangfnguyen01072005@gmail.com , password:Hoang1725@ |
| Backend API | Ubuntu + Cloudflare Tunnel|

## 🚀 Project Repositories

The system is organized into three independent repositories:

| Component | Repository | Description |
|---|---|---|
| Backend API | [backend-shop](https://github.com/hoangit25/backend-shop) | RESTful API built with Node.js and TypeScript. |
| Customer Frontend | [Frontend-shop](https://github.com/hoangit25/Frontend-shop) | Customer-facing shopping interface built with React and TypeScript. |
| Admin Dashboard | [Admin-fullstack](https://github.com/hoangit25/Admin-fullstack) | Administrative interface for managing users, products, orders, and system operations. |

## ✨ Key Features

### Customer Storefront
- User authentication and authorization.
- Product browsing, searching, and filtering.
- Shopping cart and order management.
- VNPay sandbox payment integration.
- Real-time chat using Socket.IO.
- Responsive user interface.

### Admin Dashboard
- User and role management.
- Product and category management.
- Order and payment management.
- Dashboard statistics and business summaries.
- Real-time communication and support management.

### Backend API
- RESTful API architecture.
- Authentication using Access Token and Refresh Token.
- Refresh Token rotation and session management.
- Role-based access control.
- Product, inventory, cart, and order management.
- VNPay payment gateway integration.
- Real-time communication using Socket.IO.
- Cloudinary image and media management.

## 🛠️ Technology Stack

**Languages**
- TypeScript
- JavaScript

**Frontend**
- React.js
- Vite
- Tailwind CSS v4
- TanStack Query
- Axios
- React Router
- Socket.IO Client

**Backend**
- Node.js
- Express.js
- TypeScript
- MongoDB
- Mongoose
- Socket.IO
- Cloudinary
- VNPay Sandbox

**DevOps & Deployment**
- Docker
- Docker Compose
- Nginx
- Ubuntu Linux
- Cloudflare Quick Tunnel
- Vercel
- Git & GitHub

## 🐳 Infrastructure & Deployment

The application is deployed using two approaches:

### 1. Vercel Deployment
- Deploying frontend applications on Vercel.
- Connecting frontend applications to the backend API.
- Managing environment variables for deployment.

### 2. Self-hosted Deployment
- Operating system: Ubuntu Linux.
- Containerization using Docker and Docker Compose.
- Nginx reverse proxy for routing requests between services.
- Cloudflare Quick Tunnel for public access without configuring a traditional domain.
- MongoDB Atlas for database hosting.

**Deployment Architecture:**

```text
                Internet
                   |
           Cloudflare Quick Tunnel
                   |
              Nginx Proxy
                   |
        +----------+----------+
        |                     |
   Frontend Service      Backend API
        |                     |
   React Application     Node.js / Express
                              |
                    +---------+---------+
                    |                   |
                MongoDB Atlas       Cloudinary
```

## 📌 Notes

- Vercel provides independently accessible frontend deployments.
- Ubuntu deployment demonstrates containerized self-hosting and reverse proxy configuration.
- Cloudflare Quick Tunnel provides temporary public URLs. The URLs may change when the tunnel is restarted.
- MongoDB Atlas is used as the external database service.

## 👨‍💻 Developer

GitHub: [hoangit25](https://github.com/hoangit25)
