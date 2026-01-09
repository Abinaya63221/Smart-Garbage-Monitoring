# Smart Waste Monitoring System

## Overview

This is an IoT-based Smart Garbage Monitoring System designed for corporation office usage. The application simulates 10 smart garbage bins with real-time monitoring, interactive dashboards, map visualization, and AI-based prediction logic for bin fill times. The system provides critical alerts when bins reach capacity and supports garbage collection tracking.

Key features:
- Real-time bin status monitoring with simulated IoT sensor data
- Interactive map visualization using Leaflet
- Analytics dashboard with charts and metrics
- AI-based fill time predictions using rule-based logic
- Critical alert system for full bins (SMS simulation)
- Automatic bin reset after collection

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: TanStack React Query for server state with automatic polling (5-second intervals for dashboard, 2-second for detail views)
- **Styling**: Tailwind CSS with custom dark theme optimized for IoT dashboards
- **UI Components**: shadcn/ui component library with Radix UI primitives
- **Animations**: Framer Motion for smooth transitions
- **Charts**: Recharts for analytics visualizations
- **Maps**: React-Leaflet for geospatial bin visualization
- **Build Tool**: Vite with path aliases (@/ for client/src, @shared/ for shared)

### Backend Architecture
- **Runtime**: Node.js with Express
- **Language**: TypeScript with ESM modules
- **API Pattern**: RESTful endpoints under /api prefix
- **Simulation Engine**: Server-side interval (5 seconds) that updates bin fill levels, simulating IoT sensor readings with variable fill rates and peak time logic

### Data Storage
- **Database**: PostgreSQL with Drizzle ORM
- **Schema Location**: shared/schema.ts
- **Migrations**: Drizzle Kit with migrations stored in /migrations
- **Key Entity**: `bins` table with fields for location, coordinates, fill level, status, fill rate, predictions, and collection timestamps

### Shared Code Pattern
- Schema definitions and API route contracts in /shared directory
- Zod schemas for runtime validation
- Type inference from Drizzle schemas for full-stack type safety

### AI/Prediction Logic
- Rule-based system (not ML) for practical IoT simulation
- Critical alert threshold: 90% fill level
- Fill time prediction: Linear extrapolation based on current fill rate
- Status determination: Empty (<50%), Medium (50-75%), Full (75-90%), Overflow (>90%)

## External Dependencies

### Database
- **PostgreSQL**: Primary data store, connection via DATABASE_URL environment variable
- **Drizzle ORM**: Type-safe database queries and schema management
- **connect-pg-simple**: PostgreSQL session store (available but not currently used)

### Frontend Libraries
- **Leaflet/React-Leaflet**: Interactive map rendering for bin locations
- **Recharts**: Data visualization for analytics page
- **Framer Motion**: Animation library for UI transitions
- **date-fns**: Date formatting and manipulation

### UI Framework
- **shadcn/ui**: Pre-built accessible components
- **Radix UI**: Headless UI primitives (dialogs, tooltips, etc.)
- **Tailwind CSS**: Utility-first styling with custom IoT-themed color palette
- **class-variance-authority**: Component variant management

### Development Tools
- **Vite**: Frontend bundler with HMR
- **esbuild**: Server bundling for production
- **tsx**: TypeScript execution for development