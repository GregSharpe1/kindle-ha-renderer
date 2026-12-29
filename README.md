# Kindle Home Assistant Renderer

Render a Home Assistant dashboard to a grayscale PNG using [Lovelace Kindle Screensaver](https://github.com/sibbl/hass-lovelace-kindle-screensaver). Home Assistant stores the dashboard; this repository configures the service that takes screenshots and serves them to the Kindle.

The starter view is **Kindle Dashboard → Home Stats** (`/kindle-dashboard/home`). It shows local weather, the current electricity unit rate, previous-day electricity consumption, and energy used today by the server rack and Kubernetes cluster. Edit the view in Home Assistant to change the cards.

## Build and deploy

The [Renderer image workflow](.github/workflows/image.yaml) builds the pinned upstream source on a GitHub-hosted runner and pushes a commit-tagged container to GHCR. The run summary provides the immutable image reference. The [k8s repository](https://github.com/GregSharpe1/k8s) owns the deployment; update its image digest to roll out a new build through Argo CD.

The 11th-generation Kindle Paperwhite uses a **1236 × 1648** portrait PNG.

The cluster deployment reads its credentials from a `kindle-ha-renderer` item in the 1Password `kubernetes` vault. Add these named fields:

| Field | Value |
| --- | --- |
| `HA_ACCESS_TOKEN` | Home Assistant long-lived access token from a dedicated non-admin user that can open the Kindle dashboard |
| `GHCR_USERNAME` | GitHub account with read access to the private renderer package |
| `GHCR_TOKEN` | Classic GitHub PAT with `read:packages` for that account |

After Argo CD syncs and the first render succeeds, use `http://kindle.apps.sharpe.wales/` as the Kindle's image URL.

## Run the renderer locally

On an always-on host that can reach Home Assistant and has Docker Compose:

1. Copy `.env.example` to `.env` and fill in:
   - `HA_BASE_URL`: the final Home Assistant origin reachable from the container, including its scheme and port if applicable. Use a URL that doesn't redirect to another origin.
   - `HA_ACCESS_TOKEN`: a Home Assistant long-lived access token from a dedicated non-admin account. Make sure that account can open the Kindle dashboard. Keep the token in the local `.env`.
   - `KINDLE_WIDTH` and `KINDLE_HEIGHT`: the Kindle screen's native width and height in pixels.
2. Start the renderer and request a test image on the host:

   ```sh
   docker compose config --quiet
   docker compose up -d
   curl --fail --show-error --output dashboard.png 'http://127.0.0.1:5000/?refresh=1'
   ```

   Open `dashboard.png` and check that the cards fit. If rendering fails, inspect `docker compose logs renderer`.
3. Set `RENDERER_BIND_IP` to the host's LAN IP and run `docker compose up -d` again. The PNG endpoint is unauthenticated; keep it on the local network.
4. Set the Kindle screensaver client's image URL to `http://<renderer-lan-ip>:5000/` (or your configured port). Try one manual refresh, then start with a 15-minute Kindle refresh interval. The renderer takes a fresh screenshot every five minutes by default.
