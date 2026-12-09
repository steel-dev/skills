# CAPTCHAs

Use CAPTCHA solving only when the plan supports it and the target flow allows it.

## Detect

Look for:

- visible reCAPTCHA, hCaptcha, or Turnstile iframes
- "verify you are human" text
- repeated challenge redirects
- session CAPTCHA status showing detected or solving tasks

## Auto Solve

```ts
const session = await client.sessions.create({
  solveCaptcha: true,
});
```

## Manual Mode

Use manual mode when the workflow needs to inspect status and trigger a specific task.
`stealth: { autoCaptchaSolving: false }` keeps the Stealth browser and turns off only
automatic solving. Don't use the deprecated `stealthConfig`: it keeps the standard browser.

```ts
const session = await client.sessions.create({
  solveCaptcha: true,
  stealth: { autoCaptchaSolving: false },
});

const states = await client.sessions.captchas.status(session.id);
await client.sessions.captchas.solve(session.id, { taskId });
```

## Failure Handling

- Check plan first. On Launch, `deposit_required` means the account isn't verified yet; tell the user (see `feature-access.md`).
- Handle failed statuses and timeouts explicitly.
- Combine CAPTCHA solving with profiles and realistic pacing when login reputation matters.
- Do not retry the same CAPTCHA loop indefinitely.
