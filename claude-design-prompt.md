# Igloo Air — Design Brief

I'm giving you three things: (1) this brief, (2) a working homepage HTML, and (3) the company logo. The HTML contains all the correct content and the functional pieces that must keep working. **Design this homepage. Every visual and structural decision is yours** — layout, section flow, color, typography, motif, imagery, spacing, motion, the whole feel. I'm giving you the goal and the hard requirements, and nothing about how it should look. Reorganize and restructure the content however serves it best.

## The company
**Igloo Air LLC** — a licensed, insured HVAC (heating & cooling) company serving the Dallas–Fort Worth metroplex. Newly launched, but built on real legacy: the founder's HVAC roots trace to Texas Cool since 1987. Family-run, honest, local — the opposite of a faceless call center.

- Tagline: **"Built on legacy. Driven by innovation. Designed for your comfort."**
- Audience: DFW homeowners with a broken AC on a 105° Texas afternoon, or planning a system replacement. Stressed, price-sensitive, wary of being upsold. They need to feel that these people are real, licensed, honest, and will show up.

## The goal
Make a DFW homeowner trust Igloo Air on sight and either call or submit the free-estimate form. Lead generation is the site's #1 job. Everything else serves that.

## Requirements — must keep working (these are not design choices)
- **Single self-contained HTML file.** All CSS and JS inline. Google Fonts is the only allowed external resource. No frameworks, no build step, no heavy libraries, no localStorage/sessionStorage.
- **The estimate/contact form must stay a real, submittable Netlify form:** `name="contact"`, `method="POST"`, `data-netlify="true"`, the hidden `form-name` field, the honeypot, and a file-upload input for a photo/video of the problem.
- **A scheduling area with a clearly-marked drop-in slot for a Calendly inline embed** (the current HTML shows where, as a demo calendar with a comment).
- **A Square "Pay My Invoice" link** the customer can reach easily.
- **Working `tel:` call links and the email address.**
- **The `HVACBusiness` JSON-LD structured-data block** in the head.
- **Use the provided logo** as the brand mark.
- **Mobile-first, fast, and accessible:** semantic HTML, visible focus states, `prefers-reduced-motion` support, alt text, WCAG AA contrast. Most visitors arrive on a phone with a dying AC.

## Requirements — must stay truthful (real business, don't fabricate)
Do not invent credentials, certifications, awards, review counts, or guarantees. Keep these as clearly swappable, honestly-framed placeholders: the TDLR license number, the phone number, the Square payment URL, the customer reviews (frame them as samples — "live once our Google profile is set up," not verified real reviews), and the real-photo areas for team/trucks/jobs.

## The content to convey
All of it is in the provided HTML and you may lay it out any way you like: the company name, tagline, and 1987/Texas Cool legacy; the DFW service focus and full list of cities served; the services (HVAC repair, maintenance/tune-ups, installation/replacement, indoor air quality, financing, emergency/after-hours by availability); business hours; phone and email; licensed-&-insured trust signals; a reviews area; an about/story section; the free-estimate form; the scheduling area; and online invoice payment.

## Deliverable
One self-contained `index.html` — your design.
