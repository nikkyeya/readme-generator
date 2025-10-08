# 🏷️ Evently Live

## 📝 Description
Evently Live is a dynamic web application designed for seamless event management and live interaction. It provides a platform for users to discover, register for, and participate in various events, offering a rich and engaging experience for both event organizers and attendees. From virtual conferences to local meetups, Evently Live aims to simplify event coordination and enhance participant engagement.

## 📋 Table of Contents
- [🧰 Tech Stack](#%F0%9F%A7%A0-tech-stack)
- [✨ Features](#%E2%9C%A8-features)
- [⚙️ Installation & Setup Instructions](#%E2%9A%99%EF%B8%8F-installation--setup-instructions)
- [🔑 Environment Variables](#%F0%9F%GetKey-environment-variables)
- [🚀 Deployment / Hosting Instructions](#%F0%9F%9A%80-deployment--hosting-instructions)
- [👤 Author & License](#%F0%9F%91%A4-author--license)

## 🧰 Tech Stack
Evently Live is built with a robust and modern tech stack to ensure high performance, scalability, and an excellent developer experience.

- **Frontend Framework:** ![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
- **React Library:** ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
- **Language:** ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
- **Styling:** ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
- **Database:** ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
- **ORM/ODM:** ![Mongoose](https://img.shields.io/badge/Mongoose-800000?style=for-the-badge&logo=mongoose&logoColor=white)
- **Authentication:** ![NextAuth.js](https://img.shields.io/badge/NextAuth.js-blueviolet?style=for-the-badge&logo=nextdotjs&logoColor=white)
- **Deployment:** ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

## ✨ Features
Evently Live offers a comprehensive set of features to facilitate event hosting and participation:

- **Event Creation & Management:** Organizers can easily create, update, and manage their events.
- **User Authentication:** Secure user registration and login functionalities.
- **Event Discovery:** Browse and search for events based on various criteria.
- **Event Registration:** Seamless registration process for attendees.
- **Responsive Design:** Optimized for a consistent experience across all devices.
- **Scalable Architecture:** Built to handle a growing number of users and events.
- **Interactive UI:** Modern and intuitive user interface for enhanced usability.

## ⚙️ Installation & Setup Instructions
To get Evently Live up and running on your local machine, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/nikkyeya/evently-live.git
    cd evently-live
    ```
2.  **Install dependencies:**
    ```bash
    npm install
    # or
    yarn install
    ```
3.  **Set up environment variables:**
    Create a `.env.local` file in the root directory and populate it with the required variables (see [Environment Variables](#%F0%9F%GetKey-environment-variables) section).
4.  **Run the development server:**
    ```bash
    npm run dev
    # or
    yarn dev
    ```
5.  **Open in your browser:**
    Navigate to `http://localhost:3000` to see the application.

## 🔑 Environment Variables
Evently Live requires the following environment variables to be set. Create a `.env.local` file in the root of your project and add them:

```dotenv
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=YOUR_NEXTAUTH_SECRET_KEY
DATABASE_URL=YOUR_MONGODB_CONNECTION_STRING
# Example for Google OAuth
GOOGLE_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET=YOUR_GOOGLE_CLIENT_SECRET
```
-   `NEXTAUTH_URL`: The URL of your application (e.g., `http://localhost:3000` for development, your Vercel URL for production).
-   `NEXTAUTH_SECRET`: A secret string used to sign and encrypt session tokens. Generate a strong, random string for this. You can use `openssl rand -base64 32` in your terminal.
-   `DATABASE_URL`: Your MongoDB connection string.
-   `GOOGLE_CLIENT_ID`: Your Google OAuth client ID (if using Google authentication).
-   `GOOGLE_CLIENT_SECRET`: Your Google OAuth client secret (if using Google authentication).

## 🚀 Deployment / Hosting Instructions
Evently Live is optimized for deployment on Vercel, given its Next.js framework.

1.  **Connect to Vercel:**
    If you haven't already, sign up for a Vercel account and connect your GitHub repository.
2.  **Configure Project:**
    During the import process, Vercel will automatically detect that it's a Next.js project. You might need to configure environment variables within the Vercel project settings (found under "Settings" -> "Environment Variables").
3.  **Deploy:**
    Vercel will automatically deploy your project on every push to the `main` branch (or your configured production branch). You can also manually trigger a deployment from the Vercel dashboard.

## 👤 Author & License

### Author
-   **nikkyeya** - [GitHub Profile](https://github.com/nikkyeya)

### License
This project is licensed under the MIT License - see the LICENSE file for details.
