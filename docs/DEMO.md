# CookieGuard Live Demo (about 4 minutes)

The demo runs locally over HTTPS: the app on `https://localhost:3000` and the target backend on `https://127.0.0.1:4443`.

## One-time setup

Install mkcert (Windows: `winget install FiloSottile.mkcert`), then from the repository root:

```powershell
mkcert -install                       # trust the local CA once; click Yes on the Windows prompt
.\scripts\generate-dev-certificate.ps1
npm install
```

Restart the browser after `mkcert -install` so it picks up the new trusted CA.

## Start the app

```powershell
npm run dev
```

Wait for `CookieGuard backend listening on https://127.0.0.1:4443` and `Ready`, then open https://localhost:3000 in Edge. Keep the terminal open; press Ctrl+C to stop after the demo.

## Demo steps

**1. Log in and inspect the session cookie (Secure, HttpOnly, SameSite)**

On the home page, enter the fixed lab credentials `demo` / `cookieguard`, click **Create session**, then click **Inspect session cookie**.

Point out: `cookieguard_session` has `Secure`, `HttpOnly` and `SameSite=Lax`, has no `Domain` (host-only), and is a session cookie. Optionally open DevTools > Application > Cookies to show the browser sees the same flags.

**2. XSS lab: what HttpOnly does** (`/xss-lab`)

1. Click **Vulnerable**, then **Run XSS payload**. The payload reads `document.cookie` and the lab cookie `cookieguard_xss_lab` appears in the output.
2. Click **Protected**, then **Run XSS payload** again. The same payload can no longer see the lab cookie.
3. Click **Clear lab cookie**.

Point out: same payload, one flag changed. The real session cookie is never weakened; the lab uses its own cookie.

**3. CSRF lab: what SameSite does** (`/csrf-lab`)

1. Choose `SameSite=Strict` and click **Configure cookie** (opens the target site and sets the lab cookie).
2. Click **Open same-site test** and submit the form there. The same-site POST carries the cookie.
3. Back on the lab page, click **Run cross-site POST**. The browser does not send the lab cookie, so the request is BLOCKED.

Point out: `Strict` is the deterministic case; `Lax` can have browser-specific temporary POST behavior, which the page notes.

**4. Secure + HTTPS** (`/secure-lab`)

Click **Test HTTPS backend** to confirm the backend answers over HTTPS. Then point back to the `Secure` flag from step 1: the session cookie is only ever sent over HTTPS.

**5. Automated checks (optional, about 1 minute)**

```powershell
npm run verify
```

Expected last line: `CookieGuard verification checks passed.`

## If something goes wrong

- Browser shows "Your connection isn't private": run `mkcert -install`, then restart the browser.
- Port already in use: close the other terminal running `npm run dev`.
- `certs/` is git-ignored; the certificate is local to this laptop only.
