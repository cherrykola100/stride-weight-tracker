# Stride

A responsive daily wellness and weight tracking dashboard.

## Run locally

Open `index.html` in a browser, or run a static server from this folder:

```sh
python3 -m http.server 4173
```

Then visit http://localhost:4173.

Daily check-ins, water count, and profile values are stored in the current browser's local storage. They are not synced between devices.

## Current scope

- Sample schedule around a 9–5 workday with morning and evening movement windows.
- Full body strength plan with beginner-friendly options, sets, reps, and rests.
- General calorie and exercise burn estimates. These are illustrative, not personalized medical targets.
- Daily habit checklist, water tracking, and optional weight entry.

## Suggested upskilling roadmap

1. Add an onboarding flow that collects age, height, activity level, dietary preferences, and accessibility needs, then uses a documented and reviewed estimate method.
2. Add weekly trend charts and export/import for user-controlled backups.
3. Add exercise substitutions, progressive overload, and rest-day scheduling.
4. Add a backend account and secure sync only after defining privacy, consent, retention, and deletion behavior.
5. Add clinician-reviewed guidance and automated accessibility, responsive, and security checks before a broader launch.
