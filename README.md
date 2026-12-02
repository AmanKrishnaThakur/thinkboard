# ThinkBoard

A full-stack CRUD note-taking web application built with the **MERN stack (MongoDB, Express, React, Node.js)**, Tailwind CSS, DaisyUI, and Upstash Redis rate limiting.

**Live Demo:** https://thinkboard-yc9g.onrender.com/

## Features

- **Create, Read, Update & Delete Notes:** Full REST API backed by MongoDB Atlas and Mongoose.
- **Responsive UI:** Built with React, Vite, Tailwind CSS v3, and DaisyUI v4 (`forest` theme) with a responsive 1/2/3-column grid.
- **Instant Feedback:** Non-blocking toast alerts via `react-hot-toast`, loading states, empty-state UI, and delete confirmation.
- **Rate Limiting:** Protects API endpoints using Upstash Redis (`100` requests per `60 s` sliding window) with a dedicated `429` rate-limit UI.
- **Single-Origin Production Build:** Express serves the built Vite frontend (`frontend/dist`) in production.

## Tech Stack

- **Frontend:** React 19, Vite 8, React Router, Axios, Tailwind CSS 3, DaisyUI 4, Lucide React, React Hot Toast
- **Backend:** Node.js, Express 4, Mongoose, CORS, Dotenv
- **Database & Rate Limiting:** MongoDB Atlas, Upstash Redis (`@upstash/ratelimit`, `@upstash/redis`)

## Project Structure

```text
thinkboard/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── db.js
│   │   │   └── upstash.js
│   │   ├── controllers/
│   │   │   └── notesController.js
│   │   ├── middleware/
│   │   │   └── rateLimiter.js
│   │   ├── models/
│   │   │   └── Note.js
│   │   ├── routes/
│   │   │   └── notesRoutes.js
│   │   └── server.js
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── lib/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   └── package.json
├── .gitignore
└── package.json
```

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/notes` | Fetch all notes (newest first) |
| `GET` | `/api/notes/:id` | Fetch a single note by ID |
| `POST` | `/api/notes` | Create a new note (`title`, `content`) |
| `PUT` | `/api/notes/:id` | Update an existing note |
| `DELETE` | `/api/notes/:id` | Delete a note by ID |

## Local Development

### 1. Clone the repository

```bash
git clone https://github.com/AmanKrishnaThakur/thinkboard.git
cd thinkboard
```

### 2. Configure Backend Environment Variables

Create `backend/.env`:

```env
MONGO_URL=your_mongodb_atlas_connection_string
PORT=5001
UPSTASH_REDIS_REST_URL=your_upstash_redis_rest_url
UPSTASH_REDIS_REST_TOKEN=your_upstash_redis_rest_token
```

### 3. Run Backend & Frontend

Terminal 1 (Backend):

```bash
cd backend
npm install
npm run dev
```

Terminal 2 (Frontend):

```bash
cd frontend
npm install
npm run dev
```

- Frontend runs at `http://localhost:5173`
- Backend API runs at `http://localhost:5001`

## Deployment (Render)

1. Push your repository to GitHub.
2. Create a new **Web Service** on [Render](https://render.com) connected to the repository:
   - **Build Command:** `npm run build`
   - **Start Command:** `npm run start`
3. Add environment variables in Render:
   - `MONGO_URL`
   - `UPSTASH_REDIS_REST_URL`
   - `UPSTASH_REDIS_REST_TOKEN`
   - `NODE_ENV=production`

## Author

**Aman Krishna Thakur**
- GitHub: [@AmanKrishnaThakur](https://github.com/AmanKrishnaThakur)
