# E-Cell IIIT Sonepat: API

> REST API behind the E-Cell IIIT Sonepat website: events, registrations, campus ambassadors, colleges and a leaderboard.

**Status:** Completed (2023–24) · **Stack:** Node.js, Express, MongoDB, Cloudinary
**Frontend:** [ecell-client](https://github.com/prashant-software-developer/ecell-client)

## About

The Entrepreneurship Cell (E-Cell) of IIIT Sonepat runs events and a campus ambassador programme. This server stores events and registrations, lets students apply as campus ambassadors, keeps a college list and scores participants on a leaderboard. Event creation is protected by a passcode, images go to Cloudinary, and confirmation emails are sent on registration.

## API

| Area | Routes |
|---|---|
| Users | `POST /register`, `POST /ambassador/create`, `GET /` |
| Events | `GET /`, `GET /:id`, `POST /create`, `PUT /update/:id`, `DELETE /delete/:id` |
| Colleges | list and add colleges |
| Leaderboard | ranked participants by score |
| Contact | `POST /` contact-form messages |
| Admin | admin-only views |

## Tech stack

| Layer | Tools |
|---|---|
| Runtime | Node.js, Express |
| Database | MongoDB with Mongoose |
| Media | Cloudinary |
| Email | email service in `services/email.service.js` |

## Getting started

```bash
git clone https://github.com/prashant-software-developer/ecell-server.git
cd ecell-server
npm install
cp .env.example .env   # then fill in the values
npm start              # nodemon index.js
```

### Environment variables

| Variable | Used for |
|---|---|
| `PORT` | port the server listens on |
| `MONGO_URI` | MongoDB connection string |
| `CLIENT_URL` | allowed origin for CORS |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | image uploads |
| `EVENT_CREATION_PASSCODE` | passcode required to create events |

## Project structure

```text
config/        MongoDB and Cloudinary setup
controllers/   admin, college, contact, event, leaderboard, user
models/        college, contact, event, user
routes/        one router per area
services/      email
index.js       app entry point
```

---

<sub>Built by [Prashant Kumar Singh](https://prashantworks.com) · [GitHub](https://github.com/prashant-software-developer) · [LinkedIn](https://www.linkedin.com/in/prashant-product-engineer)</sub>
