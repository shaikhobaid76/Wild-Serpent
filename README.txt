WILD SERPENT - installable game (PWA)
Developed by OBAIDULLAH SHAIKH - https://obaidshaikh.vercel.app/

FILES
  index.html            the game
  manifest.webmanifest  app name, colours, icons
  sw.js                 service worker (works offline after first load)
  icons/                app icons (192, 512, maskable, iPhone, favicon)

HOW TO PUT IT ONLINE (free, needs HTTPS to install)
  Netlify : app.netlify.com/drop  -> drag this whole folder in
  Vercel  : upload the folder as a new project (no build settings needed)
  GitHub Pages : push the files to a repo, enable Pages

HOW TO INSTALL
  Android Chrome : open the site -> menu -> Install app (or the Install app button in the game)
  iPhone Safari  : Share -> Add to Home Screen
  Desktop Chrome/Edge : install icon in the address bar

Opening index.html directly from a folder works for playing, but installing needs the HTTPS link.
