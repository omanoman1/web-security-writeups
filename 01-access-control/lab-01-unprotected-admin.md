# Lab 1: Unprotected admin functionality

- **Date:** December 26, 2026
- **Topic:** Access Control
- **Level:** Apprentice
- **Source:** PortSwigger Web Security Academy

## Impact
Any unauthenticated user on the internet can reach the admin panel and delete arbitrary user accounts (`carlos`, `wiener`, etc.).

## Steps to Reproduce
1. Send `GET /robots.txt` — the response discloses `Disallow: /administrator-panel`.
2. Send `GET /administrator-panel` — returns the admin user-management page (`200 OK`) with no login or session cookie required.
3. Send `GET /administrator-panel/delete?username=carlos` — deletes the `carlos` account (`302 Found`).

## Root Cause
Security by obscurity. The server relied on hiding the admin URL instead of enforcing server-side authentication and role-based authorization on `/administrator-panel/*` (and used a `GET` request for a destructive action with no CSRF protection).

## Fix
Require an authenticated session and verify `user.role === "admin"` on the server for every `/administrator-panel/*` route (returning `401`/`403` otherwise), remove sensitive paths from `robots.txt`, and change user deletion to a `POST`/`DELETE` request with CSRF protection.

## What I Missed
Lost a few minutes in Burp HTTP history because it was sorted oldest-first (click `#` to sort newest-first), and stayed on the Proxy tab after sending a request to Repeater instead of switching to the Repeater tab.
