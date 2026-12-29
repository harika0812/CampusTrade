# CampusTrade

A campus-only marketplace where students buy and sell with each other. Sellers list items, buyers browse, chat and check out, and the app keeps stock accurate even when several people shop at the same time.

**Live app:** https://campus-trade-mu.vercel.app/

## Features

- **Accounts:** register, log in, verify email, reset a forgotten password. Passwords are hashed with bcrypt and sessions use JWT in HTTP-only cookies.
- **Listings:** create, edit and manage listings with images, and browse or search as a buyer.
- **Stock you can trust:** every product shows available, reserved or sold-out status. Pending and scheduled orders reserve copies, completed orders reduce stock, and cancelled orders release them, so two buyers can't purchase the same last copy.
- **Cart and checkout:** quantities are capped at what can actually be bought right now. Checkout is cash on delivery.
- **Real-time chat and notifications:** buyers and sellers message each other over Socket.IO, with room authorization and saved history.
- **Security:** protected API routes, input validation, restricted CORS, rate limiting on sensitive endpoints, and file size and type limits on uploads.
- **Tests:** Playwright end-to-end tests cover sign-in, stock status and notifications.

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React, React Router, Axios, Socket.IO client |
| Backend | Node.js, Express, Socket.IO |
| Database | MongoDB with Mongoose |
| Other | JWT, bcryptjs, express-rate-limit, Multer, Cloudinary, Nodemailer |
| Testing | Playwright |

## Project structure

```
client/    React app and Playwright tests
server/    Express API, models, routes, middleware and sockets
```

Design notes live in `TECHNICAL_ARCHITECTURE_OVERVIEW.md`, `CHAT_ARCHITECTURE.md`, `SECURITY_IMPLEMENTATION.md` and `TEST_MATRIX.md`.

## Run it locally

You need Node.js and a MongoDB database (local or MongoDB Atlas).

```bash
git clone https://github.com/harika0812/CampusTrade.git
cd CampusTrade

# backend
cd server
npm install
cp .env.example .env      # fill in your values
npm run dev

# frontend (new terminal)
cd client
npm install
cp .env.example .env      # fill in your values
npm start
```

## Run the tests

```bash
cd client
npm run e2e
```

## Deployment

Frontend on Vercel, backend on Render or Railway, database on MongoDB Atlas and images on Cloudinary. Use the `.env.production.example` files as a starting point.
