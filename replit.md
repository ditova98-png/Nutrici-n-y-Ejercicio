# FitLife - AI-Powered Fitness & Nutrition Platform

## Overview

FitLife is a personalized fitness and nutrition web application that generates custom meal plans and workout routines using AI. The application collects user profile information (age, weight, height, activity level, goals) and uses OpenAI's API to create tailored fitness and nutrition programs. Built with a modern full-stack architecture, it features a multi-step onboarding flow, dynamic plan generation, and an intuitive dashboard for viewing personalized recommendations.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System:**
- React 18 with TypeScript for type-safe component development
- Vite as the build tool and development server for fast HMR (Hot Module Replacement)
- Wouter for lightweight client-side routing
- Single Page Application (SPA) architecture with client-side navigation

**UI Component System:**
- Shadcn UI component library (New York style variant) with Radix UI primitives
- Tailwind CSS for utility-first styling with custom design tokens
- Material Design-inspired system focusing on clarity and data visualization
- Typography: Inter/Manrope for UI elements, Poppins for headings
- Custom color scheme with HSL-based theming supporting light/dark modes

**State Management:**
- TanStack Query (React Query) for server state management and caching
- React Hook Form with Zod validation for form state and validation
- Local component state with React hooks

**Key UI Patterns:**
- Multi-step wizard form for user onboarding (4 steps: Personal Data → Goals → Activity Level → Preferences)
- Tab-based dashboard layout for viewing meal plans and workout routines
- Collapsible sections for detailed meal and exercise information
- Progress indicators and skeleton loaders for async operations

### Backend Architecture

**Server Framework:**
- Express.js with TypeScript for type-safe API development
- Separate development and production server configurations
- Custom middleware for request logging and JSON body parsing with raw body capture

**API Design:**
- RESTful API endpoints organized in `/api/*` namespace
- Resource-oriented routes: `/api/profile`, `/api/meal-plan`, `/api/workout-routine`
- POST endpoint for AI plan generation: `/api/generate-plans/:profileId`
- Centralized route registration via `registerRoutes` function

**Business Logic Layer:**
- Service-oriented architecture with dedicated `openai-service.ts` for AI integration
- Storage abstraction layer (`IStorage` interface) for database operations
- PostgresStorage implementation following repository pattern
- BMR (Basal Metabolic Rate) calculation using Mifflin-St Jeor equation
- Activity level multipliers for TDEE (Total Daily Energy Expenditure) calculation

**AI Integration Strategy:**
- OpenAI GPT-5 API for generating personalized meal plans and workout routines
- Structured prompts incorporating user profile data (age, weight, height, activity level, goals)
- JSON response parsing for consistent data structure
- Caloric adjustment based on user goals (deficit for weight loss, surplus for muscle gain)

### Data Storage Solutions

**Database:**
- PostgreSQL as the primary relational database
- Neon serverless PostgreSQL with WebSocket connections
- Connection pooling via `@neondatabase/serverless`

**ORM & Schema Management:**
- Drizzle ORM for type-safe database queries and migrations
- Schema definition in `shared/schema.ts` for full-stack type sharing
- Zod schemas derived from Drizzle tables for runtime validation

**Data Models:**
- `userProfiles`: Stores user demographic and goal information (age, weight, height, activity level, goal, gender)
- `mealPlans`: Contains daily calorie targets and meal data as JSONB (breakfast, lunch, dinner, snacks)
- `workoutRoutines`: Stores weekly workout schedules as JSONB with exercises, sets, reps, and rest days

**Schema Design Decisions:**
- UUID primary keys using PostgreSQL's `gen_random_uuid()`
- JSONB columns for flexible nested data (meals array, workout schedule)
- Unique constraints on `profileId` in meal plans and workout routines (one plan per profile)
- Upsert strategy (`onConflictDoUpdate`) for updating existing plans

### Authentication and Authorization

**Current Implementation:**
- No authentication system currently implemented
- Profile access based on URL parameters (`:id` route parameter)
- Session management infrastructure present (`connect-pg-simple`) but not actively used

**Security Considerations:**
- Raw body capture for potential webhook verification
- Environment variable validation for sensitive credentials (DATABASE_URL, OPENAI_API_KEY)

### External Dependencies

**Third-Party Services:**
- OpenAI API (GPT-5) for AI-powered plan generation
  - Requires `OPENAI_API_KEY` environment variable
  - Used for both meal plan and workout routine generation
  - Fallback behavior: graceful degradation if API key not present

**Database Service:**
- Neon Serverless PostgreSQL
  - Requires `DATABASE_URL` environment variable
  - WebSocket-based connection for serverless environments
  - Managed via Drizzle Kit migrations

**UI Component Libraries:**
- Radix UI primitives for accessible, unstyled components
- Lucide React for icon system
- Embla Carousel for carousel components
- CMDK for command palette functionality

**Development Tools:**
- Replit-specific plugins for development environment integration
- Vite plugins for error overlay and dev banner
- TypeScript for compile-time type checking

**Build & Deployment:**
- ESBuild for server-side bundling in production
- Vite for client-side bundling
- Static file serving from `dist/public` in production mode