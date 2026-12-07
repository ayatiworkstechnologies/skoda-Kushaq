# Škoda Kushaq – Raipur Landing Page

Pure HTML/CSS landing page (no JavaScript) with a PHP endpoint for the test-drive form.

## Structure

```
index.html          Landing page (pure HTML + CSS interactivity)
thank-you.html      Shown after a successful test-drive request
css/styles.css      All styles and CSS-only interactive states
api/test-drive.php  Forwards form data to the booking API (keeps the API key server-side)
fonts/              ŠKODA Next web fonts
images/             All images
```

## Run locally

```
php -S localhost:8000
```

Then open http://localhost:8000. (Without PHP, `python3 -m http.server 8000` works for everything except form submission.)

## Deploy

Upload all files to any host with PHP 7.4+ and the cURL extension (e.g. cPanel / shared hosting).
