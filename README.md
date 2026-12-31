# Nepal government website skill

An agent skill that teaches AI coding agents how a Government of Nepal website should look, read and work. It is based on the 2078 BS website directive and on measurements of 365 live government sites.

This is an independent project, not an official government standard.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills), from the project where you want to use it:

```sh
npx skills add /path/to/nepali-government-website-skills
```

Once this repository is on GitHub, `npx skills add <owner>/<repo>` works too. Add `-g` to install for all projects, or `-a '*'` for every supported agent.

By hand: copy `skills/nepal-gov-website` into your agent's skills folder. For an agent without skill support, tell it to read `skills/nepal-gov-website/SKILL.md`.

## Contents

| File | Purpose |
|---|---|
| `SKILL.md` | Colours, type, components, language, checklist |
| `assets/gov.css` | Design tokens and components |
| `assets/template.html` | Homepage starter; open it in a browser |
| `references/content.md` | Required pages, update deadlines, navigation, writing |
| `references/evidence.md` | Measurements, tie decisions and known limits |

Then ask, for example: "Build a homepage for a ward office" or "Review this ministry site against the Nepal government skill".
