# Student Registration System API (Node.js + MongoDB + JWT)

Features:
- **MVC architecture**
- **MongoDB (Mongoose)**
- **Authentication & Authorization** using **JWT**
- **Role-based access**: `admin` and `student`
- Full **CRUD** for **Students** and **Courses**
- Student **course enrollment** (register/drop) stored in `Student.enrollments`

## Folder Structure (3 routes / 3 models / 3 controllers)
- `src/models`: `User`, `Student`, `Course`
- `src/controllers`: `auth.controller`, `student.controller`, `course.controller`
- `src/routes`: `auth.routes`, `student.routes`, `course.routes`

## Setup
```bash
npm install
cp .env.example .env
# edit .env with your MongoDB connection and JWT secret
npm run dev
```

API base: `http://localhost:5000`

---

## Auth
### Register
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Admin","email":"admin@test.com","password":"123456","role":"admin"}'
```

### Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@test.com","password":"123456"}'
```

Copy the returned `token` and use it in:
`Authorization: Bearer <token>`

---

## Courses (admin creates, everyone can list/get if authenticated)
### Create course (admin)
```bash
curl -X POST http://localhost:5000/api/courses \
  -H "Authorization: Bearer <ADMIN_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"code":"CS101","title":"Intro to CS","credits":3,"capacity":50}'
```

### List courses
```bash
curl -X GET http://localhost:5000/api/courses \
  -H "Authorization: Bearer <TOKEN>"
```

---

## Students
### Create student (admin)
Creates a `User` + `Student` profile.
```bash
curl -X POST http://localhost:5000/api/students \
  -H "Authorization: Bearer <ADMIN_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"name":"Ali","email":"ali@test.com","password":"123456","phone":"0612345678"}'
```

### Get student (admin or owner)
```bash
curl -X GET http://localhost:5000/api/students/<STUDENT_ID> \
  -H "Authorization: Bearer <TOKEN>"
```

### Update student (admin or owner)
```bash
curl -X PATCH http://localhost:5000/api/students/<STUDENT_ID> \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"address":"Mogadishu"}'
```

### Enroll in a course (admin or owner)
```bash
curl -X POST http://localhost:5000/api/students/<STUDENT_ID>/enroll \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"courseId":"<COURSE_ID>"}'
```

### Drop a course (admin or owner)
```bash
curl -X POST http://localhost:5000/api/students/<STUDENT_ID>/drop \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"courseId":"<COURSE_ID>"}'
```

---

## Notes
- To make **student** accounts via `/api/auth/register`, set `role` to `"student"` (or omit it).
- When a user registers as a student, a Student profile is created automatically.
- Capacity checks are done by counting enrolled students for a course.
