# VidVault Backend

This is the backend API for the **VidVault** application. It serves as the core system managing authentication, video content data, and secure file uploads.

## 🚀 Features

- **Robust API:** Built with Express.js and Node.js.
- **Database Management:** Uses Mongoose and MongoDB for reliable data storage.
- **Authentication:** Features secure user login using bcrypt and jsonwebtoken (JWT).
- **Media Uploads:** Integrates Cloudinary and Multer for efficient handling of media files.
- **Third-Party Integration:** Connects with Google APIs (googleapis) for external services.

## 💻 Tech Stack

- **Runtime:** [Node.js](https://nodejs.org/)
- **Framework:** [Express](https://expressjs.com/)
- **Database:** [MongoDB](https://www.mongodb.com/) & [Mongoose](https://mongoosejs.com/)
- **Authentication:** JWT & bcrypt
- **Cloud Storage:** Cloudinary

## 🛠️ Getting Started

First, install all the dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The server runs on your configured environment port, typically `http://localhost:8000`.

## 🔧 Environment Variables

You must set up your environment variables before running the application. Check the `.env` configuration requirements (like MongoDB URI, Cloudinary keys, JWT Secrets, etc.).

---
*Developed by Suraj*