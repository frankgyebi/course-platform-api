# Course Platform API

Online learning platform backend (Udemy-style) built with Node.js, Express, PostgreSQL, Prisma, and Redis.

**Author:** Frank Gyebi  
**Status:** Scaffolded (schema + project foundation). Core implementation pending.

## Planned features

- Student/instructor/admin roles (RBAC)
- Course creation/management, categories, modules, lessons
- Video/document lesson content, secure access
- Enrollment, quizzes, assignments, progress tracking
- Certificates, course reviews, discussion forums
- Premium courses + Stripe payments
- Instructor analytics, background processing

## Included now

- Full Prisma schema: users/roles, courses/modules/lessons, enrollments, progress, quizzes/attempts, assignments/submissions, reviews, certificates, forum posts, refresh tokens
- Docker + docker-compose (API + Postgres + Redis)
- `.env.example`, project structure

## Next build phases

1. Auth + RBAC middleware
2. Course/module/lesson CRUD + content uploads
3. Enrollment + access control
4. Quizzes/assignments/progress/certificates
5. Payments/reviews/forums/analytics
6. Tests, Swagger, hardening
