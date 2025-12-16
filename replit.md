# Skill4Career - Career-Focused Learning Management System

## Overview
Skill4Career is a fully functional, full-stack Learning Management System where students can register, log in, enroll in courses, complete courses, and receive job recommendations and next-course suggestions based on their acquired skills.

## Tech Stack
- **Frontend**: React + Vite, TypeScript, Tailwind CSS, Shadcn UI
- **Backend**: Node.js + Express, TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **Authentication**: JWT-based with bcrypt password hashing
- **Animations**: Framer Motion
- **Internationalization**: i18next (English + Hindi)

## Project Structure
```
├── client/                 # Frontend React application
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   │   ├── ui/         # Shadcn UI components
│   │   │   ├── layout/     # Header, PageTransition
│   │   │   ├── courses/    # CourseCard
│   │   │   ├── dashboard/  # StatsCard
│   │   │   ├── career/     # JobMatchCard, LearningRoadmap
│   │   │   ├── doubts/     # DoubtChat
│   │   │   └── certificates/ # CertificateDisplay
│   │   ├── contexts/       # AuthContext, ThemeContext
│   │   ├── pages/          # Page components
│   │   ├── lib/            # Utilities, i18n, queryClient
│   │   └── hooks/          # Custom hooks
├── server/                 # Backend Express application
│   ├── db.ts               # Database connection
│   ├── storage.ts          # Data access layer
│   ├── routes.ts           # API endpoints
│   └── index.ts            # Server entry point
├── shared/                 # Shared types and schemas
│   └── schema.ts           # Drizzle schema, Zod validators
└── design_guidelines.md    # UI/UX design specifications
```

## Features
- **Authentication**: JWT-based login/register with role support (Student, Instructor, Admin)
- **Course Catalog**: Browse and filter published courses
- **Course Enrollment**: Students can enroll in courses
- **Lesson Progress**: Track completion of individual lessons
- **Course Completion**: Automatic certificate generation
- **Career Dashboard**: Skill-to-job matching with readiness scores
- **Learning Roadmap**: Visual progression path
- **Doubt System**: Text-based Q&A with instructor responses
- **Dark/Light Mode**: Theme toggle with persistence
- **Multi-language**: English and Hindi support

## API Endpoints
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/courses` - List published courses
- `GET /api/courses/:id` - Get course details with lessons
- `POST /api/enrollments` - Enroll in a course
- `GET /api/enrollments/with-courses` - Get user enrollments with course data
- `POST /api/lesson-progress` - Mark lesson as complete
- `GET /api/dashboard/stats` - Dashboard statistics
- `GET /api/career` - Career data with job matches
- `GET /api/doubts` - Get user's doubts
- `POST /api/doubts` - Submit a doubt
- `GET /api/certificates/:enrollmentId` - Get certificate data
- `POST /api/seed` - Seed sample data

## Running the Application
1. The app runs on port 5000
2. Database is PostgreSQL (automatically provisioned)
3. Run `npm run db:push` to sync database schema
4. Call `POST /api/seed` to populate sample data

## User Preferences
- Clean, modern design following design_guidelines.md
- Smooth animations with Framer Motion
- Responsive design with mobile support
