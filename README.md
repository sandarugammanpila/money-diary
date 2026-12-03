# Vihangi's Money Diary

A personal money diary for Malaysia (RM): payments, Malaysia and Sri Lanka bills, savings pots, money sent home, and Touch 'n Go screenshot reading.
It installs on an Android phone with its own icon, works offline, and saves to the owner's Google account through Firebase. Only the signed-in person can see their diary.

## Files
| File | What it is |
|---|---|
| index.html | The app |
| firebase-config.js | Your Firebase settings (you paste these in) |
| sw.js | Offline support |
| manifest.webmanifest | App name, colours and icon for installing |
| icon-192.png, icon-512.png, icon-180.png | App icons |
| firestore.rules | Security rules to paste into Firebase |

## Setup (about 30–60 minutes, one time)

### 1. Put the files on GitHub
1. On github.com tap **+ → New repository**. Name: `money-diary`. Choose **Public** (free GitHub Pages needs public; the diary data is NOT in the repo, it is in Firebase). Tap **Create repository**.
2. Tap **uploading an existing file** (or **Add file → Upload files**), select all the files above, tap **Commit changes**.

### 2. Turn on GitHub Pages
1. In the repo: **Settings → Pages**.
2. Source: **Deploy from a branch**. Branch: **main**, folder **/ (root)**. Tap **Save**.
3. After 1–2 minutes the address appears: `https://YOUR-USERNAME.github.io/money-diary/`

### 3. Create the Firebase project
1. Go to console.firebase.google.com → **Add project** → name `money-diary` → Google Analytics can be off → **Create**.
   (A new project keeps this diary separate from the garage and gym apps.)
2. On the project home, tap the **Web** icon `</>` → nickname `Money Diary` → **Register app**.
3. Copy the `firebaseConfig` values shown (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId).

### 4. Paste the settings into firebase-config.js
1. In GitHub open `firebase-config.js` → pencil icon (Edit).
2. Replace each `PASTE_...` value with the matching value from Firebase. Keep the quotes.
3. **Commit changes**.

### 5. Turn on Google sign-in
1. Firebase → **Build → Authentication → Get started**.
2. **Sign-in method → Google → Enable**, choose a support email → **Save**.
3. **Settings → Authorized domains → Add domain** → `YOUR-USERNAME.github.io` → **Add**.

### 6. Create the database and add the rules
1. Firebase → **Build → Firestore Database → Create database**.
2. Location: **asia-southeast1 (Singapore)** – closest to Malaysia. Start in **production mode**.
3. Open the **Rules** tab, delete what is there, paste everything from `firestore.rules`, tap **Publish**.

### 7. Install on Vihangi's phone (Android)
1. Open `https://YOUR-USERNAME.github.io/money-diary/` in **Chrome**.
2. Tap **Sign in with Google** and choose her Google account.
3. Tap **Install Money Diary on this phone** on the Home screen (or Chrome **⋮ → Install app / Add to Home screen**).
4. The purple Money Diary icon is now on her home screen.
5. In **⚙ Settings** set her real starting balances and bill due dates.

## Everyday use
- **+** adds a payment, money received, a top up, savings or money sent home.
- **Import**: choose TnG Activity screenshots → **Read screenshot** → check → **Save**. The first time needs internet and takes about a minute; after that it is faster.
- Works without internet; changes go online when the connection is back.

## Updating the app later
Upload the new `index.html` to GitHub. To make sure phones pick up the update quickly, also change `VERSION` in `sw.js` (for example `md-v2`).

## Costs
Firebase's free plan (Spark) is far more than one person needs. GitHub Pages is free.
