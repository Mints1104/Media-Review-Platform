# Media Review Platform

A site for reviewing games, films, TV shows, books, anime, manga and light novels. Anyone can browse and search reviews. With an account you can write your own, then edit or delete them later.

**[Live site](https://media-review-platform.vercel.app/)**. The API is on Render, so the first load can be slow while it wakes up.

Built with React, Express and MongoDB.

## What it does

- Search reviews by title, and filter by media type or minimum rating
- Rate titles from 1 to 5 with a written review
- See everything you've written on the My Reviews page
- Only the author of a review can edit or delete it, which the server checks

Passwords are hashed with bcrypt, and logins use JSON Web Tokens.

## Run it locally

You need Node.js and a MongoDB database. A free Atlas cluster works.

1. Clone the repo and install both halves:

   ```bash
   git clone https://github.com/Mints1104/Media-Review-Platform.git
   cd Media-Review-Platform
   npm install --prefix server
   npm install --prefix client
   ```

2. Create `server/.env`:

   ```
   PORT=5000
   MONGO_URI=your-mongodb-connection-string
   JWT_SECRET=a-long-random-string
   ```

3. In `client/src/services/api.js`, set `API_BASE_URL` to `''`. It points at the live API by default. With an empty value, Vite forwards `/api` requests to your local server.

4. Start each half in its own terminal:

   ```bash
   npm run dev --prefix server
   npm run dev --prefix client
   ```

Then open `http://localhost:5173`.

## API

| Method | Route | Login needed | |
|---|---|---|---|
| POST | `/api/users/register` | No | Create an account |
| POST | `/api/users/login` | No | Log in |
| GET | `/api/reviews` | No | List reviews. Accepts `keyword`, `mediaType` and `rating` |
| GET | `/api/reviews/:id` | No | Get one review |
| GET | `/api/reviews/myreviews` | Yes | List your own reviews |
| POST | `/api/reviews` | Yes | Create a review |
| PUT | `/api/reviews/:id` | Yes | Edit your review |
| DELETE | `/api/reviews/:id` | Yes | Delete your review |
