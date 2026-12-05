# Website plan — P. Manogaran

## Product and implementation
Build a responsive, two-page professional profile website for P. Manogaran using the supplied portrait and confirmed biographical details. Page one is a personal introduction with 27 years of insurance experience, service summaries, advisor recruitment invitation, and contact actions. Page two is contact/appointments with his address, business phone, WhatsApp, and email. Phone uses `tel:9843123203`; WhatsApp opens a direct chat with a concise prefilled enquiry/appointment message; email uses `mailto:manogaran.lic@gmail.com`. Use semantic HTML, keyboard-visible focus, accessible labels, responsive layout, and plain HTML/CSS/JS to keep the site lightweight and easy to update. Do not invent a WhatsApp backend: the link opens WhatsApp with the message ready, and the visitor sends it.

Use confirmed role wording: Chief Business Manager at Galaxy Health Insurance; 27 years of insurance experience; currently associated with LIC of India (without implying a specific appointment/designation); services in health insurance, life insurance, mutual-fund investment guidance; recruitment enquiries for Galaxy business development managers/advisors. The user also supplied a Master of Arts (M.A.), AMFI-certified mutual-fund advisor, Chairman's Club membership, and the Fellow Chartered Financial Practitioner (FChFP) Singapore qualification. The full FChFP title and acronym were checked against IFPAS and APFinSA sources, but personal award/registration was not independently verified. Do not invent claims, product promises, or additional credentials.

## Project structure
- `index.html`: home/profile, services, recruitment, global navigation/footer.
- `contact.html`: enquiry and appointment page, direct call/WhatsApp/email links, address.
- `assets/manogaran.jpg`: user's supplied portrait.
- `styles.css`: shared responsive visual system and page styles.
- `script.js`: mobile navigation and current-year enhancement only.
- `manus-routes.json`: root-served source route manifest for `/` and `/contact.html`.
- `dist/`: generated static build output, populated by the configured build command.

## Design
Three candidate directions (tail-probability notes): Quiet Assurance 0.07; Modern Ledger 0.06; Coimbatore Heritage 0.08. Choose Quiet Assurance, aligned with the user's request for professional, realistic, human-made presentation. Movement: contemporary editorial profile design. Principles: personal, composed, credible, locally grounded. Color philosophy: warm ivory and deep evergreen with restrained brass accents suggest reassurance and established experience without looking like a generic corporate template. Layout: offset editorial columns and generous margins; portrait anchors the home hero, not a stack of identical cards. Motifs: a fine brass rule and a small circular seal monogram. Interaction: direct, purposeful call/WhatsApp/email actions with no unnecessary form submission. Animation: subtle hover transitions, reduced-motion aware; no looping motion. Typography: a readable system sans for body paired with Georgia editorial serif headlines; no remote font dependency. Brand essence: experienced local insurance and financial-services professional, personal and straightforward; adjectives: steady, considerate, knowledgeable. Voice: warm, concise, respectful. Example: “A steadier way to plan ahead.” “Feel free to get in touch for an enquiry or appointment.” Wordmark: initials PM in a fine circular mark beside the name. Signature color: deep evergreen.

## Delivery
Keep content concise and accurate. Add a short friendly personal note, a clear enquiry invitation, and a brief general informational note rather than implying guaranteed coverage or investment outcomes. The site is an informational contact profile, not an insurer's official product page.
