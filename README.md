# Epiphany: go live

## 1. Make the Firebase project (free)
1. Open https://console.firebase.google.com and create a project.
2. **Authentication > Sign-in method:** turn on **Google** and **Email/Password**.
3. **Firestore Database:** create a database. Pick a Mumbai or Delhi region if most users are in India. The region can't be changed later.
4. **Firestore > Rules:** paste everything from `firestore.rules` and press Publish. Don't use "test mode", as it lets strangers read data.

## 2. Connect the website
1. **Project settings > General > Your apps:** add a Web app.
2. Copy its four settings into `config.js`.

These settings are meant to be public. A service account key is not, so never put one in this folder.

## 3. Put it online
**GitHub Pages:** upload `index.html`, `config.js` and the whole `scenes` folder to a repo and turn on Pages. Then in Firebase, open **Authentication > Settings > Authorized domains** and add your address, for example `yourname.github.io`.

## 4. Check it
1. Log in with Google on your laptop and add a task.
2. Log in with the same account on your phone. The task should be there.
3. Create an email account too, and try "Forgot password?".

## Before you charge money
- The Plus and Pro buttons are only a free trial. Anyone can press them.
- Real payments need a small server that checks each Razorpay payment and stores the paid plan. `openCheckout` in `index.html` is where the payment window goes.
- Add privacy, terms, refund and contact pages.
