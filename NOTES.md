# DueDay notes

## Run it

1. In the project folder, run `node helper/server.js`.
2. In a second terminal, run `.\\node_modules\\.bin\\expo.cmd start --lan` (this computer does not expose `npx`; the local Expo CLI is the SDK-matched equivalent).
3. Scan the Expo Go QR code while the phone and computer use the same Wi-Fi.

If Expo Go shows `HTTP response error 500` or `UnexpectedServerError`, run
`.\\node_modules\\.bin\\expo.cmd logout`, then `.\\node_modules\\.bin\\expo.cmd login`, and start Expo with
`.\\node_modules\\.bin\\expo.cmd start --offline --go`. Do not combine `--offline` with `--lan`; scan the new QR code from that terminal.

The helper listens on port 3001. The AI key comes from getKey() in helper/keygen.js; the app never receives the key or the MindDo token. Put the MindDo settings in `.env`. Expo LAN mode is required so the phone can reach the computer helper. If Expo is running through a tunnel, use LAN mode instead.

## Web / Vercel

- Web support uses the SDK 58-compatible react-dom, react-native-web, and @expo/metro-runtime packages. The Expo SDK stays 58.
- On web, the full app is centered inside a phone-sized frame about 400 pixels wide. Expo Go keeps its original native layout.
- For local web testing, start the helper, then run `.\node_modules\.bin\expo.cmd start --web`. The local web app uses the helper; a deployed web app uses the Vercel function in `api/ai.js`.
- Vercel uses `vercel.json` to run `expo export -p web`, serve `dist`, and send app pages to the SPA.
- In Vercel Project Settings, add `KEYGEN_URL` and `KEYGEN_TOKEN` as environment variables, then deploy from the GitHub repository. No other Vercel setting is required for this app. Do not add `OPENAI_API_KEY`.

## Done

- Expo SDK 58 is kept because Expo Go on the phone supports SDK 58. The project uses `expo ~58.0.25`.
- MVP 1: paste assignment text and let AI find a clear due date.
- MVP 2: save a local phone reminder before the due date. Lock-screen wording is general: “You have schoolwork due soon.”
- MVP 3: save assignments on the phone and show them sorted by due date.
- MVP 4: ask a question answered only from the saved assignments.
- The AI helper sends the instructions from `BRIEF.md` with every OpenAI request and uses the `gpt-5.6-luna` model named here.
- The app shows whether each date came from the pasted assignment text or was entered by the student, asks the student to confirm uncertain dates, and includes an incorrect-date report button.
- Saved assignments can be deleted or have their due dates changed; saved reminders are cancelled or replaced with the change.
- `expo-notifications` local notifications work in Expo Go; remote push notifications are not part of this version.
- MindDo supplies a temporary AI key through getKey(), which keeps it cached until expiresAt and refreshes it once if OpenAI rejects it.
- After each save point, push it to GitHub.

## Check the MVP features in 2 steps each

1. AI date extraction: Paste `Science project is due Friday, December 4, 2026` and tap `Find due date with AI`.
2. Confirm the date appears, then tap `Save assignment & reminder`.

1. Phone reminder: Allow notifications when the phone asks and save an assignment due tomorrow after the day-before time. If notifications were denied, tap `Set phone reminder` on the saved assignment after enabling them.
2. Wait about one minute for the demo reminder, or use a far-future date to test the normal day-before schedule.

1. Sorted list: Save two assignments with different due dates.
2. Check that the earlier date appears first under `Your due dates`.

1. Safe AI question: Save at least two assignments and ask `What is due first?`.
2. Check that the answer uses only the assignments saved on this phone.

## Maybe Later

- The user can report an incorrect date the AI found.
- The user can choose general lock-screen reminders that hide assignment names.
- The user can mark an assignment done so its reminders stop.
- The user can choose how early reminders come, like one day before.
- The user can break a big project into smaller tasks with their own dates.
- The user can mute reminders for a chosen time.
- The user can see a weekly view of what is due.
