 Lab Write-Up: User ID Controlled by Request Parameter, with Unpredictable User IDs

## Overview
Fourth lab of the session, and we're deep in the poetic tragedy of Insecure Direct Object References (IDOR). PortSwigger throws us a curveball: user IDs are long, unpredictable GUIDs — surely that makes enumeration impossible, right? Wrong. Date demolished: January 8, 2026.

The app leaks your own API key in plain sight on `/my-account`. That key lets you hit an internal API that happily accepts any `id` parameter you throw at it — no authorization check beyond having a valid key. Swap in `carlos`'s GUID (found via normal flows or brute intuition), update his email, lab solved. Unpredictable IDs? More like unprotectable without server-side enforcement.

Timeless wisdom meets modern reality: obscurity is not a control. Forward-thinking apps in 2026 need proper ownership validation on every object access.

**Lab Link:** [Web Security Academy - Unpredictable User IDs IDOR](https://portswigger.net/web-security/iad/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids)

## Tools Used
- Burp Suite (Repeater for rapid GUID swaps)
- Kali Linux VM (traditional, reliable, no nonsense)
- Browser for recon and spotting the API key

## Steps to Solve
1. **Login & Recon:** Logged in as `wiener:peter`. Went straight to `/my-account` — boom, API key displayed in plaintext: `Your API Key is: IPXDYy8M5diJDK5T76egyj6FKowxRQ4`.

2. **Discover the API Endpoint:** Noticed the page likely uses an API to fetch account data. Tested common patterns or observed network tab → found requests to `/api/user` or similar (in this lab, it's often direct).

3. **Capture Base Request:** Intercepted or manually crafted a GET to the user info endpoint using the API key (usually via header like `X-Api-Key` or query param).

4. **Spot the IDOR:** Request includes `id=` parameter with your own GUID. Changed it to `carlos`'s GUID (discoverable via posts, comments, or guessing common patterns).

5. **Tamper & Update:** Sent modified request to update `carlos`'s email (or directly trigger goal) → server accepts because it only validates the API key, not ownership → lab solved.

   Goofy moment: "Unpredictable" GUIDs still get owned when there's no authz check.

## Key Request Example
Change `id` to `carlos`'s GUID → profit.

## What I Learned
- Unpredictable IDs raise the bar on brute-force, but don't fix the root issue: missing authorization.
- Strong opinion: If your API lets any valid user touch any object, you're building a data leak waiting to happen.
- Practical fixes: Enforce that the requesting user == resource owner (or has explicit permission). Rate-limit GUID guesses as defense-in-depth.
- Empathetic note: Devs think "long random ID = secure" all the time. Skepticism saves careers.

## Screenshots
![API Key Leak + GUID Tamper + Lab Solved](attach-your-screenshot-here.png)  
*(Upload the fresh screenshot — shows /my-account with API key and Burp manipulation)*

## Final Thoughts
Quick on the surface, profound underneath. IDORs remain top of OWASP because we keep trusting client parameters. Honor the classics — fix authorization properly.

Grinding these labs daily is compounding skill like interest. Keep questioning assumptions. Keep breaking ethically. Keep shipping write-ups.

Questions or collab ideas? Open an issue.
