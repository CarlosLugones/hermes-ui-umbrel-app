# Hermes UI for Umbrel

Community App Store with [Hermes UI](https://github.com/ragnarok22/hermes-ui), a web interface for the Hermes Agent app already installed on your Umbrel.

## Setup

1. In the Umbrel App Store, add this repository as a Community App Store and install Hermes UI.
2. Let Hermes UI reach Hermes Agent. In Hermes Agent's data folder, open `hermes/.env` and add this line, then restart Hermes Agent:

   ```dotenv
   API_SERVER_HOST=0.0.0.0
   ```

   This opens the Hermes API to the other apps on your Umbrel, not to your local network. It still requires the API key.
3. In the same file, copy the value of `API_SERVER_KEY`. Hermes Agent generates it on its own.
4. Sign in to your Umbrel, open Hermes UI's logs (Settings, Troubleshoot) and follow the setup link. Paste the key there. The link changes each time the app restarts.

## Notes

- Open the app at `http://umbrel.local:18891` (or your device's own `.local` name). Hermes UI accepts a single address, so it won't work through the IP address or Tailscale.
- Umbrel's login protects the app.
- Skill changes and Memory need a Dashboard connection, which this package doesn't set up.
