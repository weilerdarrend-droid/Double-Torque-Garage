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
