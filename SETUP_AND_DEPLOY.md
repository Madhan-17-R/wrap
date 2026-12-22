# Wrap Up of 2026 — Setup & Deployment Guide

This project is built with **React + TypeScript + Vite + Tailwind CSS + Firebase Authentication (Google Sign-In) + Cloud Firestore**, configured with strict zero-trust Firestore Security Rules and ready for deployment on Vercel.

## 1. Local & AI Studio Firebase Configuration
In this workspace, Firebase is already provisioned and configured in `firebase-applet-config.json`.
To use your own Firebase project (or deploy separately), update `.env.example` → `.env.local` with your values:

```env
VITE_ADMIN_EMAIL="your-admin-email@gmail.com"
VITE_FIREBASE_API_KEY="YOUR_FIREBASE_API_KEY"
VITE_FIREBASE_AUTH_DOMAIN="YOUR_PROJECT_ID.firebaseapp.com"
VITE_FIREBASE_PROJECT_ID="YOUR_PROJECT_ID"
VITE_FIREBASE_STORAGE_BUCKET="YOUR_PROJECT_ID.appspot.com"
VITE_FIREBASE_MESSAGING_SENDER_ID="YOUR_SENDER_ID"
VITE_FIREBASE_APP_ID="YOUR_APP_ID"
VITE_FIREBASE_DATABASE_ID="(default)"
```

> **Note:** Client-side `VITE_ADMIN_EMAIL` is for UI convenience only. Real authorization is enforced server-side in `firestore.rules`.

## 2. Firebase Console Setup (for your own project)
1. Go to [Firebase Console](https://console.firebase.google.com/) and create or open your project.
2. **Enable Google Sign-In**: Authentication → Sign-in method → Google → Enable.
3. **Create Cloud Firestore Database**: Firestore Database → Create database → Production mode.
4. **Authorize Domains**: Authentication → Settings → Authorized domains → add your Vercel domain (e.g., `wrap-up-2026.vercel.app`).
5. **Deploy Firestore Security Rules**:
   - Edit `firestore.rules` and confirm the admin email inside `isAdmin()` matches your verified Google email.
   - Install Firebase CLI (`npm install -g firebase-tools`), run `firebase login`, and deploy `firestore.rules` via `firebase deploy --only firestore:rules`.
   - Alternatively, paste the contents of `firestore.rules` into **Firestore Database → Rules** and click **Publish**.

## 3. Data Privacy & Security Architecture
- `/submissions/{uid}`: Each friend may create their own entry **once** (keyed by their authenticated Firebase UID), atomically paired with a receipt in `/receipts/{uid}`.
- Friends **cannot** read, list, update, or delete any submission document (including their own) even via direct Firestore queries.
- `/receipts/{uid}`: Stores only `{ uid, submittedAt }` so returning friends see the sealed-envelope Thank-You page without exposing any feedback content.
- `/admin`: Protected by Firebase Auth Google Sign-In **and** `firestore.rules` checking `request.auth.token.email_verified == true` and matching the owner's email (or presence in the server-managed `/admins/{uid}` collection).

> Please review and test `firestore.rules` in the Firebase Console Rules Playground before sharing broadly.

## 4. Step-by-Step Vercel Deployment
1. Push this project folder to a GitHub repository.
2. Log into [Vercel](https://vercel.com/) and click **Add New → Project**.
3. Import your GitHub repository.
4. Set Framework Preset to **Vite** (`npm run build`, output directory `dist`).
5. Add the environment variables from `.env.example` under **Project Settings → Environment Variables**.
6. Click **Deploy**. The included `vercel.json` handles SPA routing so `/admin` works on direct links and page refreshes.
7. Copy your live Vercel URL and add it to **Firebase Console → Authentication → Settings → Authorized domains**.
