FIREBASE HOSTING DEPLOYMENT

This package fixes the static hosting file layout:
- public/index.html is the web app entry point.
- firebase.json points Hosting to the public folder.
- .firebaserc selects the existing Firebase project: unpaid-coupons.

DEPLOY:
1. Extract this ZIP.
2. Open the extracted firebase-deploy folder in VS Code or Command Prompt.
3. Install Firebase CLI if needed:
   npm install -g firebase-tools
4. Sign in:
   firebase login
5. Confirm the selected project:
   firebase projects:list
   The configured project is unpaid-coupons.
6. Deploy:
   firebase deploy --only hosting

IMPORTANT:
This deploys the current HTML as a static website only. It does not connect the app's
localStorage-based accounts, plans, or quotes to Firebase Authentication or Firestore.
Do not use the current browser-stored password/role mechanism for real customer or
employee accounts until it is replaced with secure Firebase Authentication and
server-side authorization / Firestore Security Rules.
