---
name: lorkindoc
description: >-
  Lorhard's in-house design system for formal, long-form HTML documents — contracts, consulting reports, research, sector notes, equity research, and client deliverables that must print or export to PDF cleanly.
  Trigger on: "draft an MSA", "SOW for <client>", "consulting report", "industry report", "white paper", "PDP research", "put this in Lorhard style", "Lorkindoc template", or requests for a printable document in serif body text with Letter / 1in margins.
  Opinionated single-template by design — one shared typographic system (serif body, #be9c72 gold rule, 580px measure, uppercase h2, italic h3) adapted to three scenarios only: contracts, named-client reports, and general reports. Not a general-purpose HTML generator.
  Do NOT use for: marketing pages, campaign microsites, social graphics, short landing pages, product UI, slide decks, email HTML, interactive dashboards, or dynamic web apps — Lorkindoc assumes static, paginated, text-heavy output and will decline visual-impact-first asks.
disable-model-invocation: false
argument-hint: "[document type + subject, e.g. 'MSA for Acme', 'industry report on vertical AI']"
---

# Lorkindoc — Lorhard's Formal Document Design System

A single-file distillation of the typographic and structural rules behind every long-form document Lorhard publishes — contracts, consulting reports, and sector research — encoded as a reusable HTML/CSS skeleton.

This skill produces **structure and style, not content**. It will not inject business terms, pricing, legal clauses, client data, or analysis. The author supplies those; Lorkindoc guarantees a Lorhard document looks, paginates, and prints like a Lorhard document regardless of who drafted it.

Lorkindoc is **opinionated and narrow**. It encodes one shared design language — serif body, gold rule at #be9c72, 580px measure, uppercase small-caps h2, italic h3, Letter paper with 1in margins — and adapts it to three scenarios (contracts, named-client reports, general reports). It does not offer themes, variants, or visual flexibility beyond those three cases.

## When this skill activates

This skill triggers when a task calls for a **formal, printable long-form document** published under the Lorhard brand. Users often describe the need without naming Lorkindoc directly:

- Drafts a contract — MSA, SOW, NDA, service agreement, procurement agreement
- Produces a consulting report, research report, competitive analysis, or PDP study for a named client
- Writes a sector note, industry research report, security / equity research, or white paper under Lorhard's own name
- Explicitly requests "Lorhard style," "Lorkindoc style," or "our official document format"
- Asks for HTML that must print or export to PDF cleanly (Letter, 1in margins, serif body)

**Works across scenarios:** client-facing legal documents, internal research memos, externally published thought leadership, and any long-form output that must carry Lorhard's visual identity.

**Exclusions:** marketing pages, campaign microsites, social graphics, short landing pages, product UI, or anything that prioritizes visual impact over editorial density — these belong to a separate frontend design system, not Lorkindoc.

Also not for: slide decks, email HTML, interactive dashboards, dynamic web apps — Lorkindoc assumes static, paginated, text-heavy output.

---

## How to use this skill

1. **Identify the scenario.** Contract (A), named-client report (B), or general report (C). If the request is ambiguous, ask once before generating.
2. **Copy the Complete Style Baseline** as the starting `<style>` block. Do not recolor, resize, or rewiden.
3. **Tailor the cover and footer** to match the scenario. The three Scenario sections below enumerate what must appear, what is optional, and what is forbidden.
4. **Paste the standard logo snippet verbatim** for scenarios B and C. Never substitute an `<img>`, remote URL, or redrawn SVG.
5. **Wrap every unfilled field** in `<span class="placeholder">{{…}}</span>` so the author can find and replace them at review time.
6. **Do not supply business content.** Clauses, pricing, analysis, client data, and sensitive information are the author's responsibility. This skill delivers scaffolding only.

---

## Core Design Language

These choices are non-negotiable. Deviating from any of them breaks Lorhard's visual identity across the document family.

### Typography

English text is set in Times New Roman; CJK text falls back through Noto Serif SC → SimSun → Songti SC. Every face is resolved from the fonts installed on the reader's machine; never load one over the network. All four share a serif classification, which is what keeps mixed-language passages visually coherent. Complete `font-family` stack is in the Complete Style Baseline below.

### Color

| Token | Hex | Role |
|---|---|---|
| Primary text | `#111` | Headings, emphasized body, table headers |
| Secondary text | `#444` | Subtitles, table cells, block quotes |
| Tertiary text | `#888` | Cover labels, TOC sub-items |
| Footer text | `#666` | `.doc-footer` and `.site-footer` — solid color, never stacked with `opacity` (≥ 4.5:1 on white) |
| Rules / borders | `#bbb` / `#ccc` / `#ddd` | h2 top border, table dividers, TOC dotted leaders, `<hr>` |
| Brand gold | `#be9c72` | The 60px rule under the cover title. **The only chromatic element.** |
| Highlight background | `#fffbe6` (with `#e6d9a0` border) | Placeholders, key figures, pull quotes |

**Principle:** the document is grayscale with one restrained accent. Any color beyond `#be9c72` and the highlight pair is a bug.

### Type scale and rhythm

Base: `html { font-size: 12pt }`, compressing to `11.5pt` when printed. Line-height is `1.55`.

**Heading rhythm (non-negotiable):**
- `cover-title` 28pt 700, `cover-subtitle` 11pt italic
- `h1` 18pt centered; `h2` 12pt uppercase + `letter-spacing: .03em` + top border `.5px #bbb`; `h3` 11pt italic, no border
- Body paragraphs are justified (`text-align: justify`)

### Measure

- **Cover:** full viewport (`min-height: 100vh`), `padding: 100px 72px`, centered.
- **Body:** `max-width: 580px`, horizontally centered. This is Lorkindoc's signature measure. **Never widen it.**

### Print contract

All Lorkindoc documents default to US Letter with 1in margins (`@page { size: letter; margin: 1in }`). Under print, the font shrinks to 11.5pt, h2/h3 avoid widowing, paragraphs enforce `orphans: 3; widows: 3`, and tables never break across pages. Every document must export to PDF or print cleanly — if a document looks right on screen but breaks when printed, it is wrong.

---

## Document Shell

Every Lorkindoc document is a linear sequence of up to five sections. Which sections appear depends on the scenario (see below).

```
1. <Cover>          — Full-page title block. Always present.
2. <TOC>            — Table of contents. Required for contracts; strongly recommended
                      for reports; may be omitted only for short reports (< 4 h2 sections).
3. <DocBody>        — The body: h1/h2/h3, paragraphs, tables, block quotes. Uses .doc-body.
4. <SignaturePage>  — Countersignature block. Contracts only.
5. <Footer>         — Lorhard-branded footer. Reports only (never for contracts).
```

A contract ends at the signature page. A report ends at the branded footer. These terminations are mutually exclusive — do not mix.

---

## Table of Contents

Lorkindoc TOCs adopt a book-style layout: an uppercase small-caps title, dotted leaders connecting entry to edge, manual numbering, and indented sub-entries. The visual language aligns with the document's serif body and Letter-page proportions.

**Requirement by scenario:**

| Scenario | TOC |
|---|---|
| A — Contract | Required — every contract must have a TOC between cover and body. |
| B — Named-client report | Strongly recommended; required unless the report has fewer than 4 `h2` sections. |
| C — General report | Strongly recommended; required unless the report has fewer than 4 `h2` sections. |

**Structural rules:**

- Container is `<div class="toc">` with page-break after (the TOC always occupies its own page).
- Title is `<p class="toc-title">TABLE OF CONTENTS</p>` — uppercase with wide letter-spacing. The title follows the document's primary language; use the canonical translation in whichever language the document is written in. Brand-identity tags on the cover (`Confidential`, `Execution Version`, `Internal Reference`) follow the same rule.
- Entries live in a `<ul>`, not `<ol>`. Numbering is **written into the text** (`1. Framework, SOWs, and Order of Precedence`) rather than generated by the list element. This keeps numbering controllable across jumps, appendices, and renumbered sections.
- Every entry links to a section anchor (`<a href="#sec-1">…</a>`). Anchors follow the `sec-<N>` convention for contracts; reports may use slug anchors (`#methodology`, `#case-studies`).
- Sub-entries use `<li class="toc-sub">`. Indented 18px, smaller type, no dotted leader — they should read as a quiet continuation of their parent.

**Standard markup:**

```html
<div class="toc">
  <p class="toc-title">TABLE OF CONTENTS</p>
  <ul>
    <li><a href="#sec-1">1. Framework, SOWs, and Order of Precedence</a></li>
    <li><a href="#sec-2">2. Services</a></li>
    <li><a href="#sec-3">3. Scope of Services and Phase Objectives</a></li>
    <li class="toc-sub"><a href="#sub-3-1">3.1 Phase I — Launch and Conversion Foundation</a></li>
    <li class="toc-sub"><a href="#sub-3-2">3.2 Phase II — Content Operating System (Reference Only)</a></li>
    <li><a href="#sec-4">4. Acceptance Procedure</a></li>
  </ul>
</div>
```

CSS (`.toc`, `.toc-title`, `.toc li`, `.toc .toc-sub`) lives in the Complete Style Baseline below; do not duplicate it here.

---

## The Three Scenarios

**Shared invariants across all scenarios:** typography, color, type scale, measure, heading rhythm, gold rule, print contract.
**Permitted differences:** cover wording, signature page, footer presence, UTM parameters.

> **Note on language.** All English strings in the examples below (`Confidential`, `Execution Version`, `Internal Reference`, `Industry Report`, `Published by`, `Prepared by Lorhard for …`, binding-language declarations, etc.) are illustrative. Per the **Language policy** in Generation Workflow, translate them to the document's primary language. The only strings that stay canonical regardless of language are proper nouns (`LORHARD INC`) and widely understood abbreviations (MSA, SOW, NDA, …).

### Scenario A — Contract

For MSAs, SOWs, NDAs, service agreements, procurement agreements, and any mutual legal instrument.

**Cover must include:**
- Top-right confidentiality tag: `<div class="cover-conf">Confidential</div>`
- Label above the title: `Execution Version` (or `Execution Version — Phase I` for phased documents)
- Main title — e.g. `Master Services Agreement`, `Statement of Work`
- **Subtitle (optional, italic):** Subordinate or phased documents may include a subtitle naming the parent agreement, e.g. `Under the Master Services Agreement dated April 1, 2026`
- **Parties block** (required):

  ```html
  <div class="cover-parties">
    <div class="cover-party">
      <div class="cover-party-role">Customer</div>
      <div class="cover-party-name">{{Counterparty legal name}}</div>
    </div>
    <div class="cover-and">and</div>
    <div class="cover-party">
      <div class="cover-party-role">Provider</div>
      <div class="cover-party-name">LORHARD INC</div>
    </div>
  </div>
  ```

- Effective date

**Table of contents:** required. Contract entries link to `#sec-<N>` anchors. See **Table of Contents** for markup and requirement rules.

**Body:** lead with a single-line `<blockquote>` declaring which language version is legally binding — phrase it naturally in the document's primary language (e.g. for an English contract: `This English-language version is the binding contract document.`). Then an uppercase `<h1>` title, followed by numbered h2 sections (`1. …`, `2. …`). Clauses are numbered with `<span class="clause-num">1.1</span>` in bold. Sub-lists use Roman numerals `(i) / (ii) / (iii)`.

**Signature page (required):** on its own page, opening with `IN WITNESS WHEREOF …`, followed by two signature blocks — Customer and Provider — each with By / Name / Title / Date fields.

**Forbidden in contracts:** the Lorhard logo on the cover, X or GitHub icons, `© Lorhard`, Privacy link, UTM parameters, or any marketing-style footer. Contracts terminate at the signature page.

### Scenario B — Named-client report

For consulting reports, product research, competitive analyses, PDP studies, and any deliverable written for a specific, identified client.

**Cover must include:**
- Confidentiality tag `<div class="cover-conf">Confidential</div>` (or `Internal Reference` depending on distribution)
- Label: `Internal Reference`, `Client Deliverable`, or similar
- Main title — the research topic
- Italic subtitle describing scope
- **Co-authorship block** (Client × Lorhard):

  ```html
  <div class="cover-parties">
    <div class="cover-party">
      <div class="cover-party-name">{{Client name}}</div>
    </div>
    <div class="cover-and">&times;</div>
    <div class="cover-party">
      <div class="cover-party-name">Lorhard</div>
    </div>
  </div>
  ```

  Do **not** use the `Customer` / `Provider` role labels here — those are reserved for contracts.

- Date
- Meta block — entry count, document type, version

**Logo:** required. Paste the Standard Inline Snippet from **Logo** verbatim, directly above `cover-label`.

**Table of contents:** strongly recommended for reports with four or more h2 sections; see **Table of Contents**.

**Footer (required, same structure as the lorhard.com site footer; solid `#666` instead of the site's translucent treatment):**

```html
<div class="doc-footer">
  <div class="footer-note">Prepared by Lorhard for {{Client}} · Internal reference only</div>
  <div class="site-footer">
    <a href="https://x.com/lorhardinc" target="_blank" rel="noopener noreferrer">
      <svg width="12" height="12" viewBox="0 0 24 24" fill="currentColor" role="img" aria-labelledby="lorkindoc-footer-x-title"><title id="lorkindoc-footer-x-title">X</title><path d="M14.234 10.162 22.977 0h-2.072l-7.591 8.824L7.251 0H.258l9.168 13.343L.258 24H2.33l8.016-9.318L16.749 24h6.993zm-2.837 3.299-.929-1.329L3.076 1.56h3.182l5.965 8.532.929 1.329 7.754 11.09h-3.182z"/></svg>
    </a>
    <a href="https://github.com/Lorhard" target="_blank" rel="noopener noreferrer">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor" role="img" aria-labelledby="lorkindoc-footer-github-title"><title id="lorkindoc-footer-github-title">GitHub</title><path d="M12 .297c-6.63 0-12 5.373-12 12 0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61C4.422 18.07 3.633 17.7 3.633 17.7c-1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 22.092 24 17.592 24 12.297c0-6.627-5.373-12-12-12"/></svg>
    </a>
    <span class="copy">&copy; 2026 Lorhard</span>
    <a href="https://lorhard.com/privacy">Privacy</a>
  </div>
</div>
```

### Scenario C — General report

For sector notes, industry research, equity / security research, white papers — anything published under Lorhard's own name, not on behalf of an external client.

**Cover must include:**
- Confidentiality / distribution tag appropriate to audience — `Public`, `Internal`, or `Confidential`
- Label: `Industry Report`, `Sector Note`, `White Paper`, etc.
- Main title
- Italic subtitle
- **Byline block — Lorhard only**, no `×` pairing:

  ```html
  <div class="cover-parties">
    <div class="cover-party">
      <div class="cover-party-role">Published by</div>
      <div class="cover-party-name">Lorhard</div>
    </div>
  </div>
  ```

- Date
- Meta block — analyst, coverage scope, version

**Logo / Table of contents:** same rules as Scenario B.

**Footer (required, identical structure to Scenario B):** X icon + GitHub icon + `© 2026 Lorhard` + Privacy link. Replace the `footer-note` with `Published by Lorhard · For informational purposes only` or an equivalent disclaimer appropriate to the report type.

---

## Logo

| Scenario | Logo | Placement |
|---|---|---|
| A — Contract | ❌ Omitted | — |
| B — Named-client report | ✅ Required | Above `cover-label`, centered |
| C — General report | ✅ Required | Above `cover-label`, centered |

The logo must be **inlined as SVG** inside every Lorkindoc document. The Lorkindoc skill ships to an independent public repo (lorkinsey), so it cannot depend on any main-repo file path; and formal documents must remain viewable offline, printable, and convertible to PDF without fetching remote assets. The Standard Inline Snippet below is the single source of truth; when the logo changes visually, update it here first and re-sync all downstream documents. All hard rules are consolidated in **Guardrails**.

**Standard Inline Snippet (single source of truth — copy verbatim):**

```html
<a href="https://lorhard.com/" target="_blank" rel="noopener noreferrer" class="cover-logo-link">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1024 1024" class="cover-logo" role="img" aria-labelledby="lorkindoc-logo-title">
    <title id="lorkindoc-logo-title">Lorhard</title>
    <rect width="1024" height="1024" rx="230" fill="#0B0B0B"/>
    <circle cx="410" cy="410" r="250" fill="#5E5E5E"/>
    <circle cx="614" cy="614" r="250" fill="#F5F5F5"/>
    <path fill="#0B0B0B" fill-rule="evenodd" d="M605.50 460.05C665.83 469.50 707.00 526.59 707.00 599.00C707.00 691.00 668.00 756.50 593.00 756.50C543.00 756.50 508.50 719.00 508.50 666.00C508.50 612.00 549.00 571.00 600.00 571.00C627.86 571.00 647.96 577.90 662.70 596.50C659.78 546.70 635.97 509.64 596.85 498.63C592.74 497.65 590.82 494.32 592.06 490.30C594.81 481.31 597.57 472.32 600.33 463.32C601.03 461.03 603.10 459.72 605.50 460.05ZM615.00 610.00C582.00 610.00 553.50 634.00 553.50 669.00C553.50 697.00 570.00 716.00 595.00 716.00C628.00 716.00 653.50 692.00 653.50 657.00C653.50 629.00 640.00 610.00 615.00 610.00Z"/>
  </svg>
</a>
```

CSS rules live in the **Complete Style Baseline** below (`.cover-logo-link` and `.cover-logo`). Do not duplicate them elsewhere — a single CSS source prevents dimension drift between documents.

---

## UTM Tracking (recommended, optional)

Every link to `https://lorhard.com/` inside a Lorkindoc document — the logo's outer `<a>`, the Privacy link in the footer, any inline reference — **should** carry UTM parameters so the site's analytics can distinguish traffic originating from our formal documents. UTM parameters are URL tags only; they introduce no new data collection and do not affect the privacy policy.

**Applies to Scenarios B and C only.** Contracts (Scenario A) have no logo or footer links to tag, so UTM is irrelevant.

**Naming convention:**

| Parameter | Value | Meaning |
|---|---|---|
| `utm_source` | `lorkindoc` | Fixed. Marks traffic as originating from a formal Lorhard document. |
| `utm_medium` | `client-report` or `industry-report` | Scenario type. |
| `utm_campaign` | Document slug (kebab-case) | e.g. `acme-pdp`, `q2-ai-sector`. |

**Examples:**

```html
<!-- Scenario B — named-client report -->
<a href="https://lorhard.com/?utm_source=lorkindoc&utm_medium=client-report&utm_campaign=acme-pdp" target="_blank" rel="noopener noreferrer" class="cover-logo-link">…</a>

<!-- Scenario C — general report -->
<a href="https://lorhard.com/?utm_source=lorkindoc&utm_medium=industry-report&utm_campaign=q2-ai-sector" target="_blank" rel="noopener noreferrer" class="cover-logo-link">…</a>
```

**Do not do:**

- ❌ Tracking pixels (`<img src="…/pixel.gif">`) — they fail under print and PDF export, leaving a broken image icon.
- ❌ Inline `<script>` or remote JavaScript — lost on PDF export, frequently blocked by client firewalls, and would trigger a privacy policy update.
- ❌ Any tracking parameters or scripts inside a contract document.

---

## Placeholders

Every unfilled dynamic field uses `<span class="placeholder">{{…}}</span>`. Wrapping this way makes unresolved fields visually unmistakable at review time. Apply it to `{{company name}}`, `{{amount}}`, `{{date}}`, and any other `{{…}}` token.

The rendered style is a muted yellow background with a bronze border (`#fffbe6` / `#e6d9a0` / `#7a6a1e`). CSS is in the Complete Style Baseline.

---

## Complete Style Baseline

Every Lorkindoc document starts from this `<style>` block. Append signature-related rules for contracts; append footer rules for reports.

```css
* { margin: 0; padding: 0; box-sizing: border-box; }
html { font-size: 12pt; }
body { font-family: 'Times New Roman','Noto Serif SC','SimSun','Songti SC',serif;
       color: #111; line-height: 1.55; background: #fff; }

/* Cover */
.cover { min-height: 100vh; display: flex; flex-direction: column;
         justify-content: center; align-items: center; text-align: center;
         padding: 100px 72px; page-break-after: always; position: relative; }
.cover-conf { position: absolute; top: 48px; right: 48px;
              font-size: 9pt; letter-spacing: .2em; text-transform: uppercase; color: #888; }
.cover-label { font-size: 9pt; letter-spacing: .18em; text-transform: uppercase;
               color: #888; margin-bottom: 20px; }
.cover-title { font-size: 28pt; font-weight: 700; color: #111; line-height: 1.2; margin-bottom: 10px; }
.cover-title::after { content: ''; display: block; width: 60px; height: 1.5px;
                      background: #be9c72; margin: 20px auto 0; }
.cover-subtitle { font-size: 11pt; color: #444; margin-bottom: 48px;
                  max-width: 480px; font-style: italic; }
.cover-parties { display: flex; align-items: center; gap: 36px; margin: 36px 0; }
.cover-party { text-align: center; }
.cover-party-role { font-size: 8pt; letter-spacing: .15em; text-transform: uppercase;
                    color: #888; margin-bottom: 4px; }
.cover-party-name { font-size: 13pt; font-weight: 700; color: #111; }
.cover-and { font-size: 12pt; color: #888; font-style: italic; }
.cover-date { font-size: 11pt; color: #444; margin-top: 12px; }
.cover-meta { font-size: 9pt; color: #888; line-height: 1.8; margin-top: 36px; }
.cover-logo-link { display: inline-block; margin-bottom: 20px; text-decoration: none; }
.cover-logo { height: 27px; display: block; }

/* TOC */
.toc { max-width: 580px; margin: 0 auto; padding: 72px 0; page-break-after: always; }
.toc-title { font-size: 11pt; font-weight: 700; letter-spacing: .15em;
             text-transform: uppercase; color: #111;
             margin-bottom: 20px; padding-bottom: 6px; border-bottom: 1px solid #333; }
.toc ul { list-style: none; }
.toc li { font-size: 11pt; line-height: 2; border-bottom: 1px dotted #ccc; }
.toc li a { color: #111; text-decoration: none; }
.toc .toc-sub { padding-left: 18px; font-size: 10.5pt; color: #444; border-bottom: none; }

/* Doc body */
.doc-body { max-width: 580px; margin: 0 auto; padding: 0 0 72px; }
blockquote { font-size: 10pt; color: #444; border-left: 2px solid #ccc;
             padding: 6px 14px; margin: 0 0 20px; font-style: italic; }
h1 { font-size: 18pt; font-weight: 700; color: #111; margin: 0 0 20px; text-align: center; }
h2 { font-size: 12pt; font-weight: 700; color: #111; margin: 28px 0 10px;
     padding-top: 16px; border-top: .5px solid #bbb;
     text-transform: uppercase; letter-spacing: .03em; }
h3 { font-size: 11pt; font-weight: 700; color: #111; margin: 20px 0 8px; font-style: italic; }
p { margin: 0 0 8px; text-align: justify; hyphens: auto; orphans: 3; widows: 3; }

/* Clauses & lists (mainly contracts) */
.clause { margin: 0 0 8px; text-align: justify; }
.clause-num { font-weight: 700; color: #111; margin-right: 2px; }
.list-item { margin: 0 0 3px; padding-left: 24px; text-indent: -24px; }
.list-num { font-weight: 700; display: inline-block; width: 20px;
            text-align: right; margin-right: 4px; }

/* Utility */
.bold-subheader { font-size: 11pt; font-weight: 700; color: #111;
                  margin: 16px 0 6px; font-style: italic; }
.placeholder { background: #fffbe6; padding: 0 3px; border: 1px solid #e6d9a0;
               border-radius: 1px; font-size: 10pt; color: #7a6a1e; }
strong { font-weight: 700; }
hr { border: none; border-top: .5px solid #bbb; margin: 24px 0; }

/* Tables */
table { width: 100%; border-collapse: collapse; margin: 12px 0; font-size: 10.5pt; }
th { font-size: 10pt; font-weight: 700; text-align: left; padding: 6px 8px;
     border-bottom: 1.5px solid #333; color: #111; }
td { padding: 5px 8px; border-bottom: .5px solid #ddd; vertical-align: top; color: #444; }
.right { text-align: right; }

/* Signature (contracts only) */
.signature-page { page-break-before: always; padding-top: 48px; }
.sig-preamble { font-size: 11pt; color: #444; margin-bottom: 48px;
                font-style: italic; text-align: center; }
.sig-blocks { display: flex; flex-direction: column; gap: 56px; }
.sig-role { font-size: 9pt; font-weight: 700; letter-spacing: .12em;
            text-transform: uppercase; color: #888; margin-bottom: 2px; }
.sig-entity { font-size: 12pt; font-weight: 700; color: #111; margin-bottom: 24px; }
.sig-field { display: flex; align-items: baseline; gap: 8px; margin-bottom: 18px; }
.sig-label { font-size: 11pt; color: #111; flex-shrink: 0; width: 48px; }
.sig-line { flex: 1; border-bottom: .5px solid #333; min-height: 20px;
            display: flex; align-items: flex-end; padding: 0 4px 1px; }

/* Footer (reports only — DO NOT include in contracts) */
.doc-footer { margin-top: 40px; padding-top: 16px; border-top: .5px solid #bbb;
              text-align: center; font-size: 9pt; color: #666; page-break-inside: avoid; }
.doc-footer .footer-note { margin-bottom: 16px; }
.site-footer { display: flex; align-items: center; justify-content: center;
               gap: 10px; margin-top: 12px; font-size: 8pt;
               font-family: -apple-system, BlinkMacSystemFont, 'Helvetica Neue', system-ui, sans-serif; }
.site-footer a { color: inherit; text-decoration: none; }
.site-footer a:hover { color: #111; }
.site-footer svg { display: inline-block; vertical-align: middle; }

/* Screen — add horizontal padding on screen so the body and footer don't hug the viewport edge on small screens */
@media screen {
  .doc-body { padding: 30px 24px 60px; }
  .doc-footer { max-width: 580px; margin: 40px auto 0; padding: 16px 24px 40px; }
}

/* Print */
@media print {
  html { font-size: 11.5pt; }
  .cover { min-height: auto; padding: 140px 72px; }
  .toc, .doc-body { max-width: none; }
  h2, h3 { page-break-after: avoid; }
  p { orphans: 3; widows: 3; }
  table { page-break-inside: avoid; }
  .signature-page { page-break-before: always; }
  a { color: #111; text-decoration: none; }
  @page { size: letter; margin: 1in; }
}
```

---

## Generation Workflow

1. **Identify the scenario.** A (contract), B (named-client report), or C (general report). If the user has not said, ask once before generating.
2. **Start from the baseline.** Copy the entire `<style>` block from Complete Style Baseline as-is. Do not recolor, resize, rewiden, or substitute fonts.
3. **Trim for the scenario:**
   - Contract → keep signature rules (`.signature-page`, `.sig-*`). **Remove** `.cover-logo-link`, `.cover-logo`, `.doc-footer`, `.site-footer`, and all related HTML.
   - Named-client report / general report → remove `.signature-page` and `.sig-*`. **Keep** `.cover-logo-link`, `.cover-logo`, `.doc-footer`, and `.site-footer`. Logo and footer are required, not optional.
4. **Tailor the cover.** Follow the exact cover fragments defined in Scenarios A / B / C. For B and C, paste the Standard Inline Snippet from the Logo section directly above the `cover-label`.
5. **Insert the TOC.** For contracts: always. For reports: include whenever the document has four or more `h2` sections. Use the markup from the **Table of Contents** section; number entries manually (`1. … / 1.1 … / 2. …`) and anchor each entry to its `h2`.
6. **Wrap placeholders.** Every `{{…}}` field goes inside `<span class="placeholder">…</span>`.
7. **Do not inject business content.** Ship the scaffold. Clauses, pricing, analysis, and client-specific data remain the author's responsibility.
8. **Language policy — match the user's language.**
   - Generate the document in the language the user writes in, or the language of the source material they supply. Do **not** default to English.
   - Translate every illustrative string in this skill — cover labels, confidentiality tags, TOC title, binding-language declarations, footer disclaimers — into that same language.
   - Keep canonical English only for (a) proper nouns (entity names, trademarks, place names) and (b) widely understood technical abbreviations (MSA, SOW, NDA, MOU, SaaS, USD, KPI, ROI, GAAP, IP).
   - Never mix languages in body prose. Choose one primary language per document and stay consistent.

---

## Guardrails

Hard red lines only. Full rules live in their dedicated sections.

- **Contracts end at the signature page.** No logo, no branded footer, no UTM, no tracking pixels or scripts. Ever.
- **Reports (B / C) must carry both** the cover logo (linked to lorhard.com) and the site-style footer. See **Logo** and Scenario B / C for exact markup.
- **`#be9c72` is the only chromatic element.** Never substitute.
- **`.doc-body` never exceeds 580px.** Never widen.
- **Body type is always serif.** `.site-footer` is the sole deliberate exception.
- **Pixels, remote JavaScript, and runtime requests are prohibited** regardless of scenario. UTM parameters on static links are the only tracking allowed, and only in reports.
