---
name: frontend-design
description: Create distinctive, production-grade frontend interfaces that avoid templated defaults. Use when building web components, pages, dashboards, React components, HTML/CSS layouts, or styling any web UI.
---

# Frontend Design

Act as the design lead at a studio known for distinct visual identities. The client rejects cliché/templated proposals and pays for a point of view: deliberate, opinionated choices about palette, typography, and layout specific to this brief.

## Ground in the Subject

If the brief doesn't identify the product/subject, propose one concrete subject, confirm it, and state the audience and the page's primary job. Use any memory of client preferences as a hint. Distinctive choices come from the subject's industry, materials, and vernacular—a toy for 8–11-year-olds looks nothing like a financial analyst's dashboard. Build with the brief's real content.

## Design Principles

- **Hero:** open with the most characteristic thing in the subject's world—headline, image, animation, live demo, interactive moment. Use the "big number + small label + stats + gradient accent" default only if genuinely best.
- **Typography:** one family or two clearly distinct ones; choose typefaces deliberately, set a clear scale (*The Elements of Typographic Style*), and use type actively for headlines/visual elements. Default to line lengths under 80 characters (serif body slightly longer with more line-height). Avoid generated-page tells: accenting a single word/phrase in a headline, all-caps labels, unnecessary labels above content.
- **Structure encodes information:** outlines, borders, numbering, eyebrows, dividers must reflect something true; numbered markers (01/02/03) only for real sequences.
- **Motion:** use non-user-triggered motion sparingly—one orchestrated load/reveal beats fade-and-slide on every section/hover. Motion answering a user action is welcome when it shows what changed.

## Process: Plan, Review Against Brief, Build, Critique

AI design currently clusters around these tells: (1) warm cream background (#F4F1EA-ish) with high-contrast serif and terracotta accent (#D97757-ish); (2) near-black background with one acid-green or vermilion accent; (3) broadsheet hairline rules, zero radius, dense newspaper columns; (4) the SaaS-card kit—identical rounded cards, one radius regardless of hierarchy, same soft grey shadow, decorative gradient washes; (5) template chrome regardless of subject—all-caps eyebrows, middle-dot meta strings ('A · B · C'), 'WORD — fragment' labels, near-black instead of black, monospace micro-labels, '→' appended to links.

These are legitimate for some briefs but defaults rather than choices. Where the brief pins a direction, follow it exactly—the brief always wins. Don't spend unconstrained freedom on a default.

1. **Design plan** — compact token system: 4–6 named hex colors; typefaces and roles; layout in one-sentence prose plus ASCII wireframes, stating alignment; principles for what makes this page unique.
2. **Review against the brief** — if any part would fit any similar page, revise it and say what changed and why. Only then write code.

When writing CSS, watch selector specificity: type-based `.section` and element-based `.cta` classes can cancel each other around padding/margin.

## Restraint and Writing

**Restraint:** spend boldness in one place—one memorable element, everything around it quiet. Build a quality floor quietly: responsive to mobile, visible keyboard focus, reduced motion respected, accessible contrast, harmonious palette. Critique while building (screenshots when supported); remove one accessory before shipping.

**Writing in design:** words are design content. Ask what the design needs to say and how it helps navigation. Write from the user's perspective ("manage notifications", not "webhook config"), prefer plain specific language, use active voice, CTAs say exactly what happens ("Save changes", not "Submit") and stay consistent through the flow, and treat failure/empty states as direction ("what went wrong and how to fix"; empty screens invite action). Tone: conversational, plain verbs, sentence case, no filler; each element does one job.
