# ReRaise

A daily poker puzzle. Seven hands, thirty seconds each. Obvious answers pay pennies; the rarest valid answer wins the pot.

Everything runs in the browser from `index.html`: no build step, no server.

## Files

- `index.html`: the whole game, including 151 strategy and 151 culture questions
- `privacy.html`: privacy policy (required for AdSense and Google sign-in)
- `ads.txt`: authorizes Google to sell ads on your domain (replace the zeros with your publisher ID)
- `firestore.rules`: security rules to paste into Firebase if you turn on Google sign-in

## Daily content

- Board hands are generated from the date, so they never run out.
- Strategy and culture questions rotate through the full bank; each appears once before any repeats.
- Adding questions later shifts the future order, so add them in a batch rather than one at a time.

## One play per day

- Every device is locked after it deals today's hand (browser storage plus a cookie).
- With Google sign-in on, each Google account is also locked, across every device.

## Turning on Google sign-in (optional)

Fill in the `GOOGLE SIGN-IN CONFIG` block near the top of `index.html` with your Firebase web app values. Set `requireSignIn: true` to make sign-in mandatory.

## Turning on ads

Fill in the `ADS CONFIG` block near the top of `index.html` after AdSense approval, and put your publisher ID in `ads.txt`. Ad spaces stay hidden until then, and ads never appear during a hand.
