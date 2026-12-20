Kazoku Nihongo: install guide
==============================

These files are a complete web app. Put them on any free static host, then
"install" it on each device. Nobody needs a Claude account.

1. HOST IT (one time, about 10 minutes) - GitHub Pages
   a. Make a free account at github.com.
   b. Create a new repository (for example "nihongo"). Public is fine:
      the site holds no personal data. Progress stays on each device.
   c. Click "Add file" > "Upload files" and drag in every file from this
      folder (index.html, sw.js, manifest.webmanifest, the icon PNGs).
      Commit.
   d. Settings > Pages > Source: "Deploy from a branch", Branch: main, / (root).
      Save. After a minute your app is at:
      https://YOUR-USERNAME.github.io/nihongo/

2. INSTALL IT ON EACH DEVICE
   iPad / iPhone: open the link in Safari > Share button > "Add to Home Screen".
   Windows laptop: open the link in Edge > "..." menu > Apps >
      "Install this site as an app". (Chrome: the install icon in the address bar.)
   It opens full screen with its own icon and works offline after the first load.

3. JAPANESE AUDIO
   iPad/iPhone: Settings > Accessibility > Spoken Content > Voices > Japanese,
      download a voice (Kyoko or O-ren).
   Windows: Settings > Time & language > Speech > Add voices > Japanese.
   Edge usually has good online Japanese voices already.

4. MOVING PROGRESS BETWEEN DEVICES
   Progress is saved on each device separately. To move it:
   Me tab > "Copy backup code" on one device, then paste it into
   "Restore from code" on the other (send it to yourself by text or email).
   Newer progress always wins, so it is safe to do both directions.
   Tip: do a backup once a week anyway.

5. UPDATES
   When you get a new index.html, upload it to the same repository
   (replace the old one). Devices pick it up the next time the app is
   opened online.
