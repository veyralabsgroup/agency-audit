# @veyralabs/agency-audit

Website audit and pitch proposal generator for marketing agencies. Claude Code skill.

Pass a URL. Get a pitch-ready audit report with problems, competitor comparison, quick wins, and recommended services - in minutes.

## Install

```bash
npx @veyralabs/skills install agency-audit
```

## Usage

```
/agency-audit https://empresa.com
/agency-audit https://empresa.com - somos agencia de SEO y Ads
```

## What it produces

- Critical issues found on the site (with evidence, not opinions)
- Competitor comparison table
- Quick wins (fixes under 1 day)
- Recommended services mapped to the problems found
- Proposal draft ready to customize and send

## Phases

1. Web Inspection - SEO, tech stack, copy, CTAs, trust signals, performance hints
2. Competitor Comparison - find 3-5 competitors, compare positioning
3. Problem Map - ranked by severity and impact
4. Opportunity Map - problems mapped to agency services
5. Proposal Draft - pitch-ready document

## What it needs

- Python 3.8+
- `scrapling`, `requests`, `ddgs` (auto-installed)

No API keys required.

## Part of VeyraSkills

github.com/veyralabsgroup/veyraskills
