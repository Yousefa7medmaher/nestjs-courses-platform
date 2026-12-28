<p align="center"><img src="./.github/assets/header.svg" width="100%" alt="Courses platform. The backend of a learning site: programs, courses, lessons, enrolment and certificates."/></p>

A full-featured online courses platform built with NestJS, TypeORM, and PostgreSQL.

## <img src="./.github/assets/icon-features.svg" width="30" align="top" alt=""/> Features
- User authentication and roles (Student, Instructor, Admin)
- Course, Program, Lesson, Quiz, Assignment management
- Enrollment and certificate tracking
- File uploads for assignments, videos, and images

## <img src="./.github/assets/icon-install.svg" width="30" align="top" alt=""/> Getting Started

### Prerequisites
- Node.js (v20+ recommended)
- npm
- PostgreSQL

### Installation
```bash
npm install
```

### Environment Setup
Create a `.env` file with your database and app settings. Example:
```
DB_HOST=localhost
DB_PORT=5432
DB_USER=youruser
DB_PASS=yourpass
DB_NAME=courses_platform
```

### Running the App
```bash
npm run start:dev
```

### Build for Production
```bash
npm run build
npm run start:prod
```

### Docker
Build and run the app in Docker:
```bash
docker build -t courses-platform .
docker run -p 3000:3000 courses-platform
```

## <img src="./.github/assets/icon-structure.svg" width="30" align="top" alt=""/> Project Structure
- `src/` - Main source code
- `src/modules/` - Feature modules (users, courses, lessons, etc.)
- `src/migrations/` - Database migrations
- `uploads/` - Uploaded files

## <img src="./.github/assets/icon-license.svg" width="30" align="top" alt=""/> License
MIT
