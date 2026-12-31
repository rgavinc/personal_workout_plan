# Personal Workout Plan: Firebase & Gemini AI Integration Plan

This document outlines the step-by-step plan to upgrade the static `personal_workout_plan` web app into an authenticated, AI-powered workout tracker with a cloud backend, while keeping costs near zero. We also plan to rebuild the frontend as a **React app** (installable as a standalone PWA on your phone's home screen).

---

## Phase 1: Local Data Backup (Immediate First Step)
Before changing any frontend logic or adding authentication, we must safely extract and back up your existing workout data from your phone's browser storage (`localStorage` / `IndexedDB`).

1. **Create a temporary Export/Backup button or bookmarklet** (or use mobile browser dev tools) to dump your phone's current workout history and preferences into a `.json` file.
2. **Verify the backup** by sending/saving that JSON file locally so we can import it into Firebase once the backend is ready.
3. **Keep a fallback copy** of the current `docs/index.html` behavior until the cloud migration is confirmed.

---

## Phase 2: Architecture & Cost-Control Strategy

### 1. Backend: Firebase (Spark / Free Tier or Blaze with strict limits)
* **Firebase Authentication:** Google Sign-In (or Email/Password) to securely authenticate users and isolate their data.
* **Cloud Firestore:** Stores user profiles, workout memory, daily focus schedules, and workout logs.
* **Cloud Functions (Recommended for API security):** Proxies calls to the Gemini API so your API key is never exposed in the frontend `docs/index.html`.
  * *Note: Cloud Functions require the Blaze plan, which has a generous free tier. Set strict Google Cloud Budget Alerts (e.g., \$1, \$5).*

### 2. AI Engine: Google Gemini API
* **Model Selection:** Use the cheapest, fastest tier available (e.g., **Gemini Flash** / **Flash-Lite** tier) to maximize your free credits/tier.
* **Rate Limiting (1 Request / Minute):**
  * **Client-side:** Disable the "Generate Next Workout" / "Submit Feedback" button for 60 seconds after a request.
  * **Server-side (Firestore):** Store a `lastAiRequestAt` timestamp on the user's document. In the Cloud Function, reject any request if `Date.now() - lastAiRequestAt < 60000`.
* **Context Optimization (Saving Tokens):**
  * Do **not** send the entire 585KB `docs/workouts.json` on every prompt.
  * Instead, send a **lightweight index** (just exercise names, IDs, equipment, and target muscle groups—or only the subset matching that day's focus). Once Gemini selects the exercises by ID/name, the frontend matches them with the full details and local `.svg` images from `docs/images/in_use/`.

---

## Phase 3: Firestore Data Schema

```json
users/{userId}
  ├── profile: {
  │     email: string,
  │     lastAiRequestAt: timestamp
  │   }
  ├── memory: {
  │     goals: string,              // e.g., "Build strength, keep workouts under 45 mins"
  │     equipment: string[],        // e.g., ["dumbbells", "kettlebell", "bodyweight"]
  │     weeklySchedule: {           // What to focus on each day
  │       monday: "Upper Body",
  │       tuesday: "Lower Body / Explosiveness",
  │       wednesday: "Core & Conditioning",
  │       ...
  │     },
  │     preferences: string         // Rolling short summary updated after feedback
  │   }
  ├── workoutLogs/{logId}: {
  │     date: timestamp,
  │     exercisesCompleted: [
  │       { name: string, sets: number, reps: string, weight: string, time: string }
  │     ],
  │     userFeedback: string,       // e.g., "Goblet squats felt too easy, shoulders were tired"
  │     nextTimeRequests: string    // e.g., "Swap jumping lunges for something lower impact"
  │   }
  └── nextPlannedWorkout: {
        generatedAt: timestamp,
        focus: string,
        rationale: string,          // Short note from Gemini explaining the choices
        exercises: [
          {
            id: string,             // Matches key in docs/workouts.json
            sets: number,
            reps: string,
            weight: string,
            restSeconds: number,
            notes: string
          }
        ]
      }
```

---

## Phase 4: Step-by-Step Implementation Roadmap

1. **Extract Phone Data:** Add a quick one-click "Export Local Data" button to the app, push it, tap it on your phone, and save the JSON backup.
2. **Firebase Project Setup:**
   * Create a Firebase project and enable **Authentication** (Google Sign-In) and **Firestore**.
   * Add Firestore Security Rules so users can only read/write their own `users/{userId}` document.
3. **Prepare Lightweight Exercise Catalog:**
   * Write a small Python script (next to `scrape_workouts_to_json.py`) to generate a compact `exercise_index.json` (name, muscle groups, equipment) from `docs/workouts.json` for cheap Gemini prompting.
4. **Build the Backend Proxy (Gemini Integration):**
   * Create a Firebase Cloud Function that:
     1. Verifies the user's Firebase Auth token.
     2. Enforces the 1-request-per-minute rate limit.
     3. Sends Gemini: `memory` + last 3 `workoutLogs` + today's focus + relevant exercises from `exercise_index.json`.
     4. Uses **Structured Outputs (JSON Schema)** so Gemini always returns valid JSON matching `nextPlannedWorkout`.
     5. Saves the result to Firestore and updates `lastAiRequestAt`.
5. **Migrate the Frontend to React (PWA):**
   * Rebuild `docs/index.html` as a React app (e.g., Vite + React), keeping the existing look and features.
   * Make it an installable **Progressive Web App**: add a `manifest.json` (name, icons, `display: standalone`) and a service worker (e.g., `vite-plugin-pwa`) so it can be added to your phone's home screen and run like a standalone app, with offline caching.
   * Deploy the built output to the same host (e.g., GitHub Pages from `docs/`, or Firebase Hosting).
6. **Update the Frontend (React components):**
   * Add a Sign-In / Sign-Out screen.
   * Add a "Settings / Weekly Focus" panel to edit `memory`.
   * Add an "End of Workout Feedback" text box that submits the log and triggers Gemini to generate the next session.
   * Map Gemini's returned exercises back to `docs/workouts.json` and local SVGs in `docs/images/in_use/`.
7. **Import Your Backup:** Run a one-time import in the app (or via script) to load your backed-up phone JSON into your new Firestore profile.

---

## Phase 5: Future Enhancements (Optional)
* Add push notifications / workout reminders via the PWA.
* Scrape additional exercises if you find gaps in `docs/workouts.json`.
* Add a progress chart view for key lifts (weight/reps over time).
* Add a "Fallback / Offline" button to shuffle a workout locally if you are offline or hit your 1/min limit.