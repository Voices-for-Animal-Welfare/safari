VfAW Safari – setup notes
=========================

This folder is the whole app: a static web app (HTML, images, fonts). No database, no server code.
It works offline after the first visit thanks to a service worker (sw.js).

HOSTING
- Upload the folder to a subdomain, e.g. https://safari.vfaw-ngo.org
- HTTPS is required (the offline mode / service worker only works over HTTPS).
- index.html is the entry page.

QUICK TEST WITHOUT OUR HOSTING
- Drag the folder onto https://app.netlify.com/drop (free plan) to get a test link.

FOR TRAVELLERS
1. Open the link once with internet.
2. iPhone (Safari): Share > Add to Home Screen. Android (Chrome): menu > Install app.
3. After that it works offline in the parks. All data (name, sightings, selfie, photos) stays on the phone (localStorage).

UPDATING
- After changing any file, edit VERSION in sw.js (e.g. vfaw-safari-v1 -> vfaw-safari-v2) so phones fetch the new version.
- If you add or rename files, add them to the FILES list in sw.js.

LINKS TO CHECK BEFORE LAUNCH
- Donations: https://www.vfaw-ngo.org/donations
- "Photo wanted" email: contact@vfaw-ngo.org
- Instagram: @voicesforanimalwelfare
