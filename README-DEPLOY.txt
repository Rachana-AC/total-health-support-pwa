TOTAL HEALTH SUPPORT — VERCEL / PWA PACKAGE

WHAT THIS PACKAGE IS
- A static Progressive Web App (PWA) wrapper for https://totalhealthsupport.com.au/
- It can be hosted on Vercel and added to an Android or iPhone home screen.
- It is NOT an Android APK or an iOS IPA, and it is not an App Store / Play Store submission.

FILES
- index.html: app shell and website wrapper
- manifest.webmanifest: PWA name, display mode, theme and icons
- sw.js: service worker for caching the local app shell
- icons/: app icons, including an iOS 180x180 touch icon

DEPLOY ON VERCEL USING GITHUB
1. Extract this ZIP on your computer.
2. Open https://github.com and sign in.
3. Click the + icon > New repository.
4. Repository name: total-health-support-pwa
5. Choose Private or Public, then click Create repository.
6. In the new repository, choose Add file > Upload files.
7. Open the extracted folder and select ALL ITEMS INSIDE it (index.html, manifest.webmanifest, sw.js, icons folder, README-DEPLOY.txt). Do not upload only the ZIP file and do not create an extra nested folder level.
8. Drag the selected items into GitHub's upload area.
9. Scroll down, enter a commit message such as "Add Total Health Support PWA", and click Commit changes.
10. Go to https://vercel.com and sign in (or create an account).
11. Click Add New > Project.
12. Import the GitHub repository named total-health-support-pwa. Authorize Vercel to access it if asked.
13. In Configure Project, use:
    Framework Preset: Other
    Root Directory: ./
    Build Command: leave blank / no override
    Output Directory: .
    Install Command: leave blank / no override
14. Click Deploy. When deployment succeeds, open the generated https://....vercel.app URL.

INSTALL ON ANDROID
1. Open the deployed URL in Chrome.
2. Open Chrome's menu (three dots).
3. Choose Install app or Add to Home screen (wording varies).
4. Confirm. The icon should appear on the home screen/app list.

INSTALL ON IPHONE
1. Open the deployed URL in Safari (not an in-app browser).
2. Tap the Share button.
3. Scroll and choose Add to Home Screen.
4. Edit the name if desired, then tap Add.

IMPORTANT LIMITATION TO CHECK BEFORE SHARING
This app loads https://totalhealthsupport.com.au/ inside an iframe. The target website must allow iframe embedding. If it blocks embedding through its security headers, the app shell may install but the website content may not display inside it. The app also needs an internet connection to show the remote website; the service worker only caches the local app shell, not the full remote website.

TROUBLESHOOTING
- If Vercel shows a 404, confirm index.html is at the repository root (not inside another folder).
- If the install option does not appear on Android, open the URL in Chrome and confirm it is served over HTTPS and the manifest/service worker load successfully.
- On iPhone, use Safari > Share > Add to Home Screen.
- If the app opens but the website area is blank, check whether totalhealthsupport.com.au permits iframe embedding. This requires a change to the website's own hosting/security configuration or a different integration approach.
