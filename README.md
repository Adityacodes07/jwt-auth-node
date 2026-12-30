# JWT Authentication API

A Node.js and Express backend built to demonstrate registration, password hashing, access tokens and refresh tokens with MongoDB.

## Features
- Register a user with email and hashed password (bcrypt)
- Log in and issue an access token and a refresh token
- Request a new access token using a refresh token
- Persist user and refresh-token data in MongoDB

## Tech stack
Node.js, Express, MongoDB, Mongoose, bcryptjs, jsonwebtoken and dotenv.

## Setup
```bash
git clone https://github.com/Adityacodes07/jwt-auth-node.git
cd jwt-auth-node
npm install
```

Create a local `.env` with your own development settings (never commit real credentials):

```env
PORT=5000
MONGO_URI=your_local_mongodb_connection
ACCESS_TOKEN_SECRET=your_random_access_secret
REFRESH_TOKEN_SECRET=your_random_refresh_secret
```

```bash
npm run dev
```

## API endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | /api/auth/register | Register an account |
| POST | /api/auth/login | Issue tokens |
| POST | /api/auth/refresh-token | Issue a new access token |

This is a learning project, not a production-ready authentication service.

---
Built by [Aditya Kewat](https://github.com/Adityacodes07).
