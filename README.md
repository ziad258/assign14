# 🚀 Saraha App Backend

Backend API for an anonymous messaging app (Saraha-style), built with **Node.js**, **Express.js**, **MongoDB (Mongoose)**, **Redis**, **Cloudinary**, and **JWT Authentication**.

---

## ✨ Features

### 🔐 Authentication & Security
- Signup / Login with email & password
- Email confirmation (OTP-style confirm email)
- Resend confirmation email
- Forgot password → verify → reset password flow
- Google Sign-in / Signup (`google-auth-library`)
- Access & refresh token pair, with token rotation (`/rotate-token`)
- Logout from current device or all devices
- Rate limiting (`express-rate-limit`) and security headers (Helmet)
- CORS configuration

### 💌 Messaging System
- Send an anonymous (or identified) message to any user, optionally with attachments
- List all received messages
- Get a single message by ID
- Toggle a message as **favorite**
- Toggle a message's **public/private** visibility
- Toggle a message as **hidden**
- Delete a message

### 👤 User / Profile
- Get logged-in user's profile (with related messages)
- Get a shareable public profile by user ID (`/share/:userId`)
- Update profile info
- Update password
- Upload/update profile picture
- Upload/update cover picture (up to 2 images)
- Toggle whether the account accepts new messages

### 🖼️ Media Uploads
- Multer + Cloudinary integration for profile images, cover images, and message attachments

### 🛡️ Backend Architecture
- Modular structure: each feature (`auth`, `user`, `message`) has its own controller, service, and Joi validation schema
- Centralized success response helper and global error-handling middleware
- Auth middleware (JWT-based) and role-based authorization
- Redis used for token/session-related caching
- Mongoose models with virtuals (e.g. `userName`, populated `Messages` on `User`)

---

## 🛠️ Tech Stack

- **Runtime:** Node.js (v22.21.0), ES Modules
- **Framework:** Express 5
- **Database:** MongoDB / Mongoose
- **Cache:** Redis
- **Auth:** JWT (`jsonwebtoken`), bcrypt, Google OAuth
- **Validation:** Joi
- **File Uploads:** Multer + Cloudinary
- **Email:** Nodemailer
- **Security:** Helmet, CORS, express-rate-limit
- **Deployment:** Vercel (`vercel.json` included)

---

## 📂 Project Structure

```
SARAHA_APP_BACKEND/
├── config/
│   └── config.js               # Loads .env.<NODE_ENV> and exports all env vars
├── src/
│   ├── main.js                 # Entry point — calls bootstrap()
│   ├── app.bootstrap.js        # Express app setup, middleware, DB/Redis connections, routes
│   ├── DB/
│   │   ├── connection.DB.js
│   │   ├── redis.connection.js
│   │   └── model/
│   │       ├── userModel.js    # User schema
│   │       └── message.model.js # Message schema
│   ├── common/
│   │   ├── Enum/                # RoleEnum, providerEnum, GenderEnum, TokenTypeEnum, etc.
│   │   ├── exception/           # Custom exceptions + success response helper
│   │   ├── servers/              # Cloudinary, Redis, and token services
│   │   ├── utils/
│   │   │   ├── email/            # Email templates & sending logic
│   │   │   ├── multer/           # Cloudinary upload config
│   │   │   └── security/         # Hashing & encryption helpers
│   │   └── validation.js
│   ├── middleware/
│   │   ├── authentication.middleware.js
│   │   ├── authorization (via RoleEnum)
│   │   ├── validation.middleware.js
│   │   └── error.middleware.js   # GlobalErrorHandler
│   └── module/
│       ├── auth/                 # Signup, login, email confirm, password reset, Google auth
│       ├── user/                 # Profile, images, password, message toggles, logout
│       └── message/               # Send / list / get / favorite / delete messages
├── package.json
├── vercel.json
└── README.md
```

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

### 3️⃣ Configure environment variables

The app loads env vars from `config/.env.<NODE_ENV>` (e.g. `config/.env.development`). Create that file with:

```env
PORT=5000

# Database
DB_URL=your_mongodb_connection_string
REDIS_URL=your_redis_url

# JWT
USER_ACCESS_TOKEN_KEY=your_user_access_secret
SYSTEM_ACCESS_TOKEN_KEY=your_admin_access_secret
USER_REFRESH_TOKEN_KEY=your_user_refresh_secret
SYSTEM_REFRESH_TOKEN_KEY=your_admin_refresh_secret
ACCESS_EXPIRES_IN=3600
REFRESH_EXPIRES_IN=604800

# Password hashing
SALT_ROUND=10

# Google OAuth
WEB_CLIENT_ID=your_google_web_client_id

# Cloudinary
CLOUD_NAME=your_cloudinary_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_SECRET=your_cloudinary_secret

# Email (Nodemailer)
EMAIL_APP=your_gmail_address
EMAIL_APP_PASSWORD=your_gmail_app_password

# CORS
ORIGIN=http://localhost:3000

# Social links (used in email templates, optional)
FACEBOOK=
INSTAGRAM=
YOUTUBE=
```

### 4️⃣ Run the server

```bash
# Development (auto-restart on changes)
npm run start:dev

# Production
npm run start:prod
```

The API runs at `http://localhost:5000` by default. A `GET /` health check returns:
```json
{ "success": true, "message": "Server is stable and live 🚀" }
```

---

## 🔐 Environment Variables

| Variable                     | Description                              |
|-------------------------------|--------------------------------------------|
| `PORT`                        | Server port                               |
| `DB_URL`                      | MongoDB connection URL                    |
| `REDIS_URL`                   | Redis connection URL                      |
| `USER_ACCESS_TOKEN_KEY`       | Secret for signing user access tokens     |
| `SYSTEM_ACCESS_TOKEN_KEY`     | Secret for signing admin/system access tokens |
| `USER_REFRESH_TOKEN_KEY`      | Secret for signing user refresh tokens    |
| `SYSTEM_REFRESH_TOKEN_KEY`    | Secret for signing admin refresh tokens   |
| `ACCESS_EXPIRES_IN`           | Access token lifetime (seconds)           |
| `REFRESH_EXPIRES_IN`          | Refresh token lifetime (seconds)          |
| `SALT_ROUND`                  | bcrypt salt rounds                        |
| `WEB_CLIENT_ID`               | Google OAuth web client ID                |
| `CLOUD_NAME`                  | Cloudinary cloud name                     |
| `CLOUD_API_KEY`               | Cloudinary API key                        |
| `CLOUD_SECRET`                | Cloudinary API secret                     |
| `EMAIL_APP`                   | Sender email address (Nodemailer)         |
| `EMAIL_APP_PASSWORD`          | Email app password                        |
| `ORIGIN`                      | Allowed CORS origin(s), comma-separated   |
| `FACEBOOK` / `INSTAGRAM` / `YOUTUBE` | Social links used in email templates (optional) |

---

## 📡 API Endpoints

### Auth (`/auth`)
| Method | Endpoint                        | Description                          |
|--------|-----------------------------------|-----------------------------------------|
| POST   | `/auth/signup`                   | Register a new user                    |
| PATCH  | `/auth/confirm-Email`            | Confirm email with OTP                 |
| PATCH  | `/auth/resend-Confirm-Email`     | Resend the confirmation email          |
| PATCH  | `/auth/forgot-password`          | Request a password reset email        |
| PATCH  | `/auth/verify-forgot-password`   | Verify the reset OTP                   |
| PATCH  | `/auth/reset-forgot-password`    | Set a new password                     |
| POST   | `/auth/login`                    | Login with email & password            |
| POST   | `/auth/google-signup-and-login`  | Sign up / log in with Google           |

### User (`/user`) — most routes require authentication
| Method | Endpoint                       | Description                             |
|--------|-----------------------------------|--------------------------------------------|
| GET    | `/user/profile`                  | Get logged-in user's profile + messages   |
| GET    | `/user/share/:userId`            | Get a public shareable profile             |
| GET    | `/user/rotate-token`             | Rotate/refresh the access token            |
| PATCH  | `/user/update-profile`           | Update profile info                        |
| PATCH  | `/user/update-password`          | Change password                            |
| PATCH  | `/user/profile-picture`          | Upload/update profile image                |
| PATCH  | `/user/cover-picture`            | Upload/update cover image(s)               |
| PATCH  | `/user/toggle-messages`          | Enable/disable receiving new messages      |
| PATCH  | `/user/toggle-message-public`    | Toggle a message's public/private visibility |
| PATCH  | `/user/toggle-message-hide`      | Toggle a message's hidden state            |
| POST   | `/user/logout`                   | Logout (current device or all devices)    |

### Messages (`/message`)
| Method | Endpoint                     | Description                              | Auth |
|--------|---------------------------------|---------------------------------------------|------|
| POST   | `/message/:receiverId`        | Send a message (with optional attachments) | No (anonymous senders allowed) |
| GET    | `/message/list`               | Get all messages for the logged-in user    | Yes |
| GET    | `/message/:messageId`         | Get a single message by ID                 | Yes |
| PATCH  | `/message/favorite/:messageId`| Toggle favorite on a message                | Yes |
| DELETE | `/message/:messageId`         | Delete a message                            | Yes |

---

## 🌍 Deployment

This project includes a `vercel.json`, so it can be deployed directly to [Vercel](https://vercel.com/). Add all the environment variables listed above in your Vercel project settings before deploying.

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
