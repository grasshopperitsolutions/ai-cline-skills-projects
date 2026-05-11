## Brief overview
This rule captures the preferred technology stack for all new projects, including how to determine if Firebase is needed.

## Default project setup
- All new projects must use Vite as the build tool, React as the UI library, and TypeScript as the language.
- Initialize projects with `npm create vite@latest` using the React + TypeScript template.
- The `index.html` entry point, `src/` directory structure, and TypeScript configuration should follow Vite's default React-TS template conventions.

## Firebase integration
- When starting a new project, **always ask the user** if the project needs authentication, data storage, or any backend services.
- If the user confirms the need for auth or data storage, use Firebase as the backend service: Cloud Firestore (database), Firebase Storage (file storage), and Firebase Authentication (auth).
- Install the Firebase SDK with `npm install firebase`.
- Initialize Firebase in a dedicated `src/firebase.ts` file using environment variables for the config values (e.g., `import.meta.env.VITE_FIREBASE_API_KEY`).
- Cloud Firestore should be the default database choice. Use `getFirestore` and the modular SDK functions (`collection`, `getDocs`, `addDoc`, etc.) in a `src/services/` directory.
- Firebase Auth should be handled in a dedicated `src/services/auth.ts` file using `getAuth` with the modular SDK, always using Google sign-in/register via the `GoogleAuthProvider`.
- The Google sign-in flow must use `signInWithPopup` (or `signInWithRedirect` for mobile-friendly flows) with the `GoogleAuthProvider` instance.
- Firebase Storage should be handled in a dedicated `src/services/storage.ts` file using `getStorage` with the modular SDK.
- If the user does not need auth or data storage, skip Firebase entirely and keep the project lightweight.