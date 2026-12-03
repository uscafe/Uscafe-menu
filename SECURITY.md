# Security Policy — US Café Menu

**Site:** https://uscafe.github.io/Uscafe-menu/
**Repository:** `uscafe/Uscafe-menu`
**Owner:** US Café
**Version:** 1.0
**Effective date:** 3 December 2026

---

## 1. Scope

This policy covers the US Café digital menu:

- the `index.html` file in this repository
- the GitHub Pages site above
- the QR code printed on US cups, stickers and stands that opens it

The menu is a static, read-only page. It has no login, no payments, no forms and no database, and it never collects or stores personal data.

**Out of scope:**
- GitHub's own platform and servers
- Instagram and TikTok
- the café's point-of-sale system (Foodics)

---

## 2. Protections in place

| Area | Protection |
|---|---|
| **Code integrity** | Content Security Policy with a SHA-256 hash. Only the exact approved script can run, so any change to the code stops the page. |
| **Blocked content** | No outside scripts, frames, forms, plugins or tracking. Pictures load only from inside the file. Fonts come only from Google Fonts. |
| **Anti-framing** | The menu won't run inside another website. If it's embedded, it shows only an "Open the menu" link to the real site. |
| **Injection** | All text is escaped before display. Search input is limited to 40 characters and is treated as plain text only. |
| **Runtime tampering** | Menu data is frozen (read-only) while the page runs. |
| **Privacy** | No cookies or analytics, and no referrer is sent to other sites. The language choice is stored only on the visitor's own phone. |
| **Transport** | HTTPS is enforced by GitHub Pages, and the page upgrades any insecure request to HTTPS. |
| **Outbound links** | Social links open in a new tab with `noopener noreferrer`. |
| **Availability** | Served from GitHub's global CDN. After loading, the page makes no further requests, so heavy traffic can't overload it. |

---

## 3. Copyright and use of the code

© 2026 US Café. **All rights reserved.**

The code, design, pictures, logo, cup artwork and menu content of this site belong to US Café.

**Not allowed without written permission from US Café:**
- downloading, saving or copying the code (HTML, CSS, JavaScript) to reuse it
- republishing, hosting or sharing a copy of the site or any part of it
- using the design, layout, pictures or logo for another café, menu, website or app
- changing the code and presenting it as the US Café menu
- creating a fake or look-alike menu, or a QR code that leads to one

**Allowed:** viewing the menu in a browser in the normal way, and sharing the official link https://uscafe.github.io/Uscafe-menu/.

No open-source licence is given. Being able to view the code on GitHub does not grant any right to copy or use it.

**Enforcement:** copies found online are reported for removal, for example through a GitHub DMCA takedown or the hosting service's own copyright report. Fake menus or QR codes that pretend to be US Café are also reported to the platform involved.

> Note: any public web page is downloaded to the visitor's device in order to display it, so copying can't be blocked technically. This section is the legal protection; the technical protections are listed in section 2.

---

## 4. Supported version

Only the current `index.html` on the `main` branch is supported. Older copies, including saved copies, forks and screenshots, are not official and may show wrong prices.

---

## 5. Reporting a vulnerability

If you find a security problem (for example a way to change what customers see, a fake copy of the menu, or a QR code that leads somewhere else):

1. **Don't** share it publicly or open a public GitHub issue.
2. Report it privately:
   - **Preferred:** GitHub → this repository → **Security** tab → **Report a vulnerability**
   - **Or:** send a direct message on Instagram to **@us_4coffee**
3. Include:
   - what you found
   - the page or link involved
   - the steps to see it
   - a screenshot if possible

**What to expect:**
- We reply within **3 days**.
- Confirmed issues are fixed within **7 days**. Serious issues, such as a wrong or redirecting QR code, are fixed within **24 hours**.
- We'll tell you when it's fixed and credit you if you'd like.

Please don't run attacks against GitHub, flood the site, or try to access accounts. Good-faith research that follows this policy is welcome.

---

## 6. Owner rules (internal)

### 6.1 Account security
- Two-factor authentication is on for the `uscafe` GitHub account, using an authenticator app rather than SMS.
- The account password is unique, at least 14 characters, and stored in a password manager.
- Recovery codes are saved offline in a safe place.
- The repository has no collaborators. Access is given only if needed, and removed straight after.
- Signed-in sessions on GitHub are reviewed and cleared every 3 months.

### 6.2 Repository settings
- **Settings → Pages → Enforce HTTPS:** on.
- **Settings → Branches:** protect `main` (no force-push, no deletion).
- **Settings → Security:** private vulnerability reporting on.
- The repository stays **public** and keeps the name **`Uscafe-menu`**, otherwise the printed QR code breaks.

### 6.3 Changing the menu
1. Prices and items are changed only in the source file.
2. Each change is rebuilt so the security hash matches the new code. If the hash doesn't match, the page goes blank.
3. Before uploading, test the new file in a phone browser: prices, search, milk options, Arabic.
4. Upload `index.html` to `main` with a clear commit message (for example "Update prices – Dec 2026").
5. After uploading, scan a real printed QR code and check the live site.

### 6.4 Physical QR safety
- The official QR code is described in `us-cafe-menu-qr.md` and is the only one ever printed.
- Staff check cups, stands and tables each week for stickers placed over the official QR code.
- Any fake or unknown QR code is removed and reported.

---

## 7. Incident response

If the menu shows wrong content, or the account may be compromised:

1. **Secure the account.** Change the GitHub password, sign out of all sessions, and check that two-factor authentication is still on.
2. **Restore the menu.** Upload the last known good `index.html` from the café's saved copy.
3. **Check the history.** Look through the repository's commits and settings for changes you didn't make.
4. **Tell customers** on Instagram if wrong prices or links were shown.
5. **Record it.** Write down what happened, the time, and what was fixed.

---

## 8. Review

This policy is reviewed every **6 months**, and after any incident or major change to the site.

---

## Version history

| Version | Date | Changes |
|---|---|---|
| 1.0 | 3 Dec 2026 | First release: scope, protections, copyright and use of the code, reporting, owner rules, incident response |
