---
name: nepal-gov-website
description: Design system and content rules for Government of Nepal websites (gov.np), covering colours, Mukta typography, header, navigation, footer, notices, required content, Nepali/English language, Bikram Sambat dates and accessibility. Use when building, redesigning, reviewing or writing content for a website or portal of a Nepali ministry, department, commission, regulator, province, district office or local level (पालिका), or when asked for a Nepal government look, नेपाल सरकारको वेबसाइट or सरकारी वेबसाइट.
---

# Nepal government website

Build sites that a citizen recognises as an official Nepal government site and can use on a cheap phone with a weak connection. The rules come from the 2078 BS government website directive and from measuring 365 live government sites.

## Start here

1. Identify the tier. **Federal/provincial** (ministry, department, commission, province) is the default. **Local level** (महानगरपालिका, नगरपालिका, गाउँपालिका) uses `data-tier="local"` on `<html>`.
2. Copy `assets/gov.css` and `assets/template.html` as the starting point. In an existing codebase, port the tokens and component rules into its own system instead.
3. Read `references/content.md` before planning pages, navigation or copy.
4. Read `references/evidence.md` only when someone asks why a value was chosen, or when a choice is disputed.
5. Run the checklist at the end of this file.

If the office is a real one, tell the user that the directive requires the Department of Information Technology (DoIT) template, coordination with DoIT before building, and hosting in the Government Integrated Data Center. This kit matches that look; it does not replace that process.

## Settling a conflict

Apply the first rule that decides it:

1. The law or directive.
2. Accessibility (WCAG 2.2 AA), even against the majority habit.
3. The most common value among sites of the same tier.
4. If still tied, the value in the shared government template (GIWMS).
5. If still tied, the simpler and lighter option.

An office's own approved brand rules override 3 to 5, never 1 or 2.

## Colour

| Token | Value | Use |
|---|---|---|
| `--gov-blue` | `#2460B9` | Header band, footer, links, section titles, primary button |
| `--gov-blue-dark` | `#264F8B` | Main colour for local levels; darker identity block for federal |
| `--gov-blue-deep` | `#022B69` | Button hover, focus ring |
| `--gov-crimson` | `#CC1424` | Accent only: title underline, link hover, errors |
| `--gov-alert` | `#DC3545` | Label of an urgent notice, white text |
| `--gov-tint` | `#F4F8FF` | Alternate section background, notice bar |
| `--gov-tint-2` | `#EAF1FF` | Table heads, contact cards, icon discs |
| `--gov-text` / `--gov-muted` | `#000000` / `#646464` | Text / dates and metadata |
| `--gov-line` / `--gov-control` | `#DDDDDD` / `#767676` | Decorative borders / input borders |

- Blue leads, white carries the content, crimson stays small. No other brand hues, gradients or glows.
- Never put crimson on blue: the contrast is 1.07:1.
- `#4F7EC7` exists in the government template but gives 4.08:1 on white. Do not use it for text.
- Do not use colour as the only signal.

## Type

- **Mukta** for Nepali and English, weights 400, 500, 600, 700. Self-host it as WOFF2 (Open Font License).
- Real Unicode Devanagari only. Never Preeti, Kantipur or other legacy-encoded fonts, and never text inside images.
- Body 16px, line height 1.5. Never go below 1.5 for Devanagari, whose vowel signs clip.
- Navigation 16px/500. Section title 20px/700 (local level 25px). Card title 18px/600. Page title 32px/700. Metadata 14px.
- No letter-spacing on Devanagari: it breaks the headline (शिरोरेखा). No italics or all caps.

## Layout and components

- Container 1280px with 20px side padding (16px on phones). Grid gap 20 to 30px.
- Radius: cards 10px; images and buttons 5px (6px local); search field is a pill. Flat surfaces, thin borders, shadow only on dropdowns.
- Test at 320, 390, 768, 992 and 1366px.

**Page order:** header, notice bar, services, news and notices, responsible officials, publications or gallery, footer. Services come before photos of officials.

**Header**
- Identity: emblem at left (about 86px wide), then three lines: `नेपाल सरकार`, office name (largest), address. Provinces and local levels show their own government's name.
- Tools: a slim pale bar (`.topbar`) above the identity band. Bikram Sambat date at left; low-bandwidth link, language switch and text size at right.
- Text size: `A−`, `A`, `A+` as plain letters growing in size with thin dividers, no boxes, alone at the top right. Each has a 44px tap area sized in px, so it stays in place while the page text grows. Announce the new size and mark the button unavailable at the limit.
- Federal: blue identity band, white navigation bar with black text. Local: white identity band with the office name in blue, dark blue navigation bar with white text.
- Navigation: 7 items or fewer, one dropdown level, opened by click and keyboard. Search is always visible.

**Notice bar:** one static, most important notice and a link to all notices. The template's moving tickers are common, but do not copy them: moving text is hard to read and fails WCAG unless it can be paused.

**Section title:** bold blue text with a 100px by 2px crimson rule under it. This is the most recognisable detail of the style.

**Services:** tiles (`.tile`), never a list of underlined links, which looks like a sitemap and gives no order of importance.
- The whole tile is one link: line icon in a pale blue disc, bold black title, one short grey line saying who it is for, arrow at the end.
- Put the two or three most used services first in solid blue tiles (`.tiles.main`), chosen from the office's usage data when it exists. The rest are white. Avoid leaving one tile alone on a desktop row.
- Use a different, meaningful icon for each service, hidden from screen readers. Low-bandwidth mode drops the icons and keeps the tiles.

**What to have ready:** put it before the steps, and split it by who is applying (`.ready`). Never list one group's items and leave the others in a closing sentence.
- Main group: `.needs` list with an icon, a bold name and one short detail (required, size limit, why it is needed). No ticks, which look like finished items, and no border or arrow, because these are not links.
- Other groups: one tile each, naming their key documents and opening their own form. Leave this column out if everyone needs the same things.
- Take requirements only from the office's own forms or rules. Use a `[placeholder]` for anything unconfirmed.

**Steps:** for a process ("how to apply"), use a numbered list (`<ol class="steps" role="list">`): solid blue discs joined by a thin line.
- Add `.across` for three or four short steps on the homepage; it runs left to right on wide screens and down the page on phones. Use the plain version beside a form or for longer steps.
- Each step is a short action, with one line of detail if needed. No border, arrow or hover, so steps never look like clickable tiles.
- Numbers follow the page language: १ २ ३ in Nepali, 1 2 3 in English.

**Links:** underline links inside sentences and stand-alone text links. Tiles, buttons, navigation, header tools and footer lists have no underline until hover.

**Lists of notices:** title, BS date, file type and size, blue bar at the start edge. Newest first, filterable by type and year on the listing page.

**Hero:** optional. Prefer one still image with real text beside it. If a slider is required: no autoplay, labelled buttons, 5 slides at most, text outside the image.

**Officials:** photo, name, post, phone, email for the office head, spokesperson (प्रवक्ता), information officer (सूचना अधिकारी) and grievance officer.

**Footer:** blue with white text: address, phone and email, office hours (winter and summer), important links including हेलो सरकार, social links, privacy, accessibility, last updated date.

**No popups on load.** Put the notice in the notice bar.

## Language and dates

- Nepali is the default; English at a parallel URL such as `/en/`, linking to the same page and not to the homepage.
- `<html lang="ne">` on Nepali pages, `lang="en"` on English ones. `np` is a country code, not a language, so it is wrong here.
- Show Devanagari digits and Bikram Sambat dates in Nepali: `२०८३ पुस १६, बिहीबार`. Put the Gregorian date in `<time datetime>`. English pages show AD, with BS where it has legal meaning.
- Convert BS dates with a maintained library or official calendar table. Month lengths vary each year, so never calculate them by formula or guess.
- Phone numbers use `tel:` links with ASCII digits.

## Honesty and trust

- Use the national emblem and "नेपाल सरकार" only for a real government office or a clearly labelled prototype. Take the emblem from the office's official file; do not redraw, recolour or generate it.
- A community or private project must say plainly that it is not a government site and must not use the emblem.
- Never invent officials, phone numbers, notices, laws, fees or statistics. Leave a visible `[placeholder]` and list what the office has to supply.
- Use the office's `.gov.np` domain and email addresses.

## Checklist

- [ ] Every required item in `references/content.md` has a page and an owner.
- [ ] Any content is reachable in 3 clicks or fewer.
- [ ] The two or three main tasks stand out on the homepage, and services are tiles, not a list of underlined links.
- [ ] `lang` is correct, there is exactly one `h1`, and landmarks and a skip link are present.
- [ ] Text contrast is at least 4.5:1; control borders and focus rings at least 3:1.
- [ ] Everything works by keyboard and at 200% zoom; no sideways scroll at 320px.
- [ ] Images have useful `alt`; scanned PDFs also have an HTML or text version.
- [ ] Text size control and low-bandwidth mode work. Low-bandwidth mode is rendered on the server, without images or web fonts.
- [ ] The homepage works without JavaScript and weighs under 1 MB.
- [ ] HTTPS is on, pages print cleanly, and each page shows its last updated date.
- [ ] No `[placeholder]` is left in production.
