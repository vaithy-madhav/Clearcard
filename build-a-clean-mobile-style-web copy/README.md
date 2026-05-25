# ClearCard Prototype

ClearCard is a frontend prototype for patient insurance-card organization and a receptionist portal flow.

## Firebase Setup

This prototype uses Firebase Authentication and Firestore for fake profile data only.

1. Create a Firebase project at `https://console.firebase.google.com/`.
2. Add a Web App in Project Settings.
3. Copy the Firebase config object.
4. Open `index.html`.
5. Replace the placeholder `firebaseConfig` values near the top of the `<script type="module">` block.
6. In Firebase Console, enable Authentication > Sign-in method > Email/Password.
7. Create a Firestore database.
8. Run the app from a local server, for example:

```bash
python3 -m http.server 4173
```

Then open:

```text
http://localhost:4173/
```

## Firestore Data Shape

Each user profile is saved under:

```text
users/{firebaseAuthUser.uid}
```

The prototype saves only fake profile fields:

- ClearCard ID
- name
- email
- date of birth
- phone
- address

## Important

This is not HIPAA-compliant. Do not use it for real healthcare, insurance, medical, or sensitive personal information.

Insurance cards in the prototype are fake/demo data only.
