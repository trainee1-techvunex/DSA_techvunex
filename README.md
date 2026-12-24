# Techvunex Finance — 74-screen Mobile App Prototype

This is an editable, buildless HTML/CSS/JavaScript export of the published prototype. It includes the same 74 mobile screens and design system, with local Poppins fonts. All data is illustrative; no real authentication, credit checks, KYC, disbursal or payments are connected.

## Open locally
1. Extract this ZIP.
2. Open `app-demo/index.html` in Chrome, Edge or Firefox.
3. Use **All screens**, the screen explorer, or the phone controls to view and navigate all screens.
4. If your browser restricts file-local interactions, run a local HTTP server from the extracted folder (for example `python3 -m http.server 8080`) and open `http://localhost:8080/app-demo/`.

## Integrate with an existing website prototype
- Copy the complete `app-demo` folder to the root/static/public directory of your existing website. Keep the files together.
- Add an App Demo link in the existing navbar:
  `<a href="./app-demo/index.html">Mobile App Demo</a>`
- For frameworks such as Next.js or Vite, the folder can generally be under `public/app-demo` and the link can be `/app-demo/index.html`.
- Upload that folder to your normal website hosting to share a web URL with customers; it does not require build commands, Node modules, or a separate backend.
- Direct screen links use the URL fragment, e.g. `app-demo/index.html#c-home` (Customer) or `app-demo/index.html#p-dash` (Partner).
- The `screen-index.csv` contains the direct route of all 74 screens.

## Editable files
- index.html: prototype viewer structure and layout
- style.css: emerald green, dark teal, gold, cards, phone frame and responsive styles
- app.js: all 74 screen templates, mock data, view navigation and simulated interactions
- poppins-regular.ttf, poppins-bold.ttf, Poppins-LICENSE.txt: bundled offline font assets and license
- screen-index.csv: all screen names and direct links

## Screen inventory
Common / onboarding: 9
Customer: 43
Partner / DSA: 22
Total: 74

This is a single-page prototype with 74 views rather than 74 separate HTML documents. No existing website is changed by extracting the archive. The App Demo link is added manually. Do not enter or collect actual personal or banking information.
# DSA_techvunex
