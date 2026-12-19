# 🏗️ BuildTrack – Construction Project and Site Management System

### A Smart Platform for Construction Project Management

## 📌 Project Overview

**BuildTrack** is a web-based Construction Project and Site Management System designed to simplify and improve the management of construction projects.

Managing construction projects involves handling multiple activities, including project planning, task allocation, budget tracking, material management, contractor coordination, and progress monitoring.

BuildTrack provides a centralized platform where users can manage these activities efficiently, monitor project performance, and maintain better coordination between different stakeholders.

## 🎯 Project Objectives

- Simplify construction project management.
- Track project progress and milestones.
- Manage construction tasks and deadlines.
- Monitor project budgets and expenses.
- Manage construction materials.
- Maintain contractor information.
- Generate project progress and performance reports.

## ✨ Key Features

### 1. Dashboard
- Overview of construction projects.
- Project statistics and progress.
- Important project updates.

### 2. Project Management
- Create and manage projects.
- Track project status.
- Monitor project timelines.

### 3. Task Management
- Assign tasks.
- Track task completion.
- Monitor deadlines and priorities.

### 4. Budget Management
- Track project budgets.
- Monitor expenses.
- Maintain financial records.

### 5. Material Management
- Manage construction materials.
- Track material availability.
- Monitor material requirements.

### 6. Contractor Management
- Maintain contractor details.
- Organize contractor information.
- Manage project-related assignments.

### 7. Progress Reports
- Monitor construction progress.
- Generate progress reports.
- Review project performance.

### 8. Project Reports
- View project summaries.
- Analyze project information.
- Maintain project documentation.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend Development |
| Vite | Development Server |
| JavaScript | Programming Language |
| CSS | User Interface Styling |
| Node.js | Backend Runtime |
| Express.js | Backend Framework |
| MongoDB | Database |
| REST API | Frontend-Backend Communication |

## 🏛️ System Architecture

BuildTrack follows a client-server architecture.

1. **Frontend:** React provides the user interface.
2. **Backend:** Node.js and Express handle application logic and API requests.
3. **Database:** MongoDB stores project-related information.
4. **API Communication:** REST APIs connect the frontend and backend.

## 📁 Project Structure

```text
BuildTrack/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── seed.js
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   │   ├── Dashboard/
│   │   │   ├── Projects/
│   │   │   ├── Tasks/
│   │   │   ├── Budget/
│   │   │   ├── Materials/
│   │   │   ├── Contractors/
│   │   │   ├── ProgressReports/
│   │   │   ├── ProjectReports/
│   │   │   └── Settings/
│   │   └── ...
│   └── package.json
│
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to Project

```bash
cd BuildTrack
```

### Step 3: Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file and configure your database connection and other required environment variables.

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
```

Start the backend:

```bash
npm start
```

### Step 4: Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by Vite in your browser.

## 🔄 Application Workflow

1. User opens the BuildTrack application.
2. User accesses the dashboard.
3. User manages construction projects.
4. Tasks are created and monitored.
5. Project budgets and materials are tracked.
6. Contractor information is maintained.
7. Project progress is monitored.
8. Reports are generated for project analysis.

## 📸 Screenshots

Add your project screenshots here:

```markdown
![Dashboard](screenshots/dashboard.png)

![Projects](screenshots/projects.png)

![Task Management](screenshots/tasks.png)

![Budget Management](screenshots/budget.png)
```

## 🔮 Future Enhancements

- Real-time project progress tracking.
- Email and notification integration.
- Advanced budget analytics.
- Mobile application support.
- Role-based access control.
- AI-based project cost estimation.
- Integration with construction site monitoring systems.

## 👨‍💻 Developer

**Ashutosh Mishra**

B.Tech – Computer Science and Engineering  
ITM Skills University

## 📄 Project Documentation

The project documentation includes:

- Software Requirements Specification (SRS).
- UML Design Package.
- COCOMO Estimation Report.
- WBS and Gantt Network Plan.
- Test Plan and Quality Metrics.
- Risk Register with RMMM.
- Deployment and Closure Report.

## 📜 License

This project is developed for educational and academic purposes.

---

⭐ If you find this project interesting, don't forget to star the repository!
