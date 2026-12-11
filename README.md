# 🍿 usePopcorn

A React web application for searching movies, viewing detailed information, rating what you have watched, and maintaining a persistent watchlist using the [OMDb API](https://www.omdbapi.com/).

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Custom Hooks & Components](#custom-hooks--components)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [API Configuration](#api-configuration)

---

## Features

- **Live Movie Search**: Search movies in real time via the OMDb API with automatic request cancellation (`AbortController`) on rapid typing to avoid stale responses.
- **Movie Details Panel**: Select any movie from the search results to view its poster, release date, runtime, genre, IMDb rating, plot, cast, and director. The browser document title dynamically updates to `Movie | <Title>` while viewing details.
- **Interactive 10-Star Rating**: Rate movies using a custom, reusable `StarRating` component with hover previews and click-to-rate feedback.
- **Watched List & Statistics**: Add rated movies to your watched list, view aggregate stats (total movies watched, average IMDb rating, average user rating, and average runtime), and remove movies anytime.
- **Persistent Watchlist**: Watched movies and ratings are saved in `localStorage` so your list persists across page reloads.
- **Keyboard Shortcuts**:
  - `Enter` — Focuses the search bar and clears the current query.
  - `Escape` — Closes the currently open movie details panel.
- **Collapsible Panels**: Toggle visibility of the search results and watched/details panels using the `+` / `–` buttons.

---

## Tech Stack

- **Frontend**: [React](https://react.dev/) `^18.2.0`, `react-dom` `^18.2.0`
- **Build Tooling**: [Create React App](https://create-react-app.dev/) (`react-scripts` `5.0.1`)
- **Testing**: `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event`
- **Performance Metrics**: `web-vitals` `^2.1.4`
- **External API**: [OMDb API](https://www.omdbapi.com/)

---

## Project Structure

```text
UsePopcorn/
├── public/
│   ├── _redirects               # SPA fallback rule for Netlify
│   ├── favicon.ico
│   ├── index.html
│   ├── logo192.png
│   ├── logo512.png
│   ├── manifest.json
│   └── robots.txt
├── src/
│   ├── App.js                   # Main application & UI components
│   ├── App-v1.js                # Earlier iteration (v1)
│   ├── App-v2.js                # Earlier iteration (v2)
│   ├── StarRating.js            # Reusable interactive star rating component
│   ├── index.css                # Application styles
│   ├── index.js                 # React root entry point
│   ├── useKey.js                # Custom hook for keyboard event listeners
│   ├── useLocalStorageState.js  # Custom hook for localStorage persistence
│   └── useMovies.js             # Custom hook for fetching OMDb search results
├── netlify.toml                 # Netlify build and redirect configuration
├── package.json
├── package-lock.json
└── README.md
```

---

## Custom Hooks & Components

- **`useMovies(query)`** (`src/useMovies.js`): Fetches matching movies from OMDb when `query` changes, manages `isLoading` and `error` state, and aborts in-flight requests on cleanup.
- **`useLocalStorageState(initialState, key)`** (`src/useLocalStorageState.js`): Initializes state from `localStorage` and synchronizes updates automatically.
- **`useKey(key, action)`** (`src/useKey.js`): Registers and cleans up a `keydown` listener for the specified key (`Enter`, `Escape`, etc.).
- **`StarRating`** (`src/StarRating.js`): Configurable star rating widget supporting `maxRating`, `defaultRating`, `color`, `size`, `messages`, `className`, and `onSetRating`, validated with `PropTypes`.
- **Core UI Components** (`src/App.js`): `NavBar`, `Logo`, `Search`, `NumResults`, `Main`, `Box`, `MovieList`, `Movie`, `MovieDetails`, `WatchedSummary`, `WatchedMoviesList`, `WatchedMovie`, `Loader`, and `ErrorMessage`.

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended) and `npm`

### Installation & Local Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/TheBinaryNumberSystem/UsePopcorn.git
   cd UsePopcorn
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start the development server**

   ```bash
   npm start
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Runs the app in development mode at `http://localhost:3000` with hot reload. |
| `npm run build` | Creates an optimized production build in the `build/` directory. |
| `npm test` | Launches the interactive test runner. |
| `npm run eject` | Ejects Create React App configuration (irreversible). |

---

## Deployment (Netlify)

This repository is pre-configured for Netlify via [`netlify.toml`](netlify.toml) and [`public/_redirects`](public/_redirects):

- **Build command**: `npm run build`
- **Publish directory**: `build`
- **SPA redirect**: `/* /index.html 200`

### Ways to Host Manually on Netlify

1. **Git Continuous Deployment**: Import this GitHub repository in the Netlify dashboard—build settings are loaded automatically from `netlify.toml`.
2. **Netlify Drop (Drag & Drop)**: Run `npm run build` locally, then drag the generated `build/` folder onto [app.netlify.com/drop](https://app.netlify.com/drop).
3. **Netlify CLI**:
   ```bash
   npm run build
   netlify deploy --prod --dir=build
   ```

---

## API Configuration

Movie search and detail requests use HTTPS (`https://www.omdbapi.com/`) with `REACT_APP_OMDB_API_KEY` (falling back to the default demo key in `src/useMovies.js` and `src/App.js`). To use your own key on Netlify, set `REACT_APP_OMDB_API_KEY` in **Site configuration → Environment variables** and trigger a redeploy.
