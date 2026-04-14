# Learning Platform

A production-style full-stack learning platform that supports course management, user workflows, and scalable backend services.

## 🚀 Live Demo
https://learning-platform-7qswwu8vk-shangans-projects-f9ab893f.vercel.app

---

## 🧱 Tech Stack

**Frontend**
- React
- Next.js

**Backend**
- Node.js
- Express

**Cloud & Infrastructure**
- AWS Lambda (serverless compute)
- DynamoDB (NoSQL database)
- S3 (file storage)
- Vercel (frontend deployment)

---

## ⚙️ Core Features

- Role-based authentication (students vs instructors)
- Course creation, enrollment, and management
- Modular RESTful APIs for backend services
- Progress tracking for enrolled users
- File and video upload support
- Scalable serverless backend architecture

---

## 🧪 Core API Endpoints

### Courses
- GET /courses
- POST /courses
- GET /courses/teacher/:userId
- GET /courses/:courseId
- PUT /courses/:courseId
- DELETE /courses/:courseId
- GET /courses/:courseId/modules
- POST /courses/upload/video-url
- POST /courses/upload/local/:uniqueId/:fileName

### Modules
- GET /modules/:courseId
- GET /modules/module/:moduleId
- POST /modules/:courseId
- PUT /modules/:courseId
- PATCH /modules/:moduleId
- DELETE /modules/:moduleId

### Progress
- GET /progress/:userId
- GET /progress/:userId/:courseId
- POST /progress/:userId/:courseId
- POST /progress/drop/:userId/:courseId
- POST /progress/:userId/:courseId/:moduleId

### Users
- GET /users/clerk
- GET /users/clerk/students
- PUT /users/clerk/:userId

---

## 🏗️ System Design

- **NoSQL Data Modeling**  
  Designed DynamoDB schema based on access patterns to optimize query efficiency and avoid costly joins.

- **Serverless Architecture**  
  Deployed stateless backend services using AWS Lambda to handle concurrent requests and scale automatically.

- **API Layer Design**  
  Built modular RESTful APIs to separate business logic from frontend for maintainability and extensibility.

- **Frontend Integration**  
  Developed a responsive UI using Next.js, enabling real-time user interactions via API calls.

---

## 📈 Engineering Highlights

- Built end-to-end as a full-stack system independently
- Designed scalable backend using serverless + NoSQL architecture
- Implemented REST APIs supporting multiple user workflows
- Structured codebase for maintainability and future extension
- Applied cloud-native design principles

---

## 🛠️ Local Setup

```bash
# install dependencies
npm install

# run development server
npm run dev
