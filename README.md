# Prime1Bet frontend

Prime1Bet is a standalone betting frontend with a light-blue visual identity.

1. Copy `.env.example` to `.env` and set `VITE_API_BASE_URL` only if the API is hosted on another origin. Same-origin `/api` is the default.
2. Run `npm ci`.
3. Run `npm run dev`.

Use `npm run build` to create the production build.

The backend listens on port `5001` by default so it can run alongside GallBet on the same host. Configure Nginx to proxy `/api/` and `/socket.io/` to that port.

Set `SUPPORT_EMAIL` in the backend environment and `VITE_SUPPORT_EMAIL` in the frontend environment to the actual Prime1Bet support address before production deployment; `.example` is a placeholder.

Replace `prime1bet.example` in `public/robots.txt`, `public/sitemap.xml`, `public/opensearch.xml`, and the Open Graph image URL in `index.html` with the production domain.
