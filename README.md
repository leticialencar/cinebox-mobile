<p align="center">
  <img src="https://i.imgur.com/XPuoV4A.png" width="30%" />
</p>

<h3 align="center">CineBox Mobile</h3>

<p align="center">
    Mobile app for CineBox, a Letterboxd-inspired platform for movies and TV shows. <br>
    Explore what's popular, build your personal collection, rate titles, write reviews and watch trailers.
</p>

<br>

> This repository contains **only the mobile app**. It consumes the [CineBox API](https://github.com/leticialencar/cinebox-api). The web version lives in [cinebox-film-catalog](https://github.com/leticialencar/cinebox-film-catalog).

<!--
  Add screenshots here, for example:

  <p align="center">
    <img src="https://i.imgur.com/..." width="22%" />
    <img src="https://i.imgur.com/..." width="22%" />
    <img src="https://i.imgur.com/..." width="22%" />
  </p>
-->

<br>

## Features

- Sign up, log in and log out, with the session kept between app launches
- Home with a featured title and carousels: most watched, movies you might like and trending series
- Explore screen with debounced search across movies and TV shows
- Personal collection with grid/list view, text search, filters (all, rated, not rated, favorites, movies, series) and sorting (recent, title, rating, year)
- Detail screens for movies and TV shows: backdrop, synopsis, genres, director, writer, studios, runtime, cast and similar titles
- Trailers played directly on the title page
- Add titles to your collection, rate them with stars and write/edit reviews
- Mark titles as favorites
- Remove titles from the collection with a confirmation modal
- Profile with avatar upload (image picker and Cloudinary through the API)
- Animated bottom navigation bar
- Runs on Android, iOS and web from the same codebase

<br>

## Tech Stack
 
- React Native with [Expo](https://expo.dev)
- TypeScript
- Expo Router (file-based routing)
- Axios (HTTP client)
- Expo SecureStore (secure token storage)
- React Native YouTube Iframe (trailer playback)

<br>

## Requirements

- Node.js 20 or newer
- A running instance of the [CineBox API](https://github.com/leticialencar/cinebox-api)
- An emulator/simulator, the Expo Go app or a development build

<br>

## How to Run Locally

### 1. Clone the repository
```bash
git clone https://github.com/leticialencar/cinebox-mobile.git
cd cinebox-mobile
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure the API URL
Create a `.env` file in the project root:

```env
EXPO_PUBLIC_API_URL=http://localhost:8000/api
```

The URL must point to the API **including the `/api` prefix**. When running on a physical device or an Android emulator, `localhost` refers to the device itself, so use your machine's local IP instead (e.g. `http://192.168.0.10:8000/api`) and start the API with `php artisan serve --host=0.0.0.0`. On the Android emulator you can also use `http://10.0.2.2:8000/api`.

### 4. Start the app
```bash
npm start
```

Then pick a target from the Expo CLI, or run one directly:

```bash
npm run android
npm run ios
npm run web
```

> Restart the Expo server after changing `.env`, since `EXPO_PUBLIC_*` variables are read at build time.

<br>

## Authentication Flow

1. On launch, the splash screen looks for a saved token. If there is one, it goes straight to the home screen.
2. Otherwise the user can log in or create an account. The API returns a Sanctum token and the user data, both saved locally.
3. Every request to a protected endpoint sends `Authorization: Bearer <token>`.
4. Logging out revokes the token on the API and clears the local data.

<br>

## API Endpoints Used

| Method | Endpoint | Used for |
|--------|----------|----------|
| `POST` | `/register`, `/login`, `/logout` | Authentication |
| `POST` | `/user/avatar` | Avatar upload |
| `GET` | `/media/popular` | Home carousels |
| `GET` | `/media/search?q=` | Explore and home search |
| `GET` | `/media/{type}/{id}` | Movie and TV details |
| `GET` | `/movies/{type}/{id}/similar` | Similar titles |
| `GET` | `/movies` | User collection |
| `POST` | `/movies/store-from-api` | Add to collection |
| `POST` | `/movies/save-or-update` | Save rating and review |
| `PATCH` | `/movies/{id}/favorite` | Toggle favorite |
| `DELETE` | `/movies/{id}` | Remove from collection |

<br>

## Project Structure

```
src/
├── app/                    # Screens and routes (Expo Router)
│   ├── (auth)/             # Login, register, forgot password
│   ├── (protected)/        # Home, search, collection, profile, movie/[id], tv/[id]
│   ├── _layout.tsx
│   └── index.tsx           # Splash screen
├── components/
│   ├── collection/         # Grid, list, header, empty state
│   ├── home/               # Hero, sections, poster cards, search dropdown
│   ├── icons/              # SVG icons as reusable components
│   ├── logo/
│   ├── media/              # Backdrop, cast, trailer, rating, review modal, similar titles
│   ├── navigation/         # TopBar and animated NavBar
│   ├── profile/
│   ├── search/
│   └── ui/
├── constants/              # Theme tokens (colors, spacing, radius, typography)
├── hooks/
├── services/api.ts         # Axios instance
├── types/                  # Shared types (media, collection)
└── utils/storage.ts        # Cross-platform storage (SecureStore / localStorage)
```

<br>

## Author

Made with ❤️ by **Letícia Alencar** <br>
Personal project for learning and portfolio development.
And for those who love movies ;)

<br>

## Credits

Movie and TV data provided by The Movie Database (TMDB) through the CineBox API.
https://www.themoviedb.org/

This project is not endorsed or certified by TMDB.

<br>

---

<div align="center">
⭐ If you liked this project, consider giving it a star — it helps a lot!

</div>
