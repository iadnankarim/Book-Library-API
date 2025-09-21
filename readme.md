# 📚 Book Library API

This project is a **Node.js + Express REST API** that allows users to manage books with **file uploads to Cloudinary** and user authentication using **JWT**.

It provides endpoints for user registration/login and book management (create, update, list, delete, get single).  
Uploaded **cover images** and **book files (PDFs)** are stored on Cloudinary, while metadata is saved in MongoDB.

---

## 🚀 Features

-   User authentication with **JWT** (signup & login).
-   Secure password storage with **bcrypt**.
-   Upload and manage:
    -   📖 Book cover images (Cloudinary - `book-covers` folder).
    -   📕 Book files in PDF format (Cloudinary - `book-pdfs` folder).
-   CRUD operations for books:
    -   Create, update, delete, and list books.
    -   Restrict updates/deletes to the book’s author.
-   MongoDB as database (via Mongoose).
-   Error handling with `http-errors`.

---

## 📂 Project Structure

src/
├── book/
│ ├── bookController.ts # Book CRUD logic
│ ├── bookModel.ts # Book schema/model
├── user/
│ ├── userController.ts # Auth (signup/login)
│ ├── userModel.ts # User schema/model
│ ├── userTypes.ts
├── middlewares/
│ ├── authenticate.ts # JWT auth middleware
├── config/
│ ├── cloudinary.ts # Cloudinary config
│ ├── config.ts # App & JWT config

---

## ⚙️ Tech Stack

-   **Node.js + Express** - server framework
-   **MongoDB + Mongoose** - database & ODM
-   **Cloudinary** - file storage (covers & PDFs)
-   **JWT (jsonwebtoken)** - authentication
-   **bcrypt** - password hashing
-   **http-errors** - error handling

---

## 🔑 Authentication

-   Users must sign up and log in to get an **access token**.
-   The token is required for protected routes (e.g., creating, updating, or deleting a book).
-   Token is sent in the `Authorization` header as:
