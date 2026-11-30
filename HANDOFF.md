# RichieRich Transportation LLC — Website Handoff Guide

This is a single-page website. Everything lives in `index.html` (text and
layout) and `site.js` (menu, motion, forms) plus an `images/` folder. There's no database, no monthly bill, and nothing to log
into day-to-day. This guide covers the few things you need to know.

---

## ✅ 1. Forms (quotes and job applications)

Both forms are sent through **FormSubmit** (free, unlimited submissions) to
the company Gmail, **richierichtransportationllc@gmail.com** (moved from Richard's
personal Gmail on 2026-11-30). Subject lines tell them apart: **"New Quote
Request"** and **"New Driver Application"**, followed by the details so each
email stands on its own in Gmail, e.g. "New Quote Request: Tomball, TX →
Corpus Christi, TX — Acme Steel" (company, or the contact's name if blank) and
"New Driver Application: John Smith — Flatbed Driver (CDL)". If the page's
script doesn't run, the plain "New Quote Request — RichieRich Website" subject
is used.

**Required boxes:** the quote form needs pickup, delivery, contact name,
phone and email (marked with a gold *); everything else is optional. If one is
missing, a plain message shows under that box. The messages are the
`data-msg` text on each box in `index.html`.

**Attachments:** visitors can drag in, or tap to choose, **load photos and
documents** on the quote form and a **résumé** on the job application. The
limit is 10 MB total per submission. Phone photos are shrunk automatically so
they fit.

**What visitors see:** after they press send, the page hops to FormSubmit for a
second and comes right back with a "Got it" message.

**Status: waiting for activation of the company Gmail.** Both forms post to
`formsubmit.co/richierichtransportationllc@gmail.com`. The first form sent
after this goes live is not delivered: FormSubmit emails that inbox an
**Activate** link instead (check spam). Once it's clicked, swap the address in
both `action` lines for the private code FormSubmit gives, so the address isn't
visible in the page code. (The old code for Richard's personal Gmail was
`c03892670506c031e28539ce68d933c4`.)

**To send forms to a different inbox later:**
1. In `index.html`, put the new email address in both
   `action="https://formsubmit.co/..."` lines.
2. Submit one test on the live site. FormSubmit emails the new inbox an
   **Activate** link (check spam); click it. That first test isn't delivered.
3. FormSubmit gives a new private code for that inbox. Put it in both
   `action` lines in place of the email address.

The email **shown** on the site (contact panel,
`richierichtransportationllc@gmail.com`) is separate. It only controls what
visitors see, not where forms are delivered.

> Tip: The first few emails may land in spam. Mark them "Not spam" so future
> ones go to the inbox.

---

## 🌐 2. The live site (GitHub Pages, free)

Live address: **https://richierichtransportation.com**
(the old `rolvera94.github.io/...` address redirects there automatically).

- **Keep the repository public.** GitHub's free plan only publishes public
  repositories; making it private takes the site offline.
- Changes merged into `main` go live within a minute or two. Merges you click
  yourself on GitHub deploy automatically. If a merge doesn't show up, go to
  **Settings → Pages** and click **Save** to trigger a fresh deploy.

---

## 📇 3. Common edits (all in `index.html`)

Search the file for the current text and type over it:

| To change...          | Search for...                            |
|-----------------------|------------------------------------------|
| Phone number          | `281.468.2201` (4 visible spots + links) |
| Email shown on site   | `richierichtransportationllc@gmail.com`  |
| Availability wording  | `Scheduling Available 7 Days a Week`     |
| USDOT number          | `4024817` (2 spots + the end of both FMCSA SAFER lookup links) |
| TXDMV registration    | `009730224C` (footer + "Carrier credentials" in the contact panel) |
| Coverage wording      | `Moving freight across Texas`            |

The visible email text is written `richierich<wbr>transportation<wbr>llc<wbr>@gmail.com`
(the `<wbr>` marks let phones wrap it between words, never inside `.com`);
change it right next to each `mailto:` link you find.

The copyright year updates itself every year.

---

## 🚚 4. Photos and the fleet

- The site **never lists how many trucks or trailers** we run. It presents a
  modern, growing fleet by capability (48 ft flatbeds, air-ride, tarps,
  chains and binders).
- The **Fleet** section and the **"You call Richard"** section use our **real**
  trucks. Keep those real.
- The other six photo slots use AI images with no logos, lettering or people:
  the top image, the four service cards and the Houston skyline. One is still
  waiting: **"03 Across Texas"** (`service-regional.jpg`) uses an early
  sunset-road image. See **`IMAGE-PROMPTS.md`** for its prompt. Send the new
  image to Claude and it'll be compressed and swapped in (and its alt text in
  `index.html` updated to say what the new picture shows).

---

## 🔗 5. The domain: richierichtransportation.com

Bought at **GoDaddy** (renews yearly, about $10–25; keep auto-renew on or the
site goes offline). Hosting stays free on GitHub Pages.

How it's connected (don't change these unless moving hosts):
- **GoDaddy → DNS:** four **A** records for `@` pointing to `185.199.108.153`,
  `185.199.109.153`, `185.199.110.153`, `185.199.111.153`, and a **CNAME**
  for `www` pointing to `rolvera94.github.io`. `www.` redirects to the main
  address.
- **The `CNAME` file** in this repository contains `richierichtransportation.com`.
  It tells GitHub which domain to serve. **Don't delete it.**
- **GitHub → Settings → Pages:** custom domain set, **Enforce HTTPS** checked
  (the padlock).
- The email-related DNS rows at GoDaddy (`_domainkey`, MX) are separate and
  should be left alone.

### If the site shows "too many redirects" or a 404

GoDaddy can replace the four GitHub **A** records with a single **A @ Parked**
record. Accepting a GoDaddy offer to set up a website, forwarding or parking
does this. Fix it in GoDaddy → DNS:
1. **Forwarding** tab: delete any domain forward.
2. **DNS Records**: edit the **Parked** row to `185.199.108.153`, then add
   **A** records for **@** with `185.199.109.153`, `185.199.110.153` and
   `185.199.111.153` (TTL 1 Hour).
3. GitHub → **Settings → Pages** shows "DNS Check in Progress", then "DNS check
   successful" within about an hour. Test in an Incognito window.

### If a company's network blocks the site

Some business networks show "Your connection is not private"
(`NET::ERR_CERT_AUTHORITY_INVALID`) or a block page instead of the site. That's
the company's web filter, not the website. To confirm, click **Not secure →
Certificate is not valid** and read **Issued By**:
- **Let's Encrypt** (R10, R11, E5…) is the real certificate. Anything else, such
  as **NetAlerts** (DNSFilter), FortiGate or Zscaler, is the filter's.
- Fix for that office: their IT allowlists `richierichtransportation.com`.
- Fix for everyone on that filter: ask the filter company to rate the site as
  **Business / Transportation**. Most have a free public form.

Filters often block any domain under about 30 days old, so new-domain blocks
also clear with time.

---

## 🔒 6. Security

**Built into the site**
- No logins, passwords, payments or database on the website, so there is
  nothing on it to break into. It's static files served by GitHub over HTTPS.
- A security policy in `index.html` (the `Content-Security-Policy` line)
  tells browsers to run only this site's own code, load fonts only from
  Google, and send forms only to FormSubmit. If an outside service is added
  later (chat widget, analytics, a map), its address has to be added to that
  line or the browser blocks it.
- The forms never ask for SSNs, license numbers or bank details. Keep it that
  way: those belong in a secure onboarding step, not a website form.
- Attachments are limited to photos, PDFs and Word/Excel files, 10 MB total.
  A determined sender can bypass any website check, so the inbox is the real
  safety net: open attachments only when they match a real quote or
  application, and never click "Enable editing" or "Enable macros" on a Word
  or Excel file from someone you don't know.
- Forms use a hidden spam trap. If spam starts arriving, change
  `_captcha` from `false` to `true` in both forms to add FormSubmit's
  "I'm not a robot" check.

**Accounts (this is where the real risk is)**
Anyone who gets into one of these accounts can change or take down the site.
Turn on **2-step verification** for all of them and use a unique password:
- **GitHub** (`rolvera94`): controls the website's content.
- **GoDaddy**: controls the domain. Also keep **Domain Lock** and
  **auto-renew** on, and keep the GoDaddy account's email and phone current.
- **Gmail**: `richierichtransportationllc@gmail.com` (shown on the site and
  receives every quote and driver application).
- **Web3Forms** (old form service, no longer used): delete the form or the
  account. Its key is in this repository's history and could be used to send
  spam to Richard's inbox.

---

## 📁 File overview

```
index.html         ← the website's text, layout, forms and Texas map
site.js            ← menu, scroll motion, attachments, phone formatting
images/            ← logo, truck photos, photo-slot images, browser icons
404.html           ← "page not found" screen for mistyped addresses
IMAGE-PROMPTS.md   ← AI image prompts for each photo slot
robots.txt         ← helps Google find the site
sitemap.xml        ← helps Google index the site
HANDOFF.md         ← this guide
```
