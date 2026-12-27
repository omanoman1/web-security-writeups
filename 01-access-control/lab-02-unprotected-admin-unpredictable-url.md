# Lab 2: Unprotected admin functionality with unpredictable URL

- **Date:** December 27, 2026
- **Topic:** Access Control
- **Level:** Apprentice
- **Source:** PortSwigger Web Security Academy

## Impact
Any unauthenticated user can discover the supposedly hidden admin panel URL in client-side JavaScript and delete arbitrary user accounts (`carlos`, `wiener`, etc.).

## Steps to Reproduce
1. Send `GET /robots.txt` — returns `404 Not Found`.
2. Send `GET /` and search the response for `admin` — an inline `<script>` sets `adminPanelTag.setAttribute('href', '/admin-ekx6uo')` inside an `if (isAdmin)` block even though `isAdmin = false`.
3. Send `GET /admin-ekx6uo` — returns the unprotected admin panel (`200 OK`) with no login or role check.
4. Send `GET /admin-ekx6uo/delete?username=carlos` — deletes `carlos` (`302 Found`, redirecting to `/admin-ekx6uo`).

## Root Cause
Security by obscurity combined with leaking privileged routes in client-side JavaScript. Hiding a link behind `var isAdmin = false` in the browser does not protect the endpoint on the server.

## Fix
Enforce authentication and server-side role checks (`user.role === "admin"`) on every `/admin-*` endpoint, never ship admin routes or privileged JavaScript to non-admin sessions, and require `POST`/`DELETE` with CSRF protection for destructive actions.

## What I Missed
Checked `/robots.txt` first (good instinct), then needed a quick nudge to inspect the homepage HTML/JS source when `robots.txt` returned `404`. Next time: always search `GET /` source for `admin` or `<script>` right after `robots.txt`.
