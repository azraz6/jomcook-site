# JomCook — public site (GitHub Pages)

Static copy of JomCook's public pages, hosted on GitHub Pages:

- Landing (English): https://azraz6.github.io/jomcook-site/
- Landing (Bahasa Melayu): https://azraz6.github.io/jomcook-site/ms/
- Privacy Policy: https://azraz6.github.io/jomcook-site/privacy/
- Terms of Use: https://azraz6.github.io/jomcook-site/terms/
- Support: https://azraz6.github.io/jomcook-site/support/

These are the URLs registered as the App Store Privacy Policy URL, Support URL and Marketing URL for JomCook (app ID 6848112694), and the in-app privacy link. Content is generated from the Laravel backend pages in `azraz6/jomcook` (`backend/app/Http/Controllers/Web/PageController.php` and `backend/resources/views/web/`) and published here as plain static HTML so the legal/support URLs stay online independently of the API server.

## Updating

Edit the content in the backend repo, render the pages, and copy the rendered HTML (with links/assets rewritten to this site's URLs) plus `app/` and `brand/` assets into this repository. Keep `privacy/`, `terms/`, `support/`, `ms/` directory `index.html` files and `.nojekyll` in place. GitHub Pages serves the `main` branch root.
