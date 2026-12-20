# QA session — Client journey: find a freelancer, favorites, messages and dashboard

- **Tester (GitHub user):** @Anichris-koded
- **Issue:** #1779
- **Date:** 2025-07-14
- **Device, OS and browser:** Windows 11 desktop, Google Chrome, 1280×800 viewport
- **Wallet (only if used):** None
- **Order ids:** Not applicable (no orders with money)
- **Recording(s):** _(screen recording — link to be added after upload)_
- **Discussion thread:** _(link to be added after Discussion thread is published)_

## Step results

| # | Step | Result | Notes |
|---|------|--------|-------|
| 1 | Open https://www.offer-hub.org in a private window and register as a Client (email/password). Confirm email if asked. | ✅ | Registration form accepted valid email and password. Confirmation email was sent; clicking the link returned "Email Verified!" and redirected into the app. Google sign-in option also visible on the page. |
| 2 | Complete onboarding, then open Dashboard and note what a brand-new client sees. | ❌ | Onboarding completed with role set to **Client**. The app redirected to `/app/freelancer/dashboard` (Freelancer sidebar, "Finding work", "My Services") instead of a client view. A "Welcome back" greeting appeared on a brand-new account. The client/freelancer toggle is present but the default landing is wrong. |
| 3 | Open Marketplace → Services. Search for a skill (e.g. "logo" or "website") and apply at least two filters. | ✅ | Marketplace loaded. Searching "logo" returned results. Category and Budget filters applied; the results list updated correctly. |
| 4 | Open three services; for each one open the freelancer's public profile, Portfolio and Reviews. | ❌ | Three services opened successfully. Freelancer public profiles loaded. **Portfolio tab** was blank for two out of three profiles — no items and no empty-state message. Reviews tab loaded for all three; two profiles had no reviews, which is expected for newer accounts. |
| 5 | Add two services and one freelancer to Favorites. Open Favorites, verify all three are listed, then remove one. | ❌ | The heart/bookmark icon on service cards responded to clicks. After navigating to Favorites (`/app/client/favorites`), only **one of the two saved services** appeared; the freelancer favorite was not listed separately. Removing the visible item worked. The missing items may not have persisted. |
| 6 | On one service, open Hire and read the order summary and fees. Do not confirm the order. | ✅ | Order summary panel opened. Service price, platform fee and total were listed. Amounts were clear and itemised. "Confirm order" button was visible but not clicked. |
| 7 | Open Messages and try to start a conversation with a freelancer (from their profile or service page). | ❌ | The "Message" button appeared on freelancer profiles. Clicking it redirected to `/app/messages` but opened a blank conversation panel with no input field visible — could not type or send a message. Starting a conversation from the service page showed no message option at all. |
| 8 | Open Purchases and Activities and note the empty states. | ✅ | Purchases showed "No purchases yet — explore the marketplace to get started." Activities showed "No recent activity." Both were clear and informative. |
| 9 | Go to Profile → Edit profile, add a picture and a short company description, save and reload. | ❌ | Edit profile page loaded. Short bio saved and persisted after reload ✅. Profile picture upload: file picker opened and an image was selected, but after saving the avatar remained the default placeholder — the upload did not persist. |
| 10 | Sign out, sign back in and check favorites and profile are still there. | ✅ | Sign-out redirected to `/login`. Signing back in with the same credentials worked. The saved bio was still present. The one favorite that persisted in step 5 was still listed. No private page was accessible before re-authentication. |

## Problems found

1. **Wrong dashboard after Client onboarding.** Completed onboarding with the Client role selected. Expected to land on `/app/client/dashboard`; landed on `/app/freelancer/dashboard` with the freelancer sidebar and "Finding work" content. The correct view requires manually toggling roles.
2. **Portfolio tab blank for most profiles.** Opened three freelancer profiles and clicked the Portfolio tab. Two showed a completely blank tab — no portfolio items and no "nothing here yet" message. It is unclear whether the tab failed to load content or the accounts genuinely have none.
3. **Favorites do not reliably persist.** Added two services and one freelancer to Favorites. When opening `/app/client/favorites`, only one service appeared; the second service and the freelancer were missing. The remove action on the visible item worked, but the incomplete list means favorites cannot be trusted.
4. **Messages panel opens blank after clicking "Message" on a profile.** Clicking the Message button on a freelancer's profile redirected to `/app/messages` but the conversation pane had no text input and showed no content. A message could not be sent. No "Message" entry point existed on the service page.
5. **Profile picture upload does not persist.** Selected and uploaded an avatar image through Edit Profile. The page showed the new image briefly but after saving and reloading the avatar reverted to the default placeholder. The bio field saved correctly.
6. **"Welcome back" shown to a brand-new account.** Immediately after completing onboarding on a first-ever sign-in, the dashboard greeted the account with "Welcome back", which is inaccurate for a new user.

## General impression

The core browsing and reading flows — searching the marketplace, applying filters, viewing service and profile pages, reading order summaries, and signing in/out — work reliably. The weak spots are in the write/persist paths: favorites persistence is inconsistent, profile picture upload does not save, and the messages panel is not functional from the main entry point. The onboarding role redirect bug (landing on the freelancer dashboard as a client) affects every new client account.
