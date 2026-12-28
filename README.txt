TOF: Thing of Future — Tilmaamaha App-ka
========================================

Waxyaabaha ku jira galkan (ZIP):
1. icons/
   - icon-192.png (Android & PWA)
   - icon-512.png (PWA & Play Store)
   - icon-maskable-512.png (Adaptive icon for Android)
   - apple-touch-icon.png (iPhone / iPad)
2. manifest.json (Xogta app-ka ee PWA)
3. sw.js (Service Worker si uu app-ku offline ugu shaqeeyo)

Sida loo isticmaalo:
1. Faylkaaga HTML-ka u bixi magaca: index.html oo ku rid isla galkan (la mid ah manifest.json iyo sw.js).
2. Gudaha <head> ee index.html ku dar xariiqyadan:
   <link rel="manifest" href="manifest.json">
   <link rel="apple-touch-icon" href="icons/apple-touch-icon.png">
   <meta name="theme-color" content="#6d3fd6">
3. Dhammaadka index.html (kahor </body>) ku dar:
   <script>
     if ('serviceWorker' in navigator) {
       navigator.serviceWorker.register('./sw.js');
     }
   </script>
4. Soo geli website-kaaga (sida GitHub Pages, Netlify, ama Vercel), kadibna taleefankaaga ka fur oo dooro "Add to Home Screen" ama "Install App".
