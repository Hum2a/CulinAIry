# Deployment

The client and the API are separate processes. The repository has no Render blueprint or GitHub Actions workflow; hosting is configured in the host's dashboard.

The UI source calls this API origin:

`https://culinairy-server.onrender.com`

HTML metadata has also referred to `https://culinairy-239n.onrender.com` and `https://culinairy.app`. Treat those as historical deployment names. Confirm in the host dashboard before linking them as a live site. This repository does not ship a checked-in production URL that is guaranteed to stay up.

## API

- Root directory: `server`
- Start command: `npm start` (`node server.js`)
- Bind: the app uses `process.env.PORT` when set, otherwise `5000`. On Render, set the service to the platform `PORT` (the app already reads it).
- Required environment: `OPENAI_API_KEY`
- Firebase: `server/src/firebase/firebaseAdmin.js` reads a service-account JSON from an absolute path. On Render, mount that JSON as a secret file and keep the path in source aligned with the mount. Do not commit the JSON.
- The process loads the Admin SDK at startup and runs a Firestore read against a `test` collection, so missing credentials fail boot rather than the first user request.

## Client

- Root directory: `client`
- Build: `npm run build`
- Publish the `client/build` directory as a static site.
- Set every `REACT_APP_FIREBASE_*` variable in the host **before** the build. Create React App bakes them into the bundle; changing them later has no effect until the next build.
- `client/static.json` rewrites every path to `index.html` for hosts that honour it (such as some static platforms). The app also uses hash routing, so `/#/about` works even when the host does not rewrite paths.
- After a frontend deploy, recipe generation still depends on the API host compiled into `InputForm.jsx` and `MealPlanner.jsx`.

## Checks after deploy

1. Open the site, enter a few ingredients, and confirm a recipe comes back.
2. Register or sign in with Google and save a recipe. It should appear under Saved Recipes (Firestore rules must allow the signed-in user to read and write `users/{uid}`).
3. Open the meal planner and generate a plan from those saved recipes.
