# Europart-OT-Tracker
Track extra work hours, calculate overtime automatically, and keep payroll-ready records in one simple place

## Firebase setup

The app uses Firebase Authentication and Cloud Firestore. Configure **Email/Password** and **Google** sign-in in Firebase Authentication. In Firebase Authentication settings, add the app's GitHub Pages domain to the authorized domains for Google sign-in.

Create a Firestore database, then publish the rules in `firestore.rules` using the Firebase Console (**Firestore Database → Rules**) or Firebase CLI. The initial HR/Payroll administrator is `M.Asarudeen@europart.net`; keep the matching bootstrap email in both the app and Firestore rules. That account signs in and initializes the shared employee and overtime data. Existing records saved in that browser's local storage are imported on first initialization.

The initial administrator can add additional administrator email addresses from the **Admin Users** tab. Those users must also have a Firebase Authentication account with the same email address. Employee details and overtime records are shared in Firestore; only HR/Payroll admins can add, edit, or delete overtime records. Payroll rates and amounts are stored separately and readable/writable only by admins through the Firestore rules.

The Firebase web API key is included in the client app by design; restrict it in Google Cloud Console to the app's GitHub Pages referrer and only the APIs this app uses. Firestore Security Rules, not API-key secrecy, protect stored data.

HR/Payroll admins also have an **HR Records** dashboard with all-time entries, year/month filters, period totals, and Excel export for the selected period. Payroll amounts in this historical view are calculated using the employee's current hourly rate.

Use the **Dark/Light** button in the header to change the theme. The selection is saved on the current device; before a manual selection, the app follows the device's color preference.

The **OT Records** view can filter entries by payroll cycle, running inclusively from the 21st of the previous month through the 20th of the selected month. Filtered records can be exported to Excel; adding a record while a cycle is selected defaults its date to that cycle, and the date can still be edited.

Non-admin users have read-only access to overtime records. Publish the current `firestore.rules` after rule changes so record write protection is enforced in Firestore as well as in the app.

## Installable web app

The GitHub Pages site includes `manifest.webmanifest`, 192px/512px app icons, and a service worker for PWABuilder's installability checks. After Pages deploys, submit `https://asarudeenecemec-tech.github.io/Europart-OT-Tracker/` to PWABuilder and choose its Android packaging option. Keep the signing key and passwords securely backed up. A Trusted Web Activity needs the generated Digital Asset Links file hosted at the origin root (`https://asarudeenecemec-tech.github.io/.well-known/assetlinks.json`) for verified full-screen launch.
