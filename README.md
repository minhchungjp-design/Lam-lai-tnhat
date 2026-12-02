# Little Japanese PWA

## Deploy
Upload the contents of this folder to the root of a GitHub repository, then enable GitHub Pages.

## Install
- iPhone/iPad: open the deployed HTTPS address in Safari → Share → Add to Home Screen.
- Android: open the HTTPS address in Chrome → Install app / Add to Home screen.
- Windows: open the HTTPS address in Edge or Chrome → Install app.

## Offline and data
Open the app once while online so the app shell, Tailwind CDN script, and fonts can be cached. The service worker provides the app shell offline after that.
The original application logic and localStorage data handling are retained. Saved data belongs to the browser and website origin on that device; it is not automatically synchronized between devices or browsers.

## Notes
The original HTML references a local background image named `15_gettyimages-696700478_super_resized.jpg`, which was not included with the uploaded HTML. The original Unsplash fallback remains in place. Internet-dependent images, speech voices, and external assets may still need a connection.
