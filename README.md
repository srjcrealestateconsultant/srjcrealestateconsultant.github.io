# SRJC Real Estate Consultant — website

A responsive, static multi-page website that can be hosted directly with GitHub Pages. No build tools, frameworks or backend are required.

## Pages
- `index.html` — home
- `about.html` — about SRJC
- `services.html` — services
- `properties.html` — property categories
- `locations.html` — service areas
- `contact.html` — contact details and WhatsApp enquiry form

## Publish with GitHub Pages
1. Create a GitHub repository (for example, `srjc-real-estate-website`).
2. Upload all files and the `assets` folder to the repository root. Keep the folder structure unchanged.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait for GitHub Pages to publish. Your site URL will appear in the Pages section.

## Before publishing — verify these details
The contact details below were carried over from the supplied design reference. Please confirm they are correct:
- Phone / WhatsApp: `+91 93811 47043`
- Email: `santhu84448@gmail.com`
- Address: `Kommadi, Madhurawada, Vizag - 530048`

The reference artwork contained a RERA ID, but it has intentionally not been displayed as a verified credential. Add your exact AP RERA registration details only after checking them against the official record. Do not claim approvals, certifications or guaranteed returns unless you can substantiate them.

## Edit the contact details
Search and replace the phone number and email in the HTML files. Also update the WhatsApp number in `script.js` and in the `wa.me` links in the HTML files. Use international format without `+` in WhatsApp URLs (India: `91` + 10-digit mobile number).

## Enquiry form
The contact form opens WhatsApp with the visitor's details pre-filled. It does not save submissions or send email automatically. For a database-backed form or email delivery, connect a form service or backend.

## Notes
- The logo is an inline SVG/CSS house mark with the new SRJC branding.
- The hero illustration is drawn with CSS, so the site does not depend on external stock-photo URLs.
- Google Fonts are optional; system fallbacks are included.
- This is a starter marketing website, not a property listing database or legal verification service.
