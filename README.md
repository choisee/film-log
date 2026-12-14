# FilmLog — Retro Photo Studio

FilmLog is a small, browser-based photo styling tool. It offers six retro-inspired color looks, intensity, grain and vignette controls, before/after comparison, camera capture where supported, and JPEG export. The interface supports English and Korean and can be installed as a Progressive Web App (PWA).

## Use the app

Open the published GitHub Pages link in a modern browser, or serve this folder locally. Camera access requires HTTPS or `localhost` and is requested only after you select **Camera**. You can also choose an image from your device. The app processes selected images in the browser and does not upload them to an app server.

For local use, run `python3 -m http.server 8000` in this folder and open `http://localhost:8000`.

## Privacy and storage

- The app does not request your name, email, account, or other identifying details.
- It does not include analytics, advertising, cookies, or an app backend.
- Selected photos and camera frames are processed in memory in your browser. The app does not intentionally save or transmit them. Exported images are saved only when you choose the save action.
- The language, selected preset, intensity, grain, and vignette settings are stored in this browser's `localStorage` so they remain available on your next visit. No photo or personal identifier is stored there. Clearing browser site data removes these settings.
- The PWA service worker caches only the app shell files for offline opening; it does not cache selected images or camera frames.

When hosted publicly, GitHub Pages and the browser may process ordinary connection and access information under their own policies. This project cannot control the hosting provider's infrastructure or the browser environment. Review GitHub's terms and privacy information before publishing.

## Public access and responsibility

This is a personal-use project, but a public GitHub Pages URL can be opened by anyone who obtains the link. Other people may use the page in a browser or install the PWA; this project does not provide user accounts, access restrictions, remote disable controls, or a way to prevent copying or redistribution. Publishing the source also makes its code publicly viewable.

The software is provided **"AS IS"**, without warranties or guarantees of security, availability, fitness, or results, to the maximum extent permitted by applicable law. Each person who accesses, installs, or uses it is responsible for deciding whether it is appropriate, for their device and data, for exported images, and for compliance with applicable laws and third-party rights. The project author is not responsible for user actions or resulting loss or damage, to the extent permitted by law. This notice does not waive rights or liabilities that cannot legally be excluded.

## Source and rights

The source files in this repository are publicly viewable. No separate open-source license has been added, so public visibility alone does **not** grant permission to reuse, modify, or redistribute the code. Add a license file if you want to grant those permissions. The app name and visual design are project identifiers; third-party names and marks belong to their respective owners. Presets are approximate creative effects and are not calibrated reproductions of specific camera products.

## Deploy with GitHub Pages

1. Create a GitHub repository. A public repository is generally needed for GitHub Pages on the free plan; confirm current account limits in GitHub's documentation.
2. Upload the project files to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and `/(root)` and save.
5. Open the published HTTPS URL shown in the Pages settings. HTTPS is required for camera access and PWA installation features.

The PWA app shell consists of `manifest.webmanifest`, `icon.svg`, and `sw.js` in addition to the HTML, CSS, and JavaScript files. Keep them together at the published site root.

## Project limits

This is an MVP, not a security-audited product. It does not provide account protection, guaranteed secure storage, camera-calibrated LUT rendering, EXIF preservation, film-roll management, or darkroom development workflow. The visual preset is an approximate implementation based on the provided reference image, not a verified reproduction. Browser behavior and available camera features vary by device.
