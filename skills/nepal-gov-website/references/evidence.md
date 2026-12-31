# Evidence

Measured on 31 December 2026 from the site list at <https://govtechnepal.com/ne/websites>.

## Method and coverage

Each homepage was opened in headless Chromium at 1366px, then resized to 390px. Computed styles, visible text and markup were recorded. All 316 non-local sites in the list were attempted, plus every sixth of the 753 local levels. Failed sites were retried once.

| Tier | Attempted | Measured |
|---|---|---|
| Federal | 25 | 25 |
| Commissions | 18 | 18 |
| Authorities | 23 | 21 |
| Departments and offices | 170 | 131 |
| Provinces | 80 | 64 |
| Local levels | 126 | 106 |
| **Total** | **442** | **365 (83%)** |

The other 77 mostly timed out or refused the connection. Only homepages were measured in bulk; inner pages were only spot-checked.

78% of measured sites run on GIWMS, the shared government website system, so the consensus is largely its template. The last column below shows 76 non-local sites that do not use it.

## What the sites agree on

| Property | Consensus | All 365 | Without GIWMS (76) |
|---|---|---|---|
| Main hue | Blue | 98% | 90% |
| Main colour | `#2460B9` | 52% (local levels: `#264F8B`, 99%) | 13%, still the most common |
| Main font | Mukta | 83% | 23%, still the most common |
| Body size | 16px | 94% | |
| Body text colour | `#000000` | 81% | |
| Navigation weight | 500 | 80% | 400 is more common |
| Section title | 20px (local 25px), weight 700 | 51%, 85% | |
| Container | 1280px | 51% | 1366px, 1140px |
| Language switch | Present | 95% | 76% |
| Search | Present | 93% | 68% |

Percentages for a property count only sites where it could be read.

## How ties and splits were settled

| Question | Seen | Decision |
|---|---|---|
| Two blues | `#2460B9` federal, `#264F8B` local | Tier decides |
| Navigation bar | White on federal template, dark blue on local template | Tier decides |
| Container | 1280px, or full width on local levels | 1280px: majority, and shorter lines |
| Footer | All blue (federal); white then blue (local) | Blue: majority, simpler |
| Title size | 20px federal, 25px local | Tier decides |
| Page title | No clear majority | 32px, most common outside GIWMS |

## Where this skill departs from common practice

| Common on live sites | Rule here | Why |
|---|---|---|
| 59% declare `lang="en"`, though 86% are mostly Nepali text; 3% use `np` | `lang="ne"` | Screen readers pick the wrong voice |
| 72% have no visible `h1` on the homepage | One `h1` | Page structure for assistive technology |
| 20% of images have no `alt` text | Useful `alt`, or empty when decorative | Accessibility |
| Moving notices and sliders | Static notice, no autoplay | WCAG 2.2.2, slow devices |
| 17% mention a last updated date | Always show it | Required by the directive |
| Citizen charter named on 18% of homepages | Link it from the homepage | Required content, hard to find |
| `#4F7EC7` token | Not for text | 4.08:1 on white |

## Token source

Colours come from the public stylesheet that GIWMS serves to live sites: <https://giwmscdnone.gov.np/static/assets/css/style.css>. The crimson title rule is in `/static/grapejs/css/title-6-1.css` on the same host. No published colour or type specification was found, so these values are observed practice and not an official standard. `--gov-line` and `--gov-control` are simplified for this kit.

## Contrast on white

`#2460B9` 6.09, `#264F8B` 8.16, `#022B69` 13.53, `#CC1424` 5.69, `#DC3545` 4.53, `#646464` 5.92, `#767676` 4.54. On `#F4F8FF`: `#2460B9` 5.72, `#CC1424` 5.34, `#646464` 5.56.
