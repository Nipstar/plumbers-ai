# CLAUDE.md

## Project Overview

Marketing site for **AI Receptionist for Plumbers** — a UK-wide plumber vertical from Antek Automation targeting the plumbing answering-service / AI-receptionist search cluster.

**Live domain:** aiforplumbers.co.uk
**Repo:** github.com/Nipstar/plumbers-ai

**Repo type:** UK-wide plumber vertical site. NOT a location satellite. The plumber sibling to aiforelectricians.co.uk + aireceptionistforlawfirms.co.uk — all three are SPOKES of the national receptionist hub at aivoiceagentreceptionist.co.uk.

## Tech Stack & Build

- Zero build step. Static single-page site.
- `index.html` is the entire site (~2,500 lines) with inline CSS + JS.
- Cloned from a--voice-law-uk (which is cloned from voice-ai-receptionist, which is cloned from aiforelectricians) — keeps the Antek network design system (dark theme, Sora/DM Sans, blue/cyan/green palette) intact.

## Anti-Cannibalisation Rules (CRITICAL)

Three lanes must stay clean:

1. **National only.** No geographic targeting. Locality sites own places.
2. **Hub-and-spoke:** this is the PLUMBER SPOKE. The national receptionist hub (aivoiceagentreceptionist.co.uk) links to this domain from its "plumbers" card. This site must NOT re-fight the generic "ai receptionist" head term — own the PLUMBING terms.
3. **Plumber vertical only.** Do not target electrician / dental / legal / etc. terms — those belong to their own spokes.
4. **HOME-SERVICES OVERLAP CHECK (Andy):** Antek also runs `aivoiceagentsforhomeservices.co.uk`. Before traffic ramps up, check whether that site currently targets plumber terms (plumbing answering service, ai receptionist for plumbers etc.) in H1/headings/title/body. If it does, de-scope it to umbrella/home-services language so this dedicated plumber EMD owns the plumber cluster outright. Two Antek pages competing for the same plumber queries = network self-cannibalisation.

## Plumbing Accuracy Guardrails (CRITICAL)

1. **The AI does NOT quote or perform gas work.** All gas work is carried out by the customer's Gas Safe registered engineers. Explicit in copy, FAQ + schema + footer.
2. **Do NOT claim Antek/AI is Gas Safe registered.** Antek is not Gas Safe — Gas Safe belongs to the plumber, not Antek. The audience cards mention Gas Safe engineers as the AUDIENCE, never as an Antek credential.
3. **No invented plumber client, case study, testimonial or results figure.** The deployment summary strip is generic with a TODO flag for Andy to add a real plumbing reference later.
4. British English. "Certified Retell AI Partner" is real and may be used.

## Architecture

`index.html` is organised:
1. `<head>` — meta, OG/Twitter, single `@graph` JSON-LD (Organization+ProfessionalService + Person), separate FAQPage JSON-LD, all CSS, Retell widget v2
2. Body sections (each with `id=`): `hero`, `pain-points`, `services`, `demo`, `how-it-works`, `who-we-help` (8 plumber-type cards), `why-us`, `founder`, `faq`, `contact`
3. About-micro (SEO-dense paragraph)
4. Footer (Antek parent + hub + electricians + law-firms sister verticals)
5. Bolt demo modal + scripts at end of body

## Schema

ONE @graph in head — Organization+ProfessionalService node (@id `https://aiforplumbers.co.uk/#organization`) + Person node (shared @id `https://www.antekautomation.com/#andynorman`, BYTE-IDENTICAL across every Antek site). FAQPage is a separate `<script type="application/ld+json">` block. Never create a second competing Organization.

## FAQ Parity

Every FAQ must appear identically in BOTH the visible accordion AND the FAQPage JSON-LD. Current count: 10 entries — plumber-specific (what is it, emergency triage, job-type qualification, 24/7, calendar/CMS integration, sounds natural, sole-trader fit, keep your number, Gas Safe guardrail, live demo).

## Contact Form

Self-hosted n8n iframe — same shared form ID as the rest of the network: `https://auto.juxtarank.com/form/17d8ddcd-4860-4dde-bd4a-2de0adb518e2`. iframe min-height 1200px.

## Cal.com Booking

Same antek-automation/30min embed as rest of the network.

## Retell Widget

v2 widget in `<head>` with shared public key + agent ID. `data-dynamic` is `{"site": "plumbers", "domain": "aiforplumbers.co.uk"}`. `#retell-widget-root` is pinned bottom-right via `!important` CSS override.

## Demo

Real plumbing intake demo: **+44 333 051 0944** (plumbing intake configuration on Retell). Surfaced in hero CTA, demo phone card, case-study strip and FAQ. The Bolt chat-iframe modal is inherited from the template — TODO flag in markup for Andy to swap for a plumbing-specific chat demo when available.

## SEO Content Rules

- British English throughout (specialise, organised, colour, behaviour).
- Pricing stays vague — "book a call for a quote". No specific figures.
- "30+ years" is always attributed to **Andy Norman**, not to the company.
- Keep buyer terms in visible H2/H3: "plumbing answering service", "ai receptionist for plumbers", "plumber answering service", "ai receptionist for plumbing services", "plumbing virtual receptionist", "call answering service for plumbers", "ai voice agent for plumbers".

## .htaccess

Forces HTTPS, 301s `/index.html` → `/`, sets security headers (HSTS, X-Content-Type-Options, X-Frame-Options SAMEORIGIN, Referrer-Policy, Permissions-Policy with microphone for boltelectrical.uk iframe).

## Internal Linking

- Footer: Antek Automation parent + aivoiceagentreceptionist.co.uk (hub) + aiforelectricians.co.uk + aireceptionistforlawfirms.co.uk (sister verticals).
- DECISION pending for Andy: whether to cross-link PlumberWebDesign.co.uk as a complementary plumber service (web design ≠ AI receptionist, no keyword conflict). Default: left OUT — add only if you want the association.

## Deployment

Static — push to any host. GitHub: `github.com/Nipstar/plumbers-ai`, branch `main`.
