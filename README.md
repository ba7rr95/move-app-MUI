# MovieVerse

A complete full-stack-style React movie web app using React, Material UI, React Router, Axios, Context API, JWT-style mock authentication, protected routes, search, and pagination.

## Features

- Responsive MUI AppBar navigation
- Dark and light theme toggle with `ThemeProvider`
- Movies page with TMDB API support, search, pagination, loading, and error states
- Mock fallback movie data when no TMDB API key is configured
- Register and login with mock JWT token saved to `localStorage`
- Protected Add Movie route
- Reusable `Navbar`, `MovieCard`, `FormInput`, and `ProtectedRoute`
- Toast notifications using MUI `Snackbar`

## Getting Started

```bash
npm install
npm run dev
```

Copy `.env.example` to `.env` and add a TMDB API key to use live movie data:

```bash
VITE_TMDB_API_KEY=your_tmdb_api_key_here
VITE_API_BASE_URL=https://api.themoviedb.org/3
```

Without a TMDB key, the app uses local mock movie data so every page still works.
