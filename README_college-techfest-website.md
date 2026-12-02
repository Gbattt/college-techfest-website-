# 🎓 College TechFest Website

<p align="center">
  <b>One campus. One celebration. Endless possibilities.</b><br>
  A collaborative team project to plan, develop, and launch a modern website for the college tech fest.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-College%20TechFest-6C5CE7?style=for-the-badge" alt="Project badge">
  <img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" alt="Status badge">
  <img src="https://img.shields.io/badge/Team-Collaborative-0984E3?style=for-the-badge" alt="Team badge">
</p>

---

## 📌 About the Project

**College TechFest Website** is a centralized digital platform for promoting and managing the college's annual technical festival. It gives students, participants, guests, and organizers one place to discover events, view schedules, register for competitions, and get festival updates.

The project is also a practical team-development exercise covering requirements gathering, UI/UX planning, frontend and backend development, database design, testing, deployment, documentation, and collaboration through GitHub.

> **Project status:** Planning / Development  
> **Repository:** `college-techfest-website`  
> **Project type:** Team project  
> **Suggested stack:** React, Node.js, Express.js, MongoDB, and Mongoose

---

## ✨ Key Features

### Participant-facing features
- **Home page:** TechFest introduction, highlights, dates, and call-to-action.
- **Events:** Browse technical and non-technical events by category.
- **Event details:** View descriptions, rules, eligibility, venue, date, and prizes.
- **Registration:** Submit participant or team details for an event.
- **Schedule:** View the fest timetable and important sessions.
- **Announcements:** Read notices, updates, and last-minute changes.
- **Gallery:** Explore photos and media from the festival.
- **Contact:** Find organizer details and submit queries.

### Organizer / admin features
- Admin authentication and protected dashboard.
- Create, update, publish, and remove events.
- View and manage participant registrations.
- Update event schedules and announcements.
- Review basic registration statistics.
- Manage gallery items and contact queries.

*The feature list is a proposed scope. Mark features as complete in the project board as they are implemented.*

---

## 🧰 Technology Stack

| Layer | Suggested technology | Purpose |
|---|---|---|
| Frontend | React + Vite | Responsive user interface |
| Styling | CSS / Tailwind CSS | Layout and visual design |
| Backend | Node.js + Express.js | REST API and application logic |
| Database | MongoDB | Store events and registrations |
| ODM | Mongoose | MongoDB schemas and validation |
| Authentication | JWT + bcrypt | Admin login and password hashing |
| Version control | Git + GitHub | Team collaboration and source control |
| Deployment | Vercel + Render / suitable hosting | Publish frontend and API |

---

## 🗂️ Suggested Project Structure

```text
college-techfest-website/
│
├── client/                         # React frontend
│   ├── public/
│   │   ├── images/
│   │   └── favicon.ico
│   ├── src/
│   │   ├── assets/                  # Images, icons, fonts
│   │   ├── components/              # Navbar, Footer, EventCard, etc.
│   │   ├── pages/                   # Home, Events, Register, Schedule
│   │   ├── services/                # API request helpers
│   │   ├── hooks/                   # Reusable React hooks
│   │   ├── context/                 # Shared app state
│   │   ├── styles/                  # Global styles
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env.example
│   └── package.json
│
├── server/                          # Node.js backend
│   ├── src/
│   │   ├── config/
│   │   │   └── db.js                # MongoDB connection
│   │   ├── models/
│   │   │   ├── Event.js
│   │   │   ├── Registration.js
│   │   │   └── Announcement.js
│   │   ├── controllers/             # Request handlers
│   │   ├── routes/                  # Express API routes
│   │   ├── middleware/              # Auth and error handling
│   │   ├── utils/
│   │   └── app.js
│   ├── .env.example
│   └── package.json
│
├── database/
│   └── README.md                    # Database setup and sample data
│
├── docs/
│   ├── requirements.md
│   ├── meeting-notes/
│   ├── wireframes/
│   ├── api-documentation.md
│   └── test-plan.md
│
├── .gitignore
└── README.md
```

---

## 🗃️ Database Design (MongoDB + Mongoose)

The proposed database uses three main collections:

| Collection | What it stores |
|---|---|
| `events` | Event name, category, description, schedule, venue, capacity, and status |
| `registrations` | Participant/team information and the event they registered for |
| `announcements` | Festival notices and updates |

### 1. Install backend dependencies

```bash
cd server
npm init -y
npm install express mongoose dotenv cors
npm install --save-dev nodemon
```

### 2. Environment variables

Create `server/.env` (do not commit this file):

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/college_techfest
CLIENT_URL=http://localhost:5173
```

For a hosted MongoDB database, replace `MONGODB_URI` with your MongoDB Atlas connection string.

Create `server/.env.example` with placeholder values and commit that file instead.

### 3. MongoDB connection — `server/src/config/db.js`

```javascript
const mongoose = require("mongoose");

async function connectDB() {
  try {
    await mongoose.connect(process.env.MONGODB_URI);
    console.log("MongoDB connected successfully");
  } catch (error) {
    console.error("MongoDB connection failed:", error.message);
    process.exit(1);
  }
}

module.exports = connectDB;
```

### 4. Event model — `server/src/models/Event.js`

```javascript
const mongoose = require("mongoose");

const eventSchema = new mongoose.Schema(
  {
    title: {
      type: String,
      required: true,
      trim: true
    },
    slug: {
      type: String,
      required: true,
      unique: true,
      lowercase: true,
      trim: true
    },
    category: {
      type: String,
      enum: ["Technical", "Non-Technical", "Workshop", "Cultural"],
      required: true
    },
    description: {
      type: String,
      required: true
    },
    rules: [{ type: String }],
    venue: { type: String, default: "To be announced" },
    startsAt: { type: Date, required: true },
    endsAt: { type: Date },
    registrationDeadline: { type: Date },
    teamSizeMin: { type: Number, default: 1, min: 1 },
    teamSizeMax: { type: Number, default: 1, min: 1 },
    capacity: { type: Number, min: 1 },
    prize: { type: String },
    status: {
      type: String,
      enum: ["Draft", "Published", "Completed", "Cancelled"],
      default: "Draft"
    }
  },
  { timestamps: true }
);

module.exports = mongoose.model("Event", eventSchema);
```

### 5. Registration model — `server/src/models/Registration.js`

```javascript
const mongoose = require("mongoose");

const registrationSchema = new mongoose.Schema(
  {
    event: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "Event",
      required: true,
      index: true
    },
    participantName: {
      type: String,
      required: true,
      trim: true
    },
    email: {
      type: String,
      required: true,
      lowercase: true,
      trim: true
    },
    phone: {
      type: String,
      required: true,
      trim: true
    },
    college: { type: String, required: true, trim: true },
    teamName: { type: String, trim: true },
    teamMembers: [{ type: String, trim: true }],
    status: {
      type: String,
      enum: ["Pending", "Confirmed", "Cancelled"],
      default: "Pending"
    }
  },
  { timestamps: true }
);

// Prevent the same email from registering for the same event twice.
registrationSchema.index({ event: 1, email: 1 }, { unique: true });

module.exports = mongoose.model("Registration", registrationSchema);
```

### 6. Announcement model — `server/src/models/Announcement.js`

```javascript
const mongoose = require("mongoose");

const announcementSchema = new mongoose.Schema(
  {
    title: { type: String, required: true, trim: true },
    message: { type: String, required: true },
    type: {
      type: String,
      enum: ["General", "Important", "Schedule", "Registration"],
      default: "General"
    },
    published: { type: Boolean, default: false },
    publishAt: { type: Date, default: Date.now }
  },
  { timestamps: true }
);

module.exports = mongoose.model("Announcement", announcementSchema);
```

### 7. Basic Express server — `server/src/app.js`

```javascript
require("dotenv").config();

const express = require("express");
const cors = require("cors");
const connectDB = require("./config/db");

const app = express();

app.use(cors({ origin: process.env.CLIENT_URL }));
app.use(express.json());

app.get("/api/health", (req, res) => {
  res.json({ success: true, message: "TechFest API is running" });
});

const PORT = process.env.PORT || 5000;

connectDB().then(() => {
  app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
  });
});
```

### 8. Suggested API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/events` | List published events |
| GET | `/api/events/:id` | Get one event |
| POST | `/api/events` | Create an event (admin only) |
| PUT | `/api/events/:id` | Update an event (admin only) |
| DELETE | `/api/events/:id` | Delete an event (admin only) |
| POST | `/api/registrations` | Register for an event |
| GET | `/api/registrations` | View registrations (admin only) |
| GET | `/api/announcements` | View published announcements |
| POST | `/api/announcements` | Create an announcement (admin only) |

**Important implementation notes**
- Add authentication and authorization middleware before exposing admin endpoints.
- Validate all incoming data on the server.
- Handle duplicate-registration errors from the unique database index.
- Never store plain-text passwords or commit `.env` files.
- Add rate limiting and appropriate privacy controls before public launch.
- Confirm event capacity and registration deadline on the server, not only in the frontend.

---

## 🗓️ Project Planning: Tasks & Activities

Use these phases as a project checklist. Assign an owner and deadline to every task in your GitHub Project board.

### Phase 1 — Initiation & team setup
- [ ] Finalize project objective, scope, and success criteria.
- [ ] Identify target users: students, guests, participants, and organizers.
- [ ] Confirm team members, roles, and communication channel.
- [ ] Create GitHub repository and add collaborators.
- [ ] Agree on branch naming, commit messages, and pull-request rules.
- [ ] Create a GitHub Project board with Backlog, To Do, In Progress, Review, and Done columns.
- [ ] Schedule kickoff meeting and weekly review meetings.

**Deliverables:** Project brief, team responsibility list, repository, project board.

### Phase 2 — Requirements gathering
- [ ] Collect requirements from fest coordinators and student representatives.
- [ ] List functional requirements (events, registration, schedule, announcements).
- [ ] List non-functional requirements (responsive design, security, performance, accessibility).
- [ ] Define user roles and permissions.
- [ ] Prioritize features as Must Have, Should Have, and Could Have.
- [ ] Document assumptions, dependencies, risks, and constraints.
- [ ] Get scope approval from the team / project guide.

**Deliverables:** Requirements document, prioritized feature list, acceptance criteria.

### Phase 3 — UI/UX and design
- [ ] Review reference websites and agree on visual direction.
- [ ] Define color palette, typography, spacing, and reusable design components.
- [ ] Create sitemap and user journeys.
- [ ] Sketch low-fidelity wireframes.
- [ ] Design desktop and mobile layouts.
- [ ] Prepare page designs for Home, Events, Event Details, Registration, Schedule, Contact, and Admin.
- [ ] Review designs with the team and incorporate feedback.

**Deliverables:** Sitemap, wireframes, approved UI design, asset list.

### Phase 4 — Architecture and database
- [ ] Finalize frontend/backend architecture.
- [ ] Define API routes and request/response formats.
- [ ] Design MongoDB collections and relationships.
- [ ] Create Mongoose schemas and validation rules.
- [ ] Set up local development environment and environment variables.
- [ ] Define error-handling and logging approach.
- [ ] Document database and API decisions.

**Deliverables:** Architecture overview, database schemas, API specification.

### Phase 5 — Development
- [ ] Initialize React frontend and shared component structure.
- [ ] Build responsive navigation, footer, and common layout.
- [ ] Develop Home page and event listing/detail pages.
- [ ] Build registration form with client-side validation.
- [ ] Develop schedule, announcements, gallery, and contact pages.
- [ ] Initialize Express backend and MongoDB connection.
- [ ] Implement event, registration, and announcement APIs.
- [ ] Add admin authentication and protected routes.
- [ ] Connect frontend to backend APIs.
- [ ] Add loading, empty, success, and error states.
- [ ] Review code and merge changes through pull requests.

**Deliverables:** Working frontend, backend APIs, database integration, admin workflows.

### Phase 6 — Testing and quality assurance
- [ ] Test every page on mobile, tablet, and desktop.
- [ ] Test navigation, forms, validation, and API responses.
- [ ] Test event creation, editing, publishing, and deletion.
- [ ] Test successful, duplicate, and invalid registrations.
- [ ] Test deadline and capacity rules.
- [ ] Test admin access restrictions.
- [ ] Check accessibility: labels, keyboard navigation, contrast, and alt text.
- [ ] Check performance, broken links, and console errors.
- [ ] Fix bugs and perform regression testing.
- [ ] Conduct user acceptance testing with a few students/organizers.

**Deliverables:** Test cases, bug list, resolved issues, UAT feedback.

### Phase 7 — Deployment and launch
- [ ] Prepare production environment variables and database.
- [ ] Deploy backend API and configure CORS.
- [ ] Deploy frontend and connect it to the production API.
- [ ] Configure domain, HTTPS, and environment secrets.
- [ ] Seed approved event and announcement data.
- [ ] Verify production registration flow end to end.
- [ ] Set up database backup and basic monitoring.
- [ ] Obtain final approval before public launch.

**Deliverables:** Live website, deployment notes, launch checklist.

### Phase 8 — Maintenance and project closure
- [ ] Monitor errors and participant feedback.
- [ ] Publish schedule changes and announcements.
- [ ] Track registrations and report issues to organizers.
- [ ] Fix post-launch bugs.
- [ ] Archive final documentation and meeting notes.
- [ ] Prepare project demonstration and presentation.
- [ ] Conduct team retrospective: what went well and what to improve.
- [ ] Record future enhancements.

**Deliverables:** Maintenance log, final demo, project report, retrospective.

---

## 👥 Suggested Team Roles

Adapt these roles to your actual team size. One person can own more than one role.

| Role | Responsibilities |
|---|---|
| Project Lead | Scope, task allocation, meetings, progress tracking |
| UI/UX Designer | Sitemap, wireframes, visual design, usability |
| Frontend Developer | React pages, components, responsive UI |
| Backend Developer | Express APIs, validation, authentication |
| Database Developer | MongoDB schemas, indexes, data integrity |
| QA / Documentation | Test cases, bug tracking, README, user guide |
| Deployment Lead | Hosting, environment configuration, release checks |

### Team working agreement
1. Create a feature branch for each task (for example, `feature/event-list`).
2. Keep commits focused and use clear messages.
3. Open a pull request for review before merging into `main`.
4. Do not commit secrets, API keys, passwords, or `.env` files.
5. Update the GitHub Project board when task status changes.
6. Record important decisions and meeting outcomes in `docs/meeting-notes/`.

---

## 📅 Example Milestone Plan

This is an illustrative four-week plan. Adjust dates based on your fest schedule and team availability.

| Week | Focus | Milestone |
|---|---|---|
| Week 1 | Initiation, requirements, UI/UX, architecture | Scope and design approved |
| Week 2 | Frontend foundation and database/API setup | Core pages and API skeleton ready |
| Week 3 | Feature development and integration | Events and registration flow working |
| Week 4 | Testing, fixes, deployment, documentation | Release candidate and demo ready |

---

## 🚀 Getting Started (Development Setup)

### Prerequisites
- Node.js LTS and npm
- MongoDB Community Server or MongoDB Atlas
- Git
- Code editor such as VS Code

### Clone the repository

```bash
git clone https://github.com/<YOUR-ORG-OR-USERNAME>/college-techfest-website.git
cd college-techfest-website
```

### Start the backend

```bash
cd server
npm install
# Create .env using the example above
npm run dev
```

Add this script to `server/package.json`:

```json
{
  "scripts": {
    "start": "node src/app.js",
    "dev": "nodemon src/app.js"
  }
}
```

### Start the frontend

```bash
cd ../client
npm install
npm run dev
```

Create `client/.env` with:

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

Open the local URL printed by Vite in your terminal. The frontend and backend commands should run in separate terminal windows.

---

## 🔐 Security, Privacy & Reliability Checklist

- [ ] Store secrets only in environment variables.
- [ ] Use HTTPS in production.
- [ ] Hash admin passwords with bcrypt.
- [ ] Protect admin APIs with authentication and role checks.
- [ ] Validate and sanitize user input on the server.
- [ ] Apply rate limits to login and public registration endpoints.
- [ ] Avoid exposing participant personal data publicly.
- [ ] Restrict database network access and use least-privilege credentials.
- [ ] Back up the database and test restoration.
- [ ] Publish a privacy notice explaining how registration data is used.

---

## 🌱 Future Enhancements

- QR-code based participant check-in.
- Automated registration confirmation emails.
- Downloadable certificates.
- Event feedback and rating system.
- Live leaderboard for competitions.
- Payment integration for paid events (if required and approved).
- Organizer analytics dashboard.
- Progressive Web App (PWA) support.

---

## 🤝 Contributing

We welcome contributions from every project team member.

1. Check the GitHub Project board and select an available task.
2. Create a branch from the latest `main`.
3. Make your changes and test them locally.
4. Commit with a meaningful message.
5. Open a pull request describing the change and linking the task.
6. Request review and address feedback.
7. Merge only after approval and successful checks.

Example:

```bash
git checkout main
git pull origin main
git checkout -b feature/event-registration
git add .
git commit -m "Add event registration form"
git push -u origin feature/event-registration
```

---

## 📄 Project Documentation

Keep supporting project documents in the `docs/` folder:

- `requirements.md` — project scope, user stories, and acceptance criteria.
- `api-documentation.md` — endpoints, payloads, and response examples.
- `test-plan.md` — test scenarios and results.
- `meeting-notes/` — decisions, action items, and meeting summaries.
- `wireframes/` — page layouts and design references.

---

## 📜 License

Choose and add a license before making the repository public. For a student team project, confirm the preferred license with all contributors and your institution.

---

<p align="center">
  <b>Built with teamwork, creativity, and code. 💻✨</b><br>
  <sub>College TechFest Website — making campus innovation easier to discover.</sub>
</p>
