# SIMPUL — interactive prototype

Static HTML/CSS/JavaScript, no dependencies, build step or API. Original eight exported frames are retained as image assets to preserve their appearance exactly; semantic HTML buttons and editable inputs are layered on top. Navigation uses URL hashes, so direct links and browser Back work on static hosting.

Main flow: Discover → Detail event → Community → Report → Potential match → Claim → confirmation dialog → Chat. Profile is accessible from the menu. Alternative report, filter, search, photo selection, settings and chat actions are local prototype simulations. No real authentication, server, matching engine, file upload or message delivery is implemented. Supplemental dialogs are not original frames. Data resets on reload. Original screens contain pre-filled sample data and inconsistent dates/statuses, preserved intentionally.

## GitHub and Vercel
Extract the ZIP. Upload index.html, style.css, app.js and assets/ (and optionally this README) directly to the repository root. In Vercel choose Add New Project, import the repo, choose Framework Preset Other, leave build command empty and output directory as project root (or `.` if required), then Deploy. For local preview, open index.html or run `python -m http.server 8000` in the folder.
