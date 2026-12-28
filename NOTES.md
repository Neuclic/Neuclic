# Notes: Sources, Metrics, and Caveats

## Sources
- `sources/BRIEF.md` — Positioning, curation rules, stack list, verified `Lee-xeo/Claude-Cage` merged PRs, technical focus areas, and visual design requirements.
- `sources/magpie-usage-all-aggregates.txt` — Read-only local output of `magpie usage all` captured on this Mac on `2026-12-27`.
- `sources/previous-github-profile-README.md` & `sources/previous-github-bio.txt` — Prior drafts consulted strictly as fact references, not copied in layout or curation.

## AI Usage Numbers (`assets/ai-usage.svg`)
- **Scope:** `Magpie · this Mac · all time` (snapshot `2026-12-27`). Represents activity logged on this Mac only, not all devices or lifetime usage across machines.
- **Measurement source:** As reported by Magpie (`not through magpie · the agents' own requests, read from their session files`), totals come from local agent session files rather than traffic proxied through Magpie.
- **Headline total (`386M` tokens across `132,285` calls):**
  - Breakdown: `316M` input + `71M` output. (`316M + 71M = 387M` vs. `386M` headline solely because Magpie rounds each component independently to whole millions; summing per-agent tokens yields `386.405M`.)
- **Prompt cache (`21.37B` read, `201M` write) & reasoning (`8.7M`):** Shown separately from the `386M` headline so cached context tokens are never conflated with primary input/output volume.
- **Agent breakdown (`%` of `386M`):**
  - `Codex`: `34%` · `130M` · `61,049` calls
  - `OpenCode`: `22%` · `85M` · `23,658` calls
  - `Antigravity CLI`: `18%` · `70M` · `5,933` calls
  - `Grok Build`: `9%` · `34M` · `275` calls
  - `Claude Desktop`: `5%` · `21M` · `29,683` calls
  - `Kimi Code`: `5%` · `20M` · `5,582` calls
  - `WorkBuddy`: `4%` · `16M` · `3,151` calls
  - `Others`: `~3%` (`2.7%` exact) · `10.4M` · `2,954` calls — aggregates `DeepSeek Harness` (`5.7M`, `1,457` calls), `Devin` (`4.7M`, `1,406` calls), `ZCode` (`5.0K`, `2` calls), `Qoder` (`0`, `81` calls), and `Claude Code` (`0`, `8` calls).
  - Total calls check: `61,049 + 23,658 + 5,933 + 275 + 29,683 + 5,582 + 3,151 + 2,954 = 132,285`.
- **Omitted dollar estimate:** Magpie's raw output lists `≈$5,774+` with `51,475` unpriced calls (`~39%` of calls). Because active plans are flat-rate subscriptions and many calls lack pricing, dollar cost is intentionally omitted from `assets/ai-usage.svg` and `README.md`.
- **Active subscriptions:** `Grok Ultra`, `Codex 20x`, `Claude`, and `Gemini × 2` are user-stated plans and are visually separated from Magpie's measured totals.

## Curation & Caveats
- **Open source:** Only `Lee-xeo/Claude-Cage` (collaborator with `write` access, 17 merged PRs) is featured, highlighting 5 representative PRs (`#1645`, `#1641`, `#1639`, `#1638`, `#1625`). Dropped `yetone/magpie` issue `#8506`, `open-offerflow`, `tft`, `itsaplan` fork PRs, and course/toy repositories.
- **Stack & writing style:** Kept concise and plain (`Go`, `TypeScript`, `Python`, `Docker`, `MCP`, `RAG`), avoiding framework and process buzzwords in favor of everyday engineering language.
- **Focus areas:** Describes high-level technical directions only—reliable AI coding and agent systems, connecting models to tools and sandboxes, browser-based workspaces, and practical engineering workflows—without naming employers, internships, or internal company projects.
- **Website status:** As of `2026-12-27`, `https://neuclic.github.io/personal-llm-wiki/` returned HTTP 200 while `https://neuclic.github.io/` returned HTTP 404. Both links are included, with the root portfolio marked honestly as in progress and no nonexistent posts claimed.
- **SVG light/dark compatibility:** Both `assets/vinyl-stack.svg` and `assets/ai-usage.svg` are self-contained (inline vector shapes and system font stacks only; no external fonts, scripts, or image hosts) with an opaque obsidian card surface and hairline border designed to render cleanly on both GitHub light (`#ffffff`) and dark (`#0d1117`) themes, avoiding duplicate dark-variant files.
- **Privacy & publishing:** No employer names, internal project details, emails, credentials, account names, session IDs, or API keys are included. Nothing was pushed, published, or changed on GitHub.
