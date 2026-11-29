# DevConnect

**DevConnect** is a full-stack developer collaboration platform built to help developers discover side projects, match with teammates based on skills, collaborate in real-time workspaces, and build reputation through verified contributions.

---

## Features

- **Authentication & Developer Profiles**
  - JWT-based registration and login (`x-auth-token`) with separate **User** and **Admin** sign-in modes.
  - Password strength validation (minimum 8 characters, at least 1 number and 1 special character) and `bcryptjs` hashing.
  - Customizable developer profiles with skills, experience level (`Beginner`, `Intermediate`, `Advanced`), GitHub link, and portfolio URL.
- **Project Discovery & Skill Matching**
  - Browse active projects, post new project ideas with required skills and team size limits, and apply to join open teams.
  - **Recommended Projects**: Filters open projects matching your profile skills.
  - **Teammate Match Scoring**: Ranks non-member developers by skill overlap percentage (`matchScore`) for project owners.
  - **Team Management**: Owners can review applicants, approve members (awarding `+10` reputation upon approval), and mark projects as completed.
- **Real-Time Collaborative Workspace**
  - **Project Chat**: Room-based real-time messaging powered by **Socket.IO** (`join_project`, `send_message`, `receive_message`).
  - **Kanban Task Board**: Track work across `To Do`, `In Progress`, `Pending Verification`, and `Verified` columns with a live progress bar.
  - **Task Verification & Auto-Completion**: Project owners verify completed tasks to award `+10` reputation to the assignee. When all tasks in a project reach `Verified`, the project automatically completes and rewards every member with `+20` reputation and `+1` completed project.
- **Developer Leaderboard**
  - Displays the top 10 developers sorted by reputation score alongside rank tiers (`Novice`, `Intermediate`, `Advanced`, `Master`), completed projects, and skills.
- **Admin Oversight Panel**
  - Role-protected `/admin` dashboard to monitor all projects (including completed ones), owners, required skills, and team rosters with search filtering.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 18, Vite 5, React Router DOM 6, Tailwind CSS 3, Axios, Socket.IO Client, Lucide React |
| **Backend** | Node.js, Express 4, MongoDB, Mongoose 9, Socket.IO 4, JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, `dotenv`, `cors` |

---

## Project Structure

```text
DevConnect/
├── backend/
│   ├── middleware/
│   │   └── admin.js          # Admin role authorization middleware
│   ├── models/
│   │   ├── Project.js        # Project schema (skillsNeeded, teamSize, status, owner, members, applicants)
│   │   ├── Task.js           # Task schema (status workflow & assignee)
│   │   └── User.js           # User schema (skills, experienceLevel, reputationScore, role)
│   ├── routes/
│   │   ├── auth.js           # Register, login, profile, current user, leaderboard
│   │   ├── project.js        # Project CRUD, recommendations, matching, applications, completion
│   │   └── task.js           # Project Kanban tasks, status updates, assignment, verification
│   ├── package.json
│   ├── seedAdmin.js          # Seeds the default admin user
│   └── server.js             # Express + HTTP + Socket.IO entry point
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   └── ProjectCard.jsx
│   │   ├── pages/
│   │   │   ├── AdminDashboard.jsx
│   │   │   ├── Home.jsx
│   │   │   ├── Leaderboard.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Profile.jsx
│   │   │   ├── Projects.jsx
│   │   │   └── Workspace.jsx
│   │   ├── api.js            # Axios instance & Socket.IO client configuration
│   │   ├── App.jsx           # Application routing & AdminRoute guard
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.js
└── README.md
```

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- **MongoDB** (local instance or MongoDB Atlas connection string)

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd DevConnect
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:

```env
PORT=5001
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

*(Optional)* Seed the initial admin account (`admin@devconnect.com` / `AdminPassword123!`):

```bash
node seedAdmin.js
```

Start the backend server:

```bash
# Development (with nodemon)
npm run dev

# Production
npm start
```

The API and Socket.IO server will run on `http://localhost:5001` (or your configured `PORT`).

### 3. Frontend Setup

Open a new terminal from the project root:

```bash
cd frontend
npm install
```

*(Optional)* Create a `.env` file inside `frontend/` if your backend is hosted elsewhere:

```env
VITE_API_URL=http://localhost:5001
```

Start the Vite development server:

```bash
npm run dev
```

To build the frontend for production:

```bash
npm run build
npm run preview
```

---

## API Reference

Protected routes require the `x-auth-token` header with a valid JWT.

### Auth & Users (`/api/auth`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Public | Register a new developer account |
| `POST` | `/api/auth/login` | Public | Authenticate user and return JWT |
| `GET` | `/api/auth/me` | Private | Get current user profile and `joinedProjects` |
| `PUT` | `/api/auth/profile` | Private | Update skills, experience level, GitHub, and portfolio |
| `GET` | `/api/auth/leaderboard` | Public | Fetch top 10 developers by reputation score |

### Projects (`/api/projects`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/api/projects` | Public | List all active (`Open` / `In Progress`) projects |
| `POST` | `/api/projects` | Private | Create a new project |
| `GET` | `/api/projects/recommended` | Private | Get open projects matching the user's skills |
| `GET` | `/api/projects/admin/all` | Admin | List all projects with owner and member details |
| `GET` | `/api/projects/:id` | Public | Get a project by ID |
| `GET` | `/api/projects/:id/matches` | Private | Get top 10 skill-matched developer candidates |
| `POST` | `/api/projects/:id/apply` | Private | Apply to join a project |
| `POST` | `/api/projects/:id/approve/:userId` | Owner | Approve an applicant (`+10` rep to user) |
| `POST` | `/api/projects/:id/complete` | Owner | Mark project as completed (`+30` rep to members) |

### Tasks (`/api/tasks`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/api/tasks/project/:projectId` | Member/Owner | Fetch all tasks for a project |
| `POST` | `/api/tasks/project/:projectId` | Member | Create a new Kanban task |
| `PUT` | `/api/tasks/:id/status` | Private | Update task status (`To Do`, `In Progress`, `Pending Verification`) |
| `PUT` | `/api/tasks/:id/assign` | Private | Assign a user (or self) to a task |
| `PUT` | `/api/tasks/:id/verify` | Owner | Verify a task (`+10` rep) and auto-complete project if all tasks are verified |

---

## Real-Time Socket.IO Events

| Event | Direction | Payload | Description |
| --- | --- | --- | --- |
| `join_project` | Client → Server | `{ projectId }` | Joins the Socket.IO room for a project |
| `send_message` | Client → Server | `{ projectId, author, message, time }` | Broadcasts a chat message to the project room |
| `receive_message` | Server → Client | `{ projectId, author, message, time }` | Delivers incoming messages to room members |
