# Design projects platform: backend

REST API (Node.js, Express, PostgreSQL, Prisma) for managing design projects across departments.

Live API: https://tfg-dam-alessandra-oi-backend.onrender.com
(on the free plan it may take up to a minute to wake up)

## Requirements
- Node.js 20
- PostgreSQL 16 (local or cloud)

## Setup
1. npm install
2. Create a .env file with the variables below
3. npx prisma migrate dev
4. npm start (the API runs on http://localhost:3000)

## Environment variables
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DBNAME
JWT_SECRET=a_long_random_string
DESIGNER_CODE=access_code_for_design_role
REGULATORY_CODE=access_code_for_regulatory_role
PRINTER_CODE=access_code_for_printer_role
CLOUDINARY_CLOUD_NAME=your_cloud_name
FRONTEND_URL=http://localhost:5173

## Main endpoints
POST /register, POST /login
GET/POST /projects, GET/PUT/DELETE /projects/:id
PATCH /projects/:id/advance, PATCH /projects/:id/return, PATCH /projects/:id/file
GET /projects/:id/history
GET /notifications, PATCH /notifications/:id/read
