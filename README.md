# Previous homepage redirect

All requests to https://turing132.github.io/ should navigate to https://li-liyang.github.io/ without preserving paths, query parameters, or fragments.

Publish as the public repository `TURING132/turing132.github.io`, with GitHub Pages serving `main` at `/`. Both index.html and 404.html redirect to the new homepage using JavaScript and a meta refresh, with a clickable fallback link. Unknown paths initially return HTTP 404 before browser navigation.

Managed by the personal account `Li-Liyang` through the organization `TURING132`.
