# Turning on Google sign-in, cloud saves and friends

Without this setup the game works fully offline, keeping saves in the browser. These steps
connect it to a free Firebase project so players can sign in with Google, keep their
games in their account and add friends.

Use a **new** Firebase project for Eclipse. Don't reuse Tumult's: the security rules
below would replace Tumult's rules.

## 1. Create the Firebase project

1. Go to <https://console.firebase.google.com> and click **Create a project**. Name it `eclipse`.
   Google Analytics isn't needed.
2. In the project, click the **web** icon (`</>`) to add a web app. Name it `Eclipse`.
   You don't need Firebase Hosting for this step.
3. Firebase shows a `firebaseConfig = { ... }` block. Copy it.

## 2. Paste the config into the game

Open `index.html`, find this line near the top of the script:

```js
const FIREBASE_CONFIG={};
```

and replace `{}` with your config, for example:

```js
const FIREBASE_CONFIG={apiKey:"AIza…",authDomain:"eclipse-xxxx.firebaseapp.com",projectId:"eclipse-xxxx",storageBucket:"eclipse-xxxx.appspot.com",messagingSenderId:"…",appId:"…"};
```

This config isn't a secret: every player's browser receives it. GitHub may still send
a "Google API Key" alert about it, which you can dismiss as a false positive once step 5
is done.

## 3. Switch on Google sign-in

Go to **Build → Authentication → Get started → Sign-in method → Google**, enable it,
pick a support email and click **Save**.

Under **Authentication → Settings → Authorized domains**, add the web address the game
will be played from, for example `jonathankm7.github.io`. `localhost` is already listed.

## 4. Create the database and add the rules

1. Go to **Build → Firestore Database → Create database**. Choose a location near
   your players and start in **production mode**.
2. Open the **Rules** tab, replace everything with the contents of `firestore.rules`
   from this repo, and click **Publish**.

## 5. Lock the API key to your site (recommended)

In <https://console.cloud.google.com/apis/credentials> (same project), open the
**Browser key**:

- **Application restrictions → Websites:** add `https://jonathankm7.github.io/*` and
  `http://localhost/*`.
- **API restrictions:** restrict it to *Identity Toolkit API*, *Token Service API* and
  *Cloud Firestore API*.

## What's stored

| Path | What | Who can read it |
|---|---|---|
| `users/{uid}/saves/{slot}` | Saved games | Only that player |
| `profiles/{uid}` | Username, player ID, credits, ship, location, last seen (never the Google name or email) | Any signed-in player |
| `codes/{code}` | Player ID → player | Any signed-in player |
| `friends/{uid}/list/{friend}` | Who a player has added | That player and the friend |
| `inbox/{uid}/from/{sender}` | Friend requests | The recipient |

The free Spark plan easily covers a small group of players.
