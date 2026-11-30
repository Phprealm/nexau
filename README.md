# NEXAU

Responsive streaming-platform prototype with a static preview and a PHP-powered discovery page.

## Live static preview
https://phprealm.github.io/nexau/

GitHub Pages serves `index.html`. GitHub Pages does **not** execute PHP.

## PHP version
The PHP discovery experience is in `index.php`, with `.htaccess` configured to prefer it on Apache hosting. It includes:
- Movie, Series, Short TV, Music and Community categories
- PHP server-side search and category filtering
- A Trending Top 10 panel with rankings, poster artwork, ratings and years
- Responsive mobile and desktop layouts
- Browser voice search where Web Speech API is supported

The catalogue is illustrative demo data. It is not a verified film database and does not provide video playback.

## Deploying the PHP version
Use a web host with PHP 8.0+ and Apache support (or configure the equivalent front controller for your server). Upload `index.php` and `.htaccess` to the public web root. On that host, open your domain; PHP will render the discovery page. The current GitHub Pages URL will continue serving the static `index.html` preview.

## Future production requirements
Real streaming requires licensed content, video streams and delivery/CDN, plus a secure backend, database, user accounts and content-management tools. Do not rebroadcast copyrighted channels or films without permission.

NEXAU is an independent concept and is not affiliated with Pluto TV.
