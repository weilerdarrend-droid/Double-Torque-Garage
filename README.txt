DOUBLE TORQUE GARAGE — VERSION 1.0 TEST BUILD

This is a static, mobile-first Progressive Web App configured for your existing Firebase project.
Your data is stored in the vehicles and oilChanges Cloud Firestore collections. No Supabase or paid
Google Cloud services are used. The included rules match the rules you already published. Leave
your database rules in place. The project currently authorizes Darren's account only.

DEPLOY ON GITHUB PAGES
1. Extract the ZIP. Create a new GitHub repository, e.g. Double-Torque-Garage.
2. Upload the extracted CONTENTS (index.html, app.js, style.css, manifest.webmanifest, sw.js,
   .nojekyll, and assets folder) to the repository root. Do not upload the ZIP itself.
3. Settings > Pages > Deploy from a branch > main / (root) > Save.
4. When Pages shows its HTTPS address, look it up in Safari on your iPhone.
5. In Firebase Authentication > Settings > Authorized domains, add the Pages host name
   (e.g. your-account.github.io, without the /repository path), if it isn't there already.
6. Sign in with your existing Firebase account. Do not create a second account during testing.
7. Safari > Share > Add to Home Screen; enable Open as Web App if shown.

TEST IN THIS ORDER
- Start with local demo mode if you want; demo data is separate from the cloud and isn't uploaded.
- Sign in, add one vehicle manually, save it, and reopen the app on the PC and iPhone.
- Add 22,458 miles on 2026-12-22 at 5,000 miles / 6 months. Expected 27,458 miles or June 22, 2027.
- Check that service history and sticker are populated, and print on a single sheet at actual size.
- Try manually decoding a VIN and then a close, clear photo of its barcode/text. Review and confirm
  the recognized VIN before lookup; NHTSA may not return every field. Engine swaps require overrides.
- Sign out and back in to check cloud persistence. Export a JSON backup from Settings.

NOTES
- Firebase client configuration is public. Your published rules are what protect records.
- The app requires an internet connection for cloud sign-in, sync, VIN decoding and initial camera
  recognition library downloads. No image files are stored in Firebase. Camera recognition runs
  in the browser using BarcodeDetector where available, ZXing and Tesseract OCR as fallbacks.
  Actual iPhone camera and cloud integration have not been tested in this environment.
- The oil and filter fields are manually entered; VIN lookup identifies the vehicle, not its
  service fluid specifications. Confirm against manufacturer/parts catalog before use.
- 5,000 miles / 6 months is an editable example default, not a universal factory specification.
- Sticker is 900 x 600 pixels and print CSS specifies 3 x 2 inches. Select actual size/no scaling;
  browsers, AirPrint, printer stock and PNG DPI metadata may affect printed size. Test one first.
- Export creates a JSON backup of all current records. Import/restore UI not included yet.
- To add Ty later, create him in Authentication and update Firestore access rules before he signs in.
- Keep a backup before making live changes or testing delete operations.

V1.1 UPDATE — EXISTING GITHUB REPOSITORY
Back up records in Settings first. Only app.js, style.css and sw.js have changed.
Upload those three files from the V1.1 update ZIP to the repository ROOT, replacing the files
with matching names. Commit, allow Pages to deploy, and reload. On iPhone, close/reopen installed
app or refresh Safari after deployment. You do NOT need to upload assets again or change Firestore
rules. Existing vehicle documents and service history remain in place.

NEW FEATURES
- After VIN decode, candidate vehicle images are searched via Wikimedia Commons. Choose a matching
  photo, review the attribution and save. They are representative images, not VIN-specific.
  Existing vehicles: Edit vehicle > Find photos. A personal photo can be compressed to under about
  160 KB as a JPEG inside the vehicle document. No Firebase Storage bucket is used; document
  storage is still used. You can remove or replace a photo. Model details (not VIN) go to Commons.
- AI-assisted specs: Edit vehicle > Find service specifications > Copy research prompt. Paste it
  in ChatGPT, ask it to research direct manufacturer sources, copy the resulting JSON and paste
  into the app. Import for review, confirm individual fields against sources and save. This is
  not an automatic embedded AI search; no API key, additional backend or paid service is required.
  Existing manually entered fields are not automatically erased. Factory interval is distinct
  from preferred interval, which still drives new service calculations.
- Sticker > Print letter sheet: choose one of ten positions on an intact letter-size sheet.
  Layout is two columns of 3 x 2-inch stickers with small gaps. This is for uncut printable film;
  it is not guaranteed to match pre-cut Avery or other templates. Print a plain-paper test,
  set scale to actual size, and disable print headers/footers. Do not re-feed cut/peeling media.
- No changes to Firebase permissions or collection names. Test one vehicle and one print first.
