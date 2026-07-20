# The Surveillance Stack

> An open, plainly sourced investigative dossier on the public-private surveillance infrastructure in the United States — the camera networks, license-plate readers, drone sensors, biometric databases, and AI report-writers that American police and federal immigration agents now run, and the unmarked contracts that wire them together.

## What's in this repository

A single self-contained HTML file at the repository root. No build step. No backend. No framework. Drop it on any static host and it renders.

The page walks through nine sections, in order:

1. **The Doctrine** — how the Fourth Amendment's warrant requirement got routed around through private surrogacy. Third-party doctrine (Smith v. Maryland), Carpenter v. United States (2018), and the gap that companies fill.
2. **The Companies** — nine firms grouped by what they actually do in the stack:
   - **Visual Data Capture:** Flock Safety · Clearview AI · Ring (Amazon) · Motorola Solutions / Vigilant
   - **Synthesis & AI:** Palantir Technologies · Axon (formerly TASER International) · Anduril Industries
   - **Intercept & Device Telemetry:** L3Harris Technologies · Dataminr · LexisNexis Risk Solutions
3. **What They All Do** — eight recurring practices the firms share, each tagged to the companies that practice it.
4. **Documented Harms** — eight named cases with sources (Romani plate-search slur terms; Denver police Flock data searched 1,400+ times for ICE; a six-state Flock query used to identify an out-of-state abortion patient; a journalist-source subpoena built on a doorbell-camera perimeter; Axon's Draft One writing police reports that prosecutors in some counties already refuse to file; and others).
5. **The Law** — the constitutional and statutory provisions this stack collides with, each marked with current status (violated, unsettled, or mixed).
6. **Government Complicity** — eight dates from 2003 forward showing the federal government's procurement, funding, and contracting side of the same story: In-Q-Tel funding of Palantir; NYPD predictive policing; Amazon's acquisition of Ring; ACLU v. Clearview; the 2022 resignation of Axon's AI Ethics Board; the April 2025 Palantir ImmigrationOS contract; continued DHS / CBP expansion.
7. **The Pattern** — a two-column comparison of seven signature features of authoritarian surveillance against what the dossier documents the United States now has.
8. **A Tool** — a working public-records request generator. Pick a vendor, enter your city or county records custodian, get a 2,400-character state-specific letter to send by email and certified mail.
9. **What To Do With This** — three tracks: file the request, push for legislation, support the litigation that has to catch up to the procurement record.

The page also hosts a working FOIA request generator near the bottom of Section 8. It accepts a vendor pick list, an agency name, a "years back" range, and a free-form add-on, and outputs a letter your local police department's records custodian is legally required to answer.

## How to view

**Double-click `index.html`.** The file works directly out of a file:// URL for the read of the dossier. The clipboard code falls back to `document.execCommand('copy')` when the modern Clipboard API isn't available, which is the case in some `file://` contexts.

**Or serve it locally:**

```bash
python3 -m http.server
# or
npx serve .
```

then visit `http://localhost:8000/`.

**Or deploy it:**

Drop `index.html` on any static host — GitHub Pages, Netlify, Vercel, Cloudflare Pages, S3+Bucket, an nginx folder. There's no server-side runtime. The file's only external dependency is three Google Font families loaded via standard `<link>` pairs in the document head.

## Browser support

Tested against current Chromium, Firefox, and WebKit. The page uses:

- CSS Grid and `clamp()` for fluid typography (everywhere from ~2018 onward).
- `IntersectionObserver` for reveal-on-scroll and the stat-counter animation (everywhere from ~2017 onward).
- `backdrop-filter` for the top-nav blur (Safari needs the `-webkit-` prefix; included).
- `prefers-reduced-motion: reduce` for the animation-on / animation-off switch.
- Vanilla JS, no framework, no transpilation, no polyfills, no global leaks.

If you open it in something older than 2018, the page still renders; you'll just lose the smooth-scroll, the nav blur, and the scroll-revealed fades.

## Accessibility

The page is built to WAI-ARIA landmarks:

- `<nav aria-label="Primary">` for the top navigation.
- `<main id="main">` wrapping the dossier body, with a `<a class="skip-link" href="#main">Skip to main content</a>` as the first child of `<body>` for keyboard users.
- Each `<section>` carries `aria-labelledby="title-<sectionId>"` pointing at its `<h2>`.
- The four giant stat counters carry `aria-label="Over N billion"` so screen-readers announce the final value rather than the animated-from-zero count.
- The FOIA form has full `<label for="…">` bindings, autocomplete hints, explicit `inputmode="numeric"` on the years field, real `<form>` semantics, and the buttons carry explicit `type="submit"` / `type="button"`.
- Body text is set in a serif with a contrast ratio above 9:1 against the dark base; muted meta-labels are within AA range.
- The page respects `prefers-reduced-motion: reduce`: all animations collapse to instant and the reveal-on-scroll opacity shifts are disabled.

## Sourcing philosophy

Every factual claim on the page links to a source. The links appear in three places:

- Inline `<span class="redact" data-source="…">` annotations throughout the body. Hover any underlined phrase to see the source as a small red label.
- A numbered footer source list of the most-cited references at the bottom of the page.
- The hover tooltips also encode the publication year on most references, so recent reporting and older reporting can be told apart at a glance.

Where a claim is drawn from multiple reports, the `data-source` value names the report that opens the document trail. Court filings are named as they appear in the docket. ACLU and EFF investigations are titled as published. Corporate press releases are cited by date and dollar amount. The vendor—city-council misrepresentations surfaced in the dossier (Oshkosh WI, April 2026; Denver 2024–2025; BIPA settlement, May 2022) are recorded with the city and audit log as the citation, not with a stray adjective.

The page does not paraphrase or aggregate news from secondary sources. It also does not editorialize beyond the comparison grid in Section 7.

## Contributing

The dossier is meant to be living, not frozen. Two kinds of contribution matter:

- **Outdated or wrong facts.** If a fact on the page is no longer accurate because the underlying record has changed (a contract cancelled, a court ruling issued in the firm's favor, a CEO departure, an appellate reversal), open an issue or pull request with the URL and date of the new evidence.
- **New evidence against a covered company.** If you have a record (court filing, audit log, internal email, FOIAs response) that adds or modifies what's in a company dossier, send it. Most of the cases in Section 04 came from sources beyond the original journalists; they're listed by source so attribution stays clean.

Please don't change the page's voice in pull requests. The tone is on purpose: investigative, sourced, restrained in adjectives. If you think a passage can be sharper, push back with a reason and an alternative.

## Disclaimer

This is an investigative dossier, not legal advice. The page names court decisions and statutes for context; none of it substitutes for an attorney representing you or your organization. If you generate a public-records request using the FOIAs tool, check your state's specific records law and exemptions first — the generator gives you a working draft, not a complete legal strategy.

The page does not speak for the organizations whose filings it cites. The ACLU, EFF, Brennan Center, MuckRock, and Georgetown Center on Privacy & Technology publish their own analyses; this dossier compiles and cross-references those analyses alongside reported court filings, corporate disclosures, and procurement records.

## License

This work is licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/).

You can copy and redistribute the material in any medium or format, and remix it for non-commercial purposes, under the following terms:

- **Attribution** — credit the work to "The Surveillance Stack" with a link back to this repository.
- **NonCommercial** — you may not use the material for commercial purposes without prior permission.
- **ShareAlike** — if you remix or build upon the material, you must distribute your contributions under the same license.

## Sources (footer summary)

The full source list is at the bottom of `index.html`. The abbreviated list, in order of first appearance:

- EFF — *Atlas of Surveillance* (2025)
- ACLU v. Clearview AI (2020–2022)
- ACLU v. San Jose (ALPR litigation)
- The Markup — *Ring / Neighbors* (2023)
- Brennan Center for Justice — NYPD predictive policing lawsuit
- Georgetown Law — Center on Privacy & Technology
- MuckRock — civilian records-infrastructure reporting
- US Press Freedom Tracker
- *Carpenter v. United States*, 138 S. Ct. 2206 (2018)
- *Smith v. Maryland*, 442 U.S. 735 (1979)
- Illinois Biometric Information Privacy Act (740 ILCS 14)
- USAspending.gov — Palantir ImmigrationOS April 2025 contract award
- Axon — AI Ethics Board resignation letter (June 2022)
- Motorola Solutions — Vigilant Solutions acquisition press release (January 2019)
- L3Harris Technologies — Stingray / cell-site simulator FOIA disclosures
