### Hi, I'm Waterdolphin 👋

I build **small, local-first open-source tools**: each one does a single job on your own machine, with no uploads, no telemetry, and no required LLM API key. **11 of my 14 tools ship an MCP server** for Claude Code, Cursor, Codex, and Gemini CLI.

Every tool here started as a bad night: a Shopify export that ate a ZIP code's leading zero, an AI agent one command away from `rm -rf`, a game-jam sprite sheet at 2 a.m.

[![Waterdolphin: 14 local-first open-source tools](https://waterdolphinkiller.github.io/og-image.png)](https://waterdolphinkiller.github.io/)

| Tool | What it does | MCP | Try it |
| :--- | :--- | :-: | :-: |
| ⭐ [**slimepulse**](https://github.com/waterdolphinkiller/slimepulse) | **Flagship (~2 MB):** Catch AI coding agents lying in real time with a 4-Color Truth Core, 10-check lie detector & `rm -rf` guard. | ✓ | [Demo](https://waterdolphinkiller.github.io/slimepulse/) |
| [**ai-context-workbench**](https://github.com/waterdolphinkiller/ai-context-workbench) | Turn PDFs, emails, CSVs, and GitHub repos into clean, cited context for any AI. | ✓ | [Demo](https://waterdolphinkiller.github.io/ai-context-workbench/) |
| [**blendgate**](https://github.com/waterdolphinkiller/blendgate) | Catch broken 3D assets before they reach Unreal, Unity, or Godot. | ✓ | [Demo](https://waterdolphinkiller.github.io/blendgate/) |
| [**briefgate**](https://github.com/waterdolphinkiller/briefgate) | Check ad creative against CTV, Reels, and TikTok specs before delivery. | ✓ | [Demo](https://waterdolphinkiller.github.io/briefgate/) |
| [**canarycat**](https://github.com/waterdolphinkiller/canarycat) | Firewall any MCP server and stop prompt injection in under 5 ms. | ✓ | [Demo](https://waterdolphinkiller.github.io/canarycat/) |
| [**csv-rescue**](https://github.com/waterdolphinkiller/csv-rescue) | Fix broken CSV and Excel files without uploading customer data. | ✓ | [Demo](https://waterdolphinkiller.github.io/csv-rescue/) |
| [**data-workbench**](https://github.com/waterdolphinkiller/data-workbench) | Clean, diff, and query messy CSV, Excel, and JSON locally. | ✓ | [Demo](https://waterdolphinkiller.github.io/data-workbench/) |
| [**ideastress**](https://github.com/waterdolphinkiller/ideastress) | Stress-test a startup idea's numbers before you spend on it. | ✓ | [Demo](https://waterdolphinkiller.github.io/ideastress/) |
| [**livechatlens**](https://github.com/waterdolphinkiller/livechatlens) | Spot hidden AI bots in support chats and save chargeback evidence. |  | [Demo](https://livechatlens.pages.dev/) |
| [**pawtest**](https://github.com/waterdolphinkiller/pawtest) | Score any page for human UX and AI-agent readiness, free in CI. | ✓ | [Demo](https://waterdolphinkiller.github.io/pawtest/) |
| [**shelfsignal**](https://github.com/waterdolphinkiller/shelfsignal) | Watch competitor prices and defend your margins, self-hosted. | ✓ | [Demo](https://waterdolphinkiller.github.io/shelfsignal/) |
| [**slop-inspector**](https://github.com/waterdolphinkiller/slop-inspector) | Find invisible Unicode and ChatGPT leaks in your content. |  | [Demo](https://waterdolphinkiller.github.io/slop-inspector/) |
| [**spritevault**](https://github.com/waterdolphinkiller/spritevault) | Slice any sprite sheet into clean transparent PNGs in your browser. |  | [Demo](https://waterdolphinkiller.github.io/spritevault/) |
| [**sprite-terrain**](https://github.com/waterdolphinkiller/sprite-terrain) | Generate 47-tile autotile terrain for Godot, Tiled, LDtk, and Unity. | ✓ | [Demo](https://waterdolphinkiller.github.io/sprite-terrain/) |

### Agent Skills · 5-Step SEO & AI GEO Suite (`$0` API Key)

Zero-dependency Python 3.8+ **Agent Skills** for Claude Code, Cursor, Codex, Gemini CLI, Windsurf, and Antigravity — covering the full static-site & vibe-coding indexing lifecycle via [**seo-geo-skills**](https://github.com/waterdolphinkiller/seo-geo-skills):

```bash
npx skills add waterdolphinkiller/seo-geo-skills --all -g
```

<details>
<summary>Or install via Claude Code Plugin Marketplace</summary>

```text
/plugin marketplace add waterdolphinkiller/seo-geo-skills
/plugin install seo-geo-suite@waterdolphinkiller-seo-geo
```

</details>

| Step | Skill / Repo | What it does | Workbench |
| :-: | :--- | :--- | :-: |
| 01 | [**vibe-coding-seo-skill**](https://github.com/waterdolphinkiller/vibe-coding-seo-skill) | Audit & auto-fix 18 SPA/routing SEO traps in Lovable, Bolt.new, v0, Cursor & Vite apps. | [X-Ray Tool](https://waterdolphinkiller.github.io/vibe-coding-seo-skill/) |
| 02 | [**github-pages-seo-skill**](https://github.com/waterdolphinkiller/github-pages-seo-skill) | Zero-argument 20-point GitHub Pages audit & `--fix` for `.nojekyll`, sitemaps & `/repo/` subpaths. | [CLI Builder](https://waterdolphinkiller.github.io/github-pages-seo-skill/) |
| 03 | [**json-ld-schema-skill**](https://github.com/waterdolphinkiller/json-ld-schema-skill) | Closed `@graph` JSON-LD generator (`CanonLD v4.1`), canonical integrity checker & 2026 `robots.txt`. | [CanonLD](https://waterdolphinkiller.github.io/json-ld-schema-skill/) |
| 04 | [**llms-txt-geo-skill**](https://github.com/waterdolphinkiller/llms-txt-geo-skill) | Zero-API-key `llms.txt` v2.1 generator, `.md` companions & 17-check AI crawler GEO auditor. | [GEO Studio](https://waterdolphinkiller.github.io/llms-txt-geo-skill/) |
| 05 | [**gsc-indexing-fix-skill**](https://github.com/waterdolphinkiller/gsc-indexing-fix-skill) | Zero-OAuth GSC forensics (`Table.csv` triage, Byte-0 BOM) + [GitHub Marketplace Action](https://github.com/marketplace/actions/gsc-indexing-fix-gate) (`@v2`). | [GSC Doctor](https://waterdolphinkiller.github.io/gsc-indexing-fix-skill/) |

**Browse them all:** [waterdolphinkiller.github.io](https://waterdolphinkiller.github.io/) · Free under MIT or Apache-2.0. If one saved you a bad night, a ⭐ helps other people find it.
