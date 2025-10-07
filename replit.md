# ScanFeast - Campus Dining QR Order System

## Overview

ScanFeast is a digital ordering platform for campus dining halls that allows students to scan QR codes at tables, browse menus, place orders, and track their meals in real-time. The system eliminates physical queues by enabling contactless ordering and payment through a mobile-optimized web interface.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack**: React 18 with TypeScript, using Vite as the build tool and development server. The UI leverages shadcn/ui components built on Radix UI primitives with Tailwind CSS for styling.

**Routing**: Client-side routing implemented with Wouter for lightweight navigation between pages (landing, menu, cart, order tracking, order history, admin dashboard).

**State Management**: TanStack Query (React Query) handles all server state management, with local state managed via React hooks. Cart data is persisted in sessionStorage for continuity across page navigation.

**Component Architecture**: Page-based structure with shared UI components from shadcn/ui. Custom components include bottom navigation, item detail modals, and QR code modals. The design follows a mobile-first approach with responsive layouts.

### Backend Architecture

**Framework**: Express.js server with TypeScript running in ESM module mode. The server handles both API routes and serves the Vite-built frontend in production.

**API Design**: RESTful API pattern with routes organized by domain:
- `/api/auth/*` - Authentication and user management
- `/api/menu` - Menu item queries
- `/api/orders/*` - Order creation and tracking
- `/api/admin/*` - Administrative functions

**Middleware Stack**: 
- Body parsing with JSON verification for raw body access
- Request logging middleware for API endpoints
- Session middleware using connect-pg-simple for PostgreSQL session storage
- Authentication middleware using Passport.js with OpenID Connect

**Authentication Strategy**: Replit Auth integration using OpenID Connect (OIDC) strategy. User sessions are stored in PostgreSQL with a 7-day TTL. Authentication flow includes user profile completion during first login (college ID and phone number).

### Data Architecture

**ORM**: Drizzle ORM with PostgreSQL dialect, configured to use Neon serverless PostgreSQL via WebSocket connections.

**Database Schema**:
- `sessions` - Session storage for user authentication
- `users` - User profiles with Replit OIDC integration (email, name, profile image, college ID, phone)
- `menuItems` - Food items with categories (breakfast, lunch, dinner, snacks, beverages), pricing, descriptions, images, and availability
- `orders` - Order records with status tracking (placed, preparing, ready, completed, cancelled), table numbers, payment methods, and totals
- `orderItems` - Line items for orders with quantities, customizations, and special instructions

**Schema Validation**: Drizzle Zod integration provides runtime validation schemas derived from database schema definitions.

**Data Access Layer**: Storage abstraction pattern with `IStorage` interface implemented by `DatabaseStorage` class. This provides methods for CRUD operations on users, menu items, and orders with proper type safety.

### External Dependencies

**Database**: Neon Serverless PostgreSQL accessed via `@neondatabase/serverless` package with WebSocket support for serverless environments.

**Authentication Provider**: Replit OpenID Connect (OIDC) service for user authentication and profile management.

**UI Component Library**: Radix UI primitives for accessible, unstyled components with shadcn/ui configuration and Tailwind CSS theming.

**Development Tools**:
- Replit-specific plugins for development (cartographer, dev-banner, runtime-error-modal)
- Vite for fast development and optimized production builds
- ESBuild for server bundling

**Session Store**: PostgreSQL-backed sessions via `connect-pg-simple` with automatic table management.

**Validation**: Zod for runtime type validation, integrated with React Hook Form via `@hookform/resolvers`.

**Date Handling**: date-fns library for date formatting and manipulation.