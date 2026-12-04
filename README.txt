REPLAY AI — Android PWA package

FILES
- index.html: your REPLAY interface and existing JavaScript
- manifest.json + icons: app name, icon and standalone display
- sw.js: basic app-shell caching

INSTALL FROM YOUR ANDROID PHONE (FREE)
1. Extract this ZIP on your phone.
2. Open GitHub in Chrome and sign in/create an account.
3. Create a NEW PUBLIC repository named replay-ai.
4. Choose Add file > Upload files. Upload index.html, manifest.json, sw.js,
   icon-192.png and icon-512.png from this extracted folder.
5. Commit the files.
6. In the repository, open Settings > Pages.
7. Under Build and deployment, choose Deploy from a branch; select main and /(root),
   then Save. Wait for GitHub Pages to publish.
8. Open the published HTTPS website in Chrome on Android.
9. Tap ⋮ > Install app (or Install and create shortcut) > Install.

IMPORTANT
- This creates an installable web app (PWA), not a standalone APK.
- Your REPLAY HTML uses online CDNs and a Gemini API request, so internet is needed
  for the complete interface and AI replies. Local browser memory/reminders may work
  in the current browser session/storage, but reminders are not guaranteed to alert
  when the page is closed.
- The HTML sends AI requests directly from the phone to Gemini. Do not hard-code an
  API key into a public HTML file or share a key. Enter your own key only in the
  app's System settings; API usage may have limits or charges depending on the
  provider's current terms.
- This package does not grant background always-on microphone listening or full
  control of other Android apps. The browser version has limited Android access.
