# 🚀 Saraha App Backend

Backend API for an anonymous messaging app (Saraha-style), built with **Node.js**, **Express.js**, **MongoDB**, **Redis**, **Cloudinary**, and **JWT Authentication**.

---

## ✨ Features

### 🔐 Authentication & Security
- Register & Login system
- JWT authentication (access token)
- Refresh token support
- Password hashing (bcrypt)
- Google OAuth sign-in
- Rate limiting (`express-rate-limit`)
- Security headers via Helmet
- CORS configuration

### 💌 Anonymous Messaging System
- Send anonymous messages to any user
- Send text messages or media attachments
- Public & private messages
- Delete messages

### 🖼️ Media Uploads
- Upload profile image
- Upload message attachments
- Cloudinary integration via Multer

### ⚙️ User Features
- Edit profile information
- Public profile sharing
- Enable/disable receiving messages

### 🛡️ Backend Features
- RESTful API design
- Joi request validation
- Centralized error-handling middleware
- Auth middleware
- File-upload middleware
- Redis integration (caching / token/session support)
- MongoDB database via Mongoose
- Modular, layered architecture

> ⚠️ Some items above are inferred from the project's dependencies (Joi, Redis, Cloudinary, JWT, etc.) rather than confirmed from the code. Check off / remove whichever don't match what's actually implemented in `src/`.

---

## 🛠️ Tech Stack

- Node.js (v22.21.0)
- Express.js 5
- MongoDB / Mongoose
- JWT (`jsonwebtoken`)
- Joi
- Multer
- Cloudinary
- Redis
- Bcrypt
- Nodemailer
- Google Auth Library

---

## 📂 Project Structure

```
SARAHA_APP_BACKEND/
├── config/           # App configuration (env, DB connection, third-party services)
├── src/
│   ├── main.js       # Application entry point
│   └── ...           # Routes, controllers, models, middleware, etc.
├── package.json
├── vercel.json        # Vercel deployment config
└── README.md
```

> Update this tree once you confirm the exact folders/files inside `src/` (e.g. `modules/`, `middleware/`, `DB/`).

---

## ⚡ Installation

### 1️⃣ Clone the repository
```bash
git clone https://github.com/ziad258/SARAHA_APP_BACKEND.git
cd SARAHA_APP_BACKEND
```

### 2️⃣ Install dependencies
```bash
npm install
```

### 3️⃣ Create environment variables

Create a `.env` file in the project root:

```env
PORT=5000
NODE_ENV=development

# Database
DB_URL=your_mongodb_connection_string

# Auth
TOKEN_SIGNATURE=your_jwt_secret
REFRESH_TOKEN_SIGNATURE=your_refresh_token_secret

# Google OAuth
GOOGLE_CLIENT_ID=your_google_client_id

# Cloudinary
CLOUD_NAME=your_cloudinary_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_secret

# Redis
REDIS_URL=your_redis_url

# Email (Nodemailer)
EMAIL=your_email
PASSWORD=your_email_app_password
```

> ⚠️ Match these to the exact variable names read inside `config/`.

### 4️⃣ Run the server

```bash
# Development (auto-restart on changes)
npm run start:dev

# Production
npm run start:prod
```

The API runs at `http://localhost:5000` (or whichever `PORT` you set).

---

## 🔐 Environment Variables

| Variable                   | Description             |
|-----------------------------|--------------------------|
| `PORT`                      | Server port              |
| `DB_URL`                    | MongoDB connection URL   |
| `TOKEN_SIGNATURE`           | Access token secret      |
| `REFRESH_TOKEN_SIGNATURE`   | Refresh token secret     |
| `GOOGLE_CLIENT_ID`          | Google OAuth client ID   |
| `CLOUD_NAME`                | Cloudinary cloud name    |
| `API_KEY`                   | Cloudinary API key       |
| `API_SECRET`                | Cloudinary API secret    |
| `REDIS_URL`                 | Redis database URL       |
| `EMAIL`                     | SMTP email (Nodemailer)  |
| `PASSWORD`                  | SMTP email password      |

---

## 📡 API Endpoints

> Fill in the real paths once confirmed from your route files — this is a placeholder structure based on the app's features.

### Authentication (`/auth`)
| Method | Endpoint            | Description            |
|--------|----------------------|-------------------------|
| POST   | `/auth/register`     | Register a new user    |
| POST   | `/auth/login`         | Login user              |
| POST   | `/auth/refresh-token` | Get a new access token |
| POST   | `/auth/logout`        | Logout user             |

### User (`/user`)
| Method | Endpoint              | Description                    |
|--------|------------------------|----------------------------------|
| GET    | `/user/profile`        | Get logged-in user's profile   |
| GET    | `/user/:id/profile`    | Get a public user profile      |
| PATCH  | `/user/profile`        | Update profile info            |
| PATCH  | `/user/profile-image`  | Upload/update profile image    |

### Messages (`/message`)
| Method | Endpoint             | Description               |
|--------|------------------------|----------------------------|
| POST   | `/message/:userId`     | Send an anonymous message |
| GET    | `/message`              | Get received messages     |
| DELETE | `/message/:id`         | Delete a message           |

---

## 🌍 Deployment

This project includes a `vercel.json`, so it can be deployed directly to [Vercel](https://vercel.com/). Add all required environment variables in your Vercel project settings before deploying.

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add some feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📜 License

This project is licensed under the **ISC License**.
