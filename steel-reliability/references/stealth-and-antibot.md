# Stealth And Anti-Bot

Frame this as reliability for legitimate automation. Do not promise bypass.

## Signals

- 403 or access denied after navigation
- "verify you are human" page
- Cloudflare, PerimeterX, DataDome, Akamai, or similar challenge copy
- redirect loops to challenge pages
- successful login followed by immediate logout or blocked dashboard
- empty content while browser logs show blocked API calls

## Stealth Browser

Sessions on verified accounts use the Stealth browser by default, with human-like
input and automatic CAPTCHA solving. It costs the same as any other session.

- `stealth: true` asks for it explicitly; `stealth: false` turns it off and applies
  no fingerprint.
- An object changes only the settings it names, for example
  `stealth: { autoCaptchaSolving: false }`.
- The session's `browserMode` says which browser it ran (`stealth` or `standard`).
- `stealthConfig` and `experimentalFeatures: ["useStealthBrowser"]` are deprecated
  and stop working on 2027-03-09. Until then a request that sends them keeps the
  browser it got before and ignores `stealth`, so replace them with `stealth`.

## Safe Strategy

1. Confirm the signal with logs, screenshot, or trace.
2. Check feature access, and that the session ran on the Stealth browser
   (`browserMode: "stealth"`).
3. Use profiles for persistent identity.
4. Slow down repeated actions and reduce concurrency.
5. Add proxy/CAPTCHA features only when supported and justified.
6. Verify with a focused rerun.

## Avoid

- claims that Steel can guarantee access to any site
- advice to evade paywalls, account bans, or access controls
- adding all stealth options before collecting evidence
- treating every timeout as bot detection
