# Workout Trackers 🏋️

Simple, personalized workout tracker pages. Check off exercises as you go — progress is saved in your browser (localStorage), and every workout is logged to a history list by date. No build step, no dependencies.

## Pages

Live at **https://katiesharp.github.io/workout-tracker/** — a landing page linking to each person's tracker:

- **Katie** — https://katiesharp.github.io/workout-tracker/katie/ — a menu of her workouts:
  - Hiking Strength — `katie/hiking/`
  - Muscle — `katie/muscle/`
- **Elyse** — https://katiesharp.github.io/workout-tracker/elyse/ — personalized program coming soon (placeholder for now)

Each page keeps its own history under its own localStorage key, so they never collide even on the same device.

## Katie's hiking program

Two ~50–60 minute sessions per week:

- **Day 1 — Strength + Climbing:** Leg Press, Dumbbell Step-Ups, Single-Leg Elevated Hip Thrust + Band, Step-Downs, Hip Abduction Machine, 15 min Incline Treadmill
- **Day 2 — Strength + Endurance:** Leg Press, Step-Downs, Dumbbell Step-Ups, Single-Leg Elevated Hip Thrust + Band, Seated Leg Curl, 15 min Incline Treadmill

## Katie's muscle program

Heavy, low-rep muscle building. Two ~35–40 minute gym days per week, plus an easy walk on off days. Everything is seated or supported, with no hip hinging and little standing, so it's easy to start on low-motivation days.

- **Day A — Legs + Arms:** Leg Press (4 × 6–8), Seated Leg Curl (3 × 6–8), Biceps Curl Machine, Triceps Extension / Dip Machine (3 × 8–12), Ab Crunch Machine (3 × 8–10)
- **Day B — Upper + Arms:** Seated Chest Press, Lat Pulldown (4 × 6–8), Biceps Curl Machine (3 × 8–12), Lateral Raise Machine, Ab Crunch Machine (3 × 8–10)
- **Walk:** an easy off-day walk, logged in minutes

Warm up with 1–2 light sets, rest 2–3 minutes between heavy sets, and add weight once you hit the top of the rep range on every set. Arm isolation work stays at 8–12 reps to go easy on the elbows. A collapsible tips card on the page covers stretching and avoiding elbow and wrist pain.

It has its own saved history, separate from the hiking page.

Tap any exercise name to expand its description and progression tips.

## Adding or editing a program

Each person's page is a self-contained `index.html` in their folder. Edit the `WORKOUTS` object near the top of the `<script>` block — each day has a `label`, a short `tab` name, and a list of exercises with `name`, `scheme`, and `desc`. Mark a day `archived: true` to hide its tab while keeping its history.

To add a new person: copy an existing folder (e.g. `elyse/`), update the name in the page title/header/manifest, change `STORAGE_KEY` to something unique (e.g. `workout-log-sam-v1`), and add a link on the root `index.html`.

## On your iPhone

Open your page (not the landing page), then use *Share → Add to Home Screen* (iPhone) or *menu → Add to Home screen* (Android). It installs like an app with its own icon and launches full-screen straight to your tracker.

Notes:
- Check-off state is stored per date, so each day starts fresh automatically.
- History shows past sessions with a completion badge.
- Data lives in your browser's localStorage, so use the same browser/device to keep your history.
