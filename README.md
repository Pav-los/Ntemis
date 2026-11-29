# Οδηγός εγκατάστασης (GitHub Pages + Firebase, δωρεάν)

## 1. Δημιούργησε project στο Firebase
1. Πήγαινε στο https://console.firebase.google.com και πάτα **Add project** (δώσε όνομα, το Analytics δεν χρειάζεται).
2. **Build → Authentication → Get started → Sign-in method → Email/Password → Enable** και αρκεί το Email/Password (το Email link δεν χρειάζεται). Save.
3. **Build → Firestore Database → Create database** (production mode, περιοχή π.χ. `eur3`).
4. Στο Firestore πήγαινε στην καρτέλα **Rules**, κάνε επικόλληση το περιεχόμενο του `firestore.rules` και πάτα **Publish**.
5. **Project settings (γρανάζι) → Your apps → Web (`</>`)** → κάνε εγγραφή της εφαρμογής και αντίγραψε το `firebaseConfig`.

## 2. Βάλε τα στοιχεία στο index.html
Στο πάνω μέρος του script, αντικατέστησε τα `ΒΑΛΕ_ΕΔΩ` με τα `apiKey`, `authDomain`, `projectId`, `appId`.
Το `OWNER_EMAIL` (και στο `firestore.rules`) είναι το email σου. Αν θέλεις άλλο, άλλαξέ το και στα δύο.
Το apiKey του Firebase δεν είναι μυστικό, η ασφάλεια έρχεται από τους κανόνες.

## 3. Ανέβασε στο GitHub
1. Φτιάξε repository και ανέβασε το `index.html`.
2. **Settings → Pages → Branch: main / root → Save**.
3. Μετά από λίγο το σάιτ θα είναι στο `https://ΟΝΟΜΑ.github.io/ΟΝΟΜΑ-REPO/`.

## 4. Εξουσιοδότησε το domain
Firebase → **Authentication → Settings → Authorized domains → Add domain** και πρόσθεσε `ΟΝΟΜΑ.github.io`.
Χωρίς αυτό δεν θα δουλεύει η σύνδεση από το GitHub.

## 5. Δοκίμασε
Άνοιξε το σάιτ → **Εγγραφή** με το email σου (`OWNER_EMAIL`) και έναν κωδικό. Θα σου έρθει email επιβεβαίωσης: πάτα τον σύνδεσμο και μετά «Το επιβεβαίωσα» και θα δεις τον πίνακα γυμναστή. **Κάνε αυτή την εγγραφή πρώτος**, πριν δώσεις το σάιτ σε κανέναν. Με άλλο email θα δεις τη σελίδα ασκούμενου.

## Σημειώσεις
- Ως «όνομα χρήστη» χρησιμοποιείται το email. Ο κωδικός πρέπει να έχει τουλάχιστον 6 χαρακτήρες και υπάρχει κουμπί «Ξέχασα τον κωδικό» (στέλνει email επαναφοράς).
- Οι πελάτες δεν χρειάζεται να επιβεβαιώσουν το email τους. Μόνο ο λογαριασμός γυμναστή το απαιτεί, για να μην μπορεί κάποιος να εγγραφεί με το δικό σου email.
- Το δωρεάν πλάνο (Spark) του Firebase φτάνει και με το παραπάνω για μερικές δεκάδες πελάτες.
- Τα ραντεβού μένουν ακυρώσιμα από τον πελάτη μέχρι να έρθει η ώρα τους, και το χρέος μετράει όλες τις κλεισμένες ώρες.
