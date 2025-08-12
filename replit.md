# Overview

This is a full-stack web application built as a personal portfolio website for Abdullah Rashid, a Senior Performance Marketer and E-commerce Expert. The application features a modern React frontend with a Node.js/Express backend, showcasing professional experience, skills, and projects through an interactive and visually appealing interface.

The site includes animated social media circles, responsive design, and modern UI components built with shadcn/ui. It's designed to demonstrate both marketing expertise and technical capabilities through clean code architecture and user experience design.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React with TypeScript for type safety and better development experience
- **Routing**: Wouter for lightweight client-side routing without the complexity of React Router
- **Styling**: Tailwind CSS for utility-first styling with shadcn/ui component library for consistent, accessible UI components
- **State Management**: TanStack Query (React Query) for server state management and data fetching
- **Animations**: Framer Motion for smooth animations and transitions, particularly for the interactive social media circles
- **Build Tool**: Vite for fast development and optimized production builds

## Backend Architecture
- **Runtime**: Node.js with Express framework for RESTful API endpoints
- **Language**: TypeScript throughout the entire stack for consistency and type safety
- **Development**: tsx for running TypeScript files directly during development
- **API Structure**: Modular route registration system with centralized error handling middleware

## Data Layer
- **ORM**: Drizzle ORM for type-safe database operations and schema management
- **Database**: PostgreSQL with Neon Database serverless connection (@neondatabase/serverless)
- **Schema**: Shared schema definitions between client and server using Zod for validation
- **Migrations**: Drizzle Kit for database schema migrations and management

## Component Architecture
- **UI Framework**: shadcn/ui components built on Radix UI primitives for accessibility
- **Component Structure**: Modular component design with separate UI components and page components
- **Styling System**: CSS custom properties for theme management with dark/light mode support
- **Form Handling**: React Hook Form with Zod resolvers for type-safe form validation

## Development Tooling
- **Type Checking**: TypeScript with strict configuration for comprehensive type safety
- **Code Quality**: ESLint and Prettier integration through Replit tooling
- **Build Process**: Vite for frontend bundling and esbuild for backend compilation
- **Path Aliases**: Configured path mapping for cleaner imports (@/ for client, @shared for shared types)

# External Dependencies

## Database & Storage
- **Neon Database**: Serverless PostgreSQL database for user data and content storage
- **Connection Pooling**: Built-in connection management through Neon's serverless driver

## UI & Styling
- **shadcn/ui**: Complete UI component library built on Radix UI for accessibility
- **Tailwind CSS**: Utility-first CSS framework for rapid UI development
- **Lucide React**: Icon library for consistent iconography throughout the application
- **React Icons**: Additional icon sets including social media icons (FA icons)

## Animations & Interactions
- **Framer Motion**: Advanced animation library for complex UI animations and transitions
- **Embla Carousel**: Lightweight carousel component for content display

## Development & Build Tools
- **Vite**: Modern build tool with HMR and optimized production builds
- **Replit Plugins**: Development environment integration with error overlay and cartographer
- **PostCSS**: CSS processing with Tailwind CSS and Autoprefixer plugins

## Form & Data Management
- **TanStack Query**: Powerful data synchronization for React applications
- **React Hook Form**: Performant forms with minimal re-renders
- **Zod**: TypeScript-first schema declaration and validation library
- **date-fns**: Modern JavaScript date utility library

## Session Management
- **connect-pg-simple**: PostgreSQL session store for Express sessions (prepared for authentication features)

The architecture prioritizes type safety, developer experience, and modern web standards while maintaining simplicity and performance. The full-stack TypeScript approach ensures consistency across the entire application.