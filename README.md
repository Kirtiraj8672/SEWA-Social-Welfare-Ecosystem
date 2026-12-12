# SEWA — Social Welfare Platform

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Render-46E3B7?style=for-the-badge&logo=render&logoColor=000000)](https://sewa-social-welfare-ecosystem.onrender.com/)

> **Live Demo:** https://sewa-social-welfare-ecosystem.onrender.com/  
> *Note: Hosted on Render's free tier, so the server may take ~30 seconds to wake up on the first visit.*

SEWA is a full-stack web application that brings together citizens, volunteers, NGOs, educators, hospitals, and local officials in one place. Instead of scattering fundraising, civic complaints, blood requests, animal rescue, and volunteering across separate sites and chat groups, SEWA gives each role a dedicated workflow connected to a shared database.

## Key Features

- **Donations:** Browse active fundraising drives, contribute online via PayPal checkout, or track physical item donations alongside NGO progress updates.
- **Civic Reporting:** Submit local infrastructure or community issues with location coordinates and status tracking for government review.
- **Blood Donation:** Post urgent blood requests filtered by blood group and view nearby blood donation camps.
- **Animal Rescue & Adoption:** Report injured or stray animals for NGO intervention, and browse or apply for pet adoption listings.
- **Volunteering & Live Chat:** Apply to volunteer events organized by verified NGOs and communicate with organizers in real-time Socket.IO chat rooms.
- **Courses & Education:** Explore learning modules published by educators, enroll, track progress, and leave course reviews.
- **Role-Based Dashboards:** Tailored views and permissions for volunteers, NGOs, educators, government officials, and admins.

## Tech Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Leaflet (`react-leaflet`)
- **Backend:** Node.js, Express, TypeScript (`tsx`)
- **Database:** MongoDB with Mongoose
- **Authentication:** Firebase Authentication
- **Real-Time Communication:** Socket.IO

## Local Setup

Make sure you have Node.js and a MongoDB instance (local or MongoDB Atlas) ready.

1. **Install dependencies**

   ```bash
   npm install
   ```

2. **Configure environment variables**

   Copy `.env.example` to `.env` and add your MongoDB connection string:

   ```bash
   cp .env.example .env
   ```

   Edit `.env`:

   ```env
   MONGODB_URI=mongodb://localhost:27017/sewa_db
   FIREBASE_PROJECT_ID=
   VITE_PAYPAL_CLIENT_ID=
   ```

   *(Optional)* Seed the database with sample records:

   ```bash
   MONGODB_URI=mongodb://localhost:27017/sewa_db npx tsx backend/seed.ts
   ```

3. **Start the development server**

   ```bash
   npm run dev
   ```

   Open `http://localhost:3000` in your browser. The Express server serves both the `/api` routes and the Vite React frontend on port `3000`.

## Scripts

- `npm run dev` — Start the Express + Vite development server
- `npm run build` — Build the frontend and bundle the backend into `dist/`
- `npm start` — Run the production build (`node dist/server.cjs`)
- `npm run lint` — Run TypeScript type checking (`tsc --noEmit`)
