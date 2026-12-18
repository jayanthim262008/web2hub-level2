TaskFlow — Web2Hub Technologies Full Stack Internship (Level 2)

A full-stack Task Management web application built for the Web2Hub Technologies Full Stack Development Internship Program, covering both Level 2 — Task 1 (Database Integration & Full CRUD Operations) and Level 2 — Task 2 (User Authentication & Protected Routes).

Features
Level 2 — Task 1 (Database & CRUD)
Persistent storage with MongoDB Atlas and Mongoose using environment variables (.env)
Full CRUD REST API endpoints for tasks (GET, POST, PUT, DELETE under /api/tasks)
Responsive Tailwind CSS dashboard (public/index.html) served from http://localhost:5000 with real-time create, edit, delete, and status filtering (All, Pending, Completed)
Level 2 — Task 2 (Authentication & Protected Routes)
User registration and login endpoints (/api/auth/register, /api/auth/login) with password hashing and JWT tokens
Auth middleware restricting task access and mutations to the authenticated owner
Sign Up, Login, persistent session storage, and Logout flow in the UI
Project Structure
web2hub-level2/
Copy path
config/
Copy path
db.js
Copy path
middleware/
Copy path
models/
Copy path
public/
Copy path
index.html
Copy path
routes/
Copy path
authRoutes.js
Copy path
taskRoutes.js
Copy path
.env
Copy path
.gitignore
Copy path
package.json
Copy path
server.js
Copy path
Setup & Run Locally
Install dependencies:
npm install
Create a .env file in the project root with your MongoDB Atlas URI, JWT secret, and port:
PORT=5000
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_jwt_secret
Start the server:
node server.js
Open http://localhost:5000 in your browser.
API Endpoints
Method	Endpoint	Auth	Description
POST	/api/auth/register	No	Register a new user
POST	/api/auth/login	No	Authenticate and receive a JWT
GET	/api/tasks	Yes	Fetch tasks belonging to the logged-in user
POST	/api/tasks	Yes	Create a new task
PUT	/api/tasks/:id	Yes	Update a task's title, description, priority, or status
DELETE	/api/tasks/:id	Yes	Delete a task
