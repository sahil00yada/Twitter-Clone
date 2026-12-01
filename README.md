# Twitter Clone

A Twitter-style social app built with Next.js, NextAuth and MongoDB. Users sign in with Google, post text and images, reply in threads, like posts, follow people and customise their profile.

## Features

- **Google sign-in** with NextAuth (JWT sessions, MongoDB adapter)
- **Posts and threaded replies**: a reply is a post with a `parent`, so conversations nest naturally
- **Likes** with toggle behaviour and denormalised `likesCount` / `commentsCount` on posts
- **Follow / unfollow**: the home feed shows posts from people you follow plus your own
- **Profiles** at `/[username]` with avatar, cover photo, bio and editable username
- **Image uploads** (posts, avatar, cover) via drag-and-drop, stored in AWS S3
- Relative timestamps ("5m ago") and a responsive Tailwind UI

## Tech stack

Next.js (Pages Router, API routes) · React · NextAuth · MongoDB + Mongoose · AWS S3 · Tailwind CSS

## Data model

| Model | Key fields |
|-------|-----------|
| `User` | name, email, username, image, cover, bio |
| `Post` | author → User, text, images[], parent → Post, likesCount, commentsCount |
| `Like` | author → User, post → Post |
| `Follower` | source → User, destination → User |

## API routes

| Route | Methods | Purpose |
|-------|---------|---------|
| `/api/posts` | GET, POST | Feed / single post / replies; create a post or reply |
| `/api/like` | POST | Like or unlike a post |
| `/api/followers` | POST | Follow or unfollow a user |
| `/api/users` | GET, PUT | Fetch a user; set a username |
| `/api/profile` | PUT | Update name, username, bio |
| `/api/upload` | POST | Upload an image to S3 (post, avatar or cover) |
| `/api/auth/*` | | NextAuth |

## Getting started

```bash
git clone https://github.com/sahil00yada/Twitter-Clone.git
cd Twitter-Clone
cp .env.example .env.local   # then fill in the values
yarn install                 # or npm install
yarn dev
```

Open http://localhost:3000.

### Environment variables

| Variable | Description |
|----------|-------------|
| `MONGODB_URI` | MongoDB connection string |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Google OAuth credentials |
| `NEXTAUTH_SECRET` | Secret for signing NextAuth JWTs |
| `NEXTAUTH_URL` | App URL, e.g. `http://localhost:3000` |
| `S3_ACCESS_KEY` / `S3_SECRET_ACCESS_KEY` | AWS credentials with write access to the bucket |
| `S3_BUCKET` | S3 bucket for uploaded images |
| `S3_REGION` | Bucket region (default `us-east-1`) |
