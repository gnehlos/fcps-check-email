# FCPS "Check this email" Outlook add-in (prototype)

Adds a **Check this email** button to Outlook. When a staff member clicks it on a message they're
reading, a side panel lists any phishing warning signs and explains each one in plain language.
It ends with what to do next: report it, check with the sender, or carry on.

## Files

| File | What it is |
|---|---|
| `taskpane.html` | The whole add-in: checks, explanations and demo mode, in one file |
| `manifest.xml` | Tells Outlook where the add-in lives and adds the ribbon button |
| `assets/icon-*.png` | Button and store icons |

## Try it without installing

Open `taskpane.html` in any browser. Outside Outlook it switches to **demo mode** and offers four
sample emails: a fake payroll request, a gift-card "favor", a fake Schoology share and a genuine
OCS tip.

## What it checks

- **Sender:** look-alike FCPS domains (for example `fcps-edu-hr.com`), outside senders using official names like
  "Payroll" or "Help Desk", and a Reply-To that points somewhere else
- **Verification:** SPF, DKIM and DMARC failures read from the message headers
- **Links:** text that says one place but opens another, fake FCPS-looking sites, raw IP addresses,
  link shorteners, and sign-in pages outside FCPS and its known services. Microsoft Safe Links
  wrapping is removed first, so the real destination is the one judged.
- **Attachments:** risky types (.html, .zip, .iso, .svg, macro-enabled Office files and others)
- **Wording:** urgency, password or code requests, money and payroll requests, secrecy and "quick favor" openers

Each warning sign has a weight. One major sign, or enough smaller ones, produces **"This looks like phishing."**
When nothing is found, the panel says **"No common warning signs found."** It never says "safe."

## Privacy

- Permission is `ReadItem`: it can read only the email that's open. It can't send, delete or see other mail.
- Every check runs inside the panel on the user's computer. **No email content is sent anywhere.**
- Email content is shown as plain text and never rendered as HTML, so the panel can't run anything from a malicious message.
- `CONFIG.aiEndpoint` is an optional hook for an AI-written explanation. It's off by default. If you
  turn it on, point it at an **FCPS-hosted, approved** server that holds the AI key and follows FCPS data
  agreements. Never put an API key in this page.

## Pilot it (for IT / OCS)

1. **Customize** the `CONFIG` block at the top of the script in `taskpane.html`: domains, known services,
   reporting instructions and help contact.
2. **Host** `taskpane.html` and `assets/` on any HTTPS web server FCPS controls (an internal web
   server, Azure Static Web Apps, SharePoint-hosted static files and so on).
3. In `manifest.xml`, replace every `https://YOUR-HOST` with that address.
4. **Test it yourself:** in Outlook, go to *Get Add-ins → My add-ins → Add a custom add-in → Add from file*
   and choose `manifest.xml`.
5. **Pilot group:** in the Microsoft 365 admin center, go to *Settings → Integrated apps → Upload custom apps*,
   upload the manifest, and assign it to a pilot group (one school or the OCS team). Expand to everyone after that.

Works in new Outlook for Windows, classic Outlook (desktop), Outlook on the web and Outlook for Mac.
Header checks need Mailbox requirement set 1.8, which current Outlook versions support. On older clients those checks
are skipped. Mobile Outlook needs a `MobileFormFactor` section added to the manifest.

## Known limits / next steps

- These are rule-based checks. They catch the common patterns, not every scam. Tune the wording
  lists in `LANGUAGE` using real reports from OCS.
- If FCPS uses a link rewriter other than Safe Links (Proofpoint, Mimecast), add it to `unwrap()`.
- Brand look-alikes for other services (for example `schoo1ogy`) aren't detected yet.
  Add the main vendor domains to an `imitatesTrusted`-style check.
- Possible additions: a usage counter (anonymous), Spanish and other languages, and an optional AI explanation.
