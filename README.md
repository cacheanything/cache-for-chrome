# Cache for Chrome

The whole Cache app in Chrome's side panel: your Library, Search, Ask, and Save for whatever page you're on.

**Cache for Chrome is on the Chrome Web Store:** [Add to Chrome](https://chromewebstore.google.com/detail/gpgjahmiblglfjgolgnfmgcinacopmjd). That's the easiest way to install it, and it updates itself.

The files below are for testers who want a build before it reaches the store. Chrome installs them in developer mode.

## Install a test build

1. On this page, click the green **Code** button, then **Download ZIP**. Unzip it: you get a `cache-for-chrome-main` directory.
   (Or download **cache-for-chrome-0.1.1.zip** from [the latest release](https://github.com/cacheanything/cache-for-chrome/releases/latest) and unzip that: you get `cache-for-chrome-0.1.1`. Either one works.)
2. In Chrome, open `chrome://extensions` and turn on **Developer mode** (top right).
3. Click **Load unpacked** and choose the unzipped directory (the one with `manifest.json` directly inside it).
4. Click the puzzle piece by the address bar, then the icon beside Cache to keep it there.
5. Click the Cache icon, or press ⌘⇧Y (Ctrl+Shift+Y on Windows), to open the panel, then sign in with the code we email you.

Keep the unzipped files where they are: Chrome runs the extension from them.

**"Manifest file is missing or unreadable"?** Chrome was pointed at the wrong directory. Choose the one that has `manifest.json` directly inside it (not a directory above it, and not the zip file itself).

## Good to know

- Saves go into your real Cache account, the same one as the phone app.
- Chrome shows a note about developer mode extensions when it starts. That's normal for anything not from the Web Store.
- To update, download again, replace the files, and click the reload arrow on Cache in `chrome://extensions`.

Questions or problems: [cacheanything.com](https://cacheanything.com)
