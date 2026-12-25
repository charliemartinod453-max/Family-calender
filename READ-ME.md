# Family Calendar setup (once, about 15 minutes, on a computer)

## 1. Make the shared storage (free Firebase plan)
1. Go to console.firebase.google.com and create a project.
2. Build > Firestore Database > Create database (production mode).
3. Open the Rules tab, replace everything with this, and press Publish:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /calendars/FaMiLycalender3141/events/{event} {
      allow read, write: if true;
    }
  }
}
```

4. Project settings > Your apps > Web (</>). Copy the lines inside `firebaseConfig = { ... }` into config.js between the braces.

## 2. Put it online
Unzip, edit config.js, then drag the whole folder onto app.netlify.com/drop. Keep the site by signing in to a free account.

## 3. Install on phones
- Android (Chrome): open the link > menu ⋮ > Add to Home screen / Install app.
- iPhone (Safari): open the link > Share > Add to Home Screen.
Open it and type the code: FaMiLycalender3141

## Bringing in Google, Apple and Proton events
Export an .ics file, then press Import. Importing is a copy, not live sync.
- Google: calendar.google.com > Settings > Import & export > Export (unzip it).
- Apple: Mac Calendar app > File > Export.
- Proton: Proton Calendar web > Settings > your calendar > Export.

## Good to know
- Anyone who has both the link and the code can add, edit and delete. Share them only with family.
- In-app alerts only fire while the app is running. For alerts when it is closed, open an event and tap "Add to my phone's calendar". Later edits don't update that copy.
- Complex repeats (such as "second Tuesday") may import simplified. Check them.
