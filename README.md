# Hermes UI for Umbrel

Community App Store packaging for [Hermes UI](https://github.com/ragnarok22/hermes-ui), using the existing Hermes Agent app, not a second agent. The package pins the upstream 0.1.5 multi-architecture image. Its layout follows [BrainBro for Umbrel](https://github.com/TheBrainBro/brainbro-umbrel-app).

## Before installing

This is a preview for an administrator. A stock Umbrel Hermes Agent gateway can listen only on loopback **inside its own container**; the packaged UI runs in a different container and cannot reach that loopback. You must provision a private gateway path reachable from the UI container before chat will work. Do not bind the API to a LAN/public address, publish its Docker port, or disable gateway authentication. This package does not modify Hermes Agent. If a private API route is unavailable, stop here; do not install expecting a working chat. Dashboard and Memory integrations are not configured.

## Setup

1. In the Umbrel App Store, add this repository as a Community App Store. Install Hermes UI with Hermes Agent already installed. Keep Umbrel login required for Hermes UI. The web service publishes no direct port; the authenticated Umbrel app gateway owns the browser-facing port (18891).
2. In this app's data directory (the `data` directory under its Umbrel app data), create `connection.env` with owner-only permissions, using `connection.env.example` as a template. Set `TRUSTED_PROXY_IPS` to the **actual exact app gateway socket peer IP** and `PUBLIC_ORIGIN` to the **exact** URL origin you will use in the browser. The example values are placeholders; do not widen the proxy allowlist. The UI only accepts one non-loopback origin, so set the URL actually used when opening the icon (LAN or Tailscale). Do not publish through Funnel.
3. Set `HERMES_URL` to the private gateway base URL without `/v1`, and set `HERMES_API_KEY` to the key for the existing profile. Keep the key out of Git, URLs, logs and chat. Apply the changes by recreating the UI service through Umbrel's app lifecycle so Compose rereads the env file.
4. Verify that an unauthenticated browser is required to sign in to Umbrel. After signing in, open the icon, then verify `/ui-api/health` and `/hermes/v1/capabilities` from that same authenticated origin. A successful health check alone does not establish gateway access. Test a new chat and confirm that replies stream. Direct access from an untrusted peer must fail.

The app starts with no trusted non-loopback peers unless configured, and will not automatically expose a service or reach into the Hermes volume. If setup fails, stop the community app to roll back; the original Hermes Agent remains unchanged.
