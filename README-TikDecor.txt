Upload index.html, animated-logo.html, theme-append.css, hero-refresh.js to repository root. Replace index.html only. For all other pages, insert the following at the VERY FIRST line of existing style.css:
@import url("https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800;900&display=swap");
@import url("theme-append.css");
IMPORTANT: instead of importing theme-append.css before original rules, append its contents at END of style.css for correct precedence. Keep only the Google font import at the beginning. Keep existing data.js, app.js, images. Font uses Google CDN.
