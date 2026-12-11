# Larp Center

## Deploy on Render

This repository includes a Render Blueprint in `render.yaml`.

1. Push the whole project to a GitHub repository.
2. In Render, choose **New → Blueprint**, select that repository, and deploy.
3. Open the HTTPS URL Render gives you. The service worker requires HTTPS, which Render provides.

The Node server serves the project files from the repository root and sends the
Scramjet WebAssembly file with the `application/wasm` content type. Keep `sw.js`,
`assets/`, `scramjet/`, and `scramjet 2/` in place.

## Proxy and games

The games and proxy destinations are links/features in the site; deploying this
site does not host those remote services. The in-page browser connects to the
configured public Wisp endpoint at `wss://wisp.mercurywork.shop/`. That endpoint
is external to Render and may be unavailable or rate-limited, so a successful
Render deploy alone cannot guarantee proxy availability. The browser also needs
to allow the Wisp WebSocket connection.
