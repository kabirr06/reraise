# ReRaise

A daily poker puzzle. Seven hands, thirty seconds each. Obvious answers pay pennies; the rarest valid answer wins the pot.

Everything runs in the browser from `index.html`: no build step, no server.

## Files

- `index.html`: the whole game
- `privacy.html`: privacy policy (required for AdSense)
- `ads.txt`: authorizes Google to sell ads on your domain (replace the zeros with your publisher ID)

## Turning on ads

1. Get approved by Google AdSense for your domain.
2. In `index.html`, find the `ADS CONFIG` block near the top. Fill in:
   - `<meta name="google-adsense-account" content="ca-pub-...">`
   - `client: "ca-pub-..."`
   - `slots: { lobby: "...", showdown: "...", ledger: "..." }`
3. In `ads.txt`, replace `pub-0000000000000000` with your publisher ID (keep the `pub-` prefix, drop `ca-`).

Ad spaces stay hidden until those IDs are filled in. Ads never appear during a hand.
