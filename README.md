# Tesla Fleet API — public key hosting

This repo hosts the public key for my personal Tesla Fleet API app so Tesla
can fetch it at:

`https://<username>.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem`

That file is the public half of an EC key pair (prime256v1). The public key
is meant to be public — it can only verify commands, never create them.

## What is in this repo

- `.well-known/appspecific/com.tesla.3p.public-key.pem` — the public key.
- `.nojekyll` — tells GitHub Pages to serve files as-is, including the
  `.well-known` directory.

## How to publish it

1. Create a free GitHub account if you don't have one.
2. Create a public repo named exactly `<username>.github.io`
   (your GitHub username, plus `.github.io`). The name matters — it is
   what makes the site live at `https://<username>.github.io/`.
3. Push these files to the repo's `main` branch (or upload them with the
   GitHub web UI: Add file → Upload files / Create new file).
4. GitHub Pages turns on automatically for a `<username>.github.io` repo.
   If it doesn't, go to repo Settings → Pages and set the source to
   "Deploy from a branch", branch `main`.
5. Verify it is live — this must return the public key text (HTTP 200):

```
curl -s https://<username>.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem
```

## Warning

NEVER commit `private-key.pem` to this repo or anywhere public. The private
key stays on the machine that signs commands. Only the public key goes here.
If the private key is ever replaced, this public key file must be replaced
with the matching new one.
