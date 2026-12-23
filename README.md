# Flix Seats

[Live app](https://flix.ariobarin.com) for finding FlixBus trips and viewing current seat availability. It is read-only and does not select seats or create bookings.

It runs as a Cloudflare Worker: `public/` is served as static assets, and `src/worker.js` answers `/api/seats`.

## Develop

Requires Node.js 22 or newer. Run `npm run dev`, and `npm run deploy` to publish.

GitHub Actions checks every push to `main` and each pull request.
