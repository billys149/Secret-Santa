# Secret Santa

A Secret Santa and secret theme draw site. The app supports Secret Santa matching, category draws, private result links, and optional EmailJS notifications.

## Website

The site is published at <https://billys149.github.io/Secret-Santa/>.

GitHub Actions deploys `index.html` to GitHub Pages whenever changes are pushed to `main`. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.

## Privacy

Draw data is stored in the browser's local storage. Sharing a participant or group link includes draw details in the URL fragment; only share those links with the intended participants. EmailJS uses the configured public client key, which is not a server-side secret.
