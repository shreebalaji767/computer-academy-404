# Hacker University

A dark-terminal computer-learning parody platform built with plain HTML, CSS and JavaScript. No build step, backend, package manager or API keys.

## Features
- Responsive dashboard and six learning tracks (24 lessons).
- Searchable course directory and lesson completion tracking.
- XP, ranks, achievements, quiz scores and printable certificate.
- Safe simulated terminal: help, about, whoami, date, ls, pwd, courses, status, joke, matrix and clear.
- JavaScript playground in a sandboxed iframe.
- Local progress storage plus JSON export/import.
- Service-worker app-shell caching for offline use after first successful visit.
- PWA manifest and custom favicon.

## Publish on GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then Save.
4. After deployment, visit https://shreebalaji767.github.io/computer-academy-404/

No build command is needed. Relative asset paths support the repository subpath.

## Offline
Visit the site once while online and wait for it to finish loading. The service worker caches the app shell so the site can reopen offline in the same browser/device. A first-ever visit cannot work offline. Browser storage may be cleared; use Profile → Export Backup to keep a copy. Google Fonts are optional and system fonts are the fallback.

## Safety
The terminal is simulated and never executes operating-system commands or connects to other systems. Security lessons emphasize authorization and ethical testing. The playground runs in a sandboxed iframe. This is not a real hacking tool.
