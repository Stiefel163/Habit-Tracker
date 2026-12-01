# Comeback

A real-life RPG. Productive real-world actions earn XP, level up skills, fill weekly missions and level up your character, from **Level 1 Crook** to **Level 100 Mafia Boss**.

**Core loop:** do a real action → log it in a few seconds → get XP → level up a skill → progress weekly missions → level up your character.

## What's in it

- **Home (slim):** quick-log tiles turn green with ✓ once done today and gold with ⭐ once their weekly goal is reached; level card (tap it for the rank ladder and the XP to the next level and rank), quick log at the top, your vision line, a **cookie jar card** with one of the wins you added yourself (nothing lands there automatically; tap it to see the whole jar in random order and add a win; *Another one ↻* shows a random other), and weekly missions at the bottom.
- **Skills:** 🦾 Strength, 🏊 Swimming, 🇪🇸 Spanish, 🎬 Creator, 🚗 Driving Theory, 🧠 Focus, 🧘 Discipline.
- **Quick logs** (each under 5 seconds):
  - Strength workout (optional split and duration), +50 XP
  - Swim (optional duration), +40 XP
  - **Spanish Day**: one question, *"What got better today?"*, +25 XP. Max one per day. It counts toward **100 Days of Spanish**.
  - **Publish Video**: *"What got better with this video?"*, +100 XP, on the **Road to 100 Videos**. Editing time is logged as Focus hours in the Creator category, so input (hours) and output (videos) stay separate.
  - **Bögen**: a stepper for completed practice sheets, +10 XP each.
  - **Focus hours**: logged afterwards (no timer), by category, 25 XP per hour, minimum 15 min.
  - **Clean Day**: a daily check-in for good behaviour (low social media, no gooning, good sleep times), +10 XP for each one kept, in the 🧘 Discipline skill. Saving again for the same day replaces it.
  - **Stay Hard** (Goggins): two big counters on Home, *Resisted* and *Did it anyway*. One tap is +1 (+5 XP, XP for up to 10 taps a day; every tap still counts).
- **Spanish streak with a Streak Shield:** missing one day uses the Shield and the streak survives. Missing again before it recharges (7 successful days) breaks only the current streak. Days, XP and entries are never lost.
- **Weekly missions** (Monday to Sunday, configurable): 3 stars is a GOOD WEEK, 4 a STRONG WEEK, 5 LOCKED IN, all of them a PERFECT WEEK with +200 bonus XP. The Clean days mission counts from the week of your first check-in, so older weeks keep their stars. Nothing is subtracted.
- **Achievements:** 39 Minecraft-style achievements with odd names, from easy (*Hello World*) to insane (*Are You Even Human?*: 12 focus hours in one day). Some need odd combinations, like lifting and swimming on the same day, or doing all six things in one day. Tap one to see what it takes.
- **Progress:** focus first (today, week, month, lifetime, and a "road to 1,000 hours" per category), then 100 Days of Spanish with the streak and Shield (tap it for the full log: day, date, duration, what you learned), Road to 100 Videos (tap it for every video with its date), skills, your weeks or months (tap one for its stats and missions), and achievements.
- **History:** every logged action by day. Tap ⋯ to remove a mistake.
- **Gestures:** swipe left or right to move between tabs; swipe a sheet down to close it.
- **Rewards:** XP count-up, a filling skill bar, level-up / rank-up / mission / milestone moments, and an optional subtle chime and vibration. No negative XP, no loot boxes, no shame screens.

**Anti-gaming:** one workout, one swim and one Spanish day per calendar day. Focus XP comes from total time, so splitting a session earns nothing extra. Bögen count actual sheets.

## Run it

```bash
npm install
npm run dev          # http://localhost:5173
npm test             # game-rule tests (XP, levels, missions, streak shield, migration)
npm run build        # static site in dist/ (GitHub Pages, Vercel, Netlify)
npm run build:single # one self-contained HTML file in dist-single/
```

## Structure

React 18 + TypeScript + Vite. Data lives in `localStorage` behind a two-method store interface (`load`, `save`), ready to swap for Supabase.

```
src/
  lib/date.ts          local days, 4:00 rollover, Monday weeks
  domain/types.ts      storage model: ActivityLog (Strength, Swim, SpanishDay, PublishedVideo, DrivingLog, FocusLog), Settings
  domain/rpg.ts        game rules, all derived from logs: XP, Player, Skill, WeeklyMission, StreakState, Achievement, rewards
  domain/migrate.ts    loads any earlier version and keeps the original under `legacy`
  data/                DataStore, LocalStore, StoreProvider
  components/          Sheet, Bar, Toast, Reward (overlay + chime), LogSheets (the six quick logs)
  views/               Home, Progress, History, Settings
```

Levels, skills, missions, streaks and achievements are **computed from the activity log**, never stored. They can't drift out of sync, and changing a weekly target updates the whole history consistently.

## Backups

Data lives only on the device: use **Settings → Copy backup** now and then. To move to a new phone or address, paste the backup under **Settings → Backup**.

## On your phone

The app is published automatically to **https://stiefel163.github.io/Habit-Tracker/** by `.github/workflows/deploy.yml` on every push to `main`. It tests, builds and deploys to GitHub Pages in about 1–2 minutes.

1. One time: repo **Settings → Pages → Build and deployment → Source: GitHub Actions**.
2. On the iPhone, open the address in **Safari → Share → Add to Home Screen**. It opens full-screen with its own icon. Android: Chrome → ⋮ → *Add to Home screen*.
3. Updates arrive by themselves: close and reopen the app after a push. Your data stays on the phone. The app also opens offline.
