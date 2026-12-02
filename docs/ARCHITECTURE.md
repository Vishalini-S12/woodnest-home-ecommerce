
# WoodNest Home - System Architecture

## 1. Architecture Overview

WoodNest Home follows a client-server architecture.

The frontend communicates with the backend through REST APIs. The backend processes business logic and communicates with PostgreSQL and external services.

## 2. Technology Components

### Frontend
- Next.js
- Tailwind CSS
- Responsive customer storefront
- Admin dashboard

### Backend
- Node.js
- Express.js
- REST API
- JWT authentication
- Zod validation

### Database
- PostgreSQL
- Prisma ORM

### External Services
- Razorpay for payments
- Cloudinary for image storage
- Resend for email notifications

## 3. Application Request Flow

1. Customer interacts with the frontend.
2. Frontend sends an API request to the backend.
3. Backend validates the request.
4. Backend processes business logic.
5. Backend reads or updates database records.
6. Backend sends a response to the frontend.

## 4. Deployment Plan

- Frontend: Vercel
- Backend: Render
- Database: Neon PostgreSQL

## 5. Architecture Principle

The frontend, backend, and database are maintained as separate layers to improve maintainability, scalability, and security.
