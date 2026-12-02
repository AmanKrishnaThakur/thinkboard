# ThinkBoard Frontend

React + Vite client application for **ThinkBoard**, styled with Tailwind CSS v3 and DaisyUI v4 (`forest` theme).

## Tech Stack

- **React 19** + **Vite 8**
- **React Router** (`/` Home, `/create` Create Note, `/note/:id` Note Detail & Edit)
- **Axios** (shared API instance in `src/lib/axios.js`)
- **Tailwind CSS v3** + **DaisyUI v4** (`forest` theme)
- **Lucide React** (icons)
- **React Hot Toast** (success/error notifications)

## Folder Structure

```text
frontend/
├── public/
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── NoteCard.jsx
│   │   ├── NotesNotFound.jsx
│   │   └── RateLimitedUI.jsx
│   ├── lib/
│   │   ├── axios.js
│   │   └── utils.js
│   ├── pages/
│   │   ├── CreatePage.jsx
│   │   ├── HomePage.jsx
│   │   └── NoteDetailPage.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── postcss.config.js
└── tailwind.config.js
```

## API Configuration

`src/lib/axios.js` switches the Axios `baseURL` automatically based on Vite's mode:

- **Development:** `http://localhost:5001/api`
- **Production:** `/api` (served from the same origin as the Express backend)

## Available Scripts

Run inside the `frontend/` directory:

```bash
npm install      # Install dependencies
npm run dev      # Start Vite dev server (http://localhost:5173)
npm run build    # Build production bundle into dist/
npm run preview  # Preview the production build locally
npm run lint     # Run oxlint
```

## Author

**Aman Krishna Thakur**
- GitHub: [@AmanKrishnaThakur](https://github.com/AmanKrishnaThakur)
