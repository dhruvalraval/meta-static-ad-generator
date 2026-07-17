# meta-static-ad-generator

A Claude Skill that turns a single product URL into a full set of on-brand, ready-to-test Meta (Facebook/Instagram) static ad creatives — no manual briefing, no stock photography, no guessing at your brand's colors or fonts.

Give it a product link. It scrapes the real brand identity from the store, imports the actual product photo as a reference, picks the right ad format from a library of 14 proven Meta ad archetypes, writes on-brand copy, and generates the finished ad images.

---

## What it does

1. **Scrapes brand intelligence** from the store's homepage and product page — colors, fonts, logo, visual register (editorial, clinical, gritty, playful, etc.), and copy voice
2. **Imports the real product image** as a generation reference, so packaging, labels, and shape stay accurate instead of being reinvented by the image model
3. **Selects an ad archetype** from a 14-format library (stats-led proof ads, before/afters, white-space minimalism, lifestyle flat lays, comparison tables, and more) based on the brand's register and the ad's objective
4. **Writes ad copy** that passes an 8-point quality checklist — banned AI writing patterns, mobile readability, hook quality, voice consistency, fact verification, and more
5. **Generates the images** via Higgsfield using GPT-Image-2 or Nano Banana 2, in your choice of aspect ratio
6. **Displays the finished ad set** with a creative rationale for each ad

---

## Prerequisites

This skill depends on two MCP connectors. It will not run without them.

| Requirement | Why |
|---|---|
| **Claude Pro or Max** with **Code execution and file creation** enabled | Skills require this capability to run |
| **Firecrawl MCP** connected | Used to scrape the brand's homepage and product page |
| **Higgsfield MCP** connected | Used to generate the ad images |

If you don't already have these connected in Claude, go to **Settings → Connectors** and add Firecrawl and Higgsfield before installing this skill. Without them, the skill will load but won't be able to complete a generation.

---

## Installation

### Option 1 — via skills.sh
```bash
npx skills add YOUR_GITHUB_HANDLE/meta-static-ad-generator
```

### Option 2 — manual upload to claude.ai
1. Download this repo as a ZIP (**Code → Download ZIP**), or clone it and re-zip the `meta-static-ad-generator/` folder — the ZIP must contain the folder with `SKILL.md` inside it, not just the loose files
2. In Claude, go to **Settings → Capabilities** and turn on **Code execution and file creation**
3. Go to **Customize → Skills → + → Upload a skill**
4. Select the ZIP file
5. Toggle the skill on

---

## Usage

Once installed and your connectors are active, just paste a product URL in chat:

> "Make some Meta ads for this product: https://example.com/products/your-product"

Claude will ask how many ads to generate, which image model to use (GPT-Image-2 or Nano Banana 2), and what aspect ratio — then run the full pipeline automatically.

---

## The archetype library

The skill draws from 14 named ad formats derived from real high-performing DTC Meta ads, covering:

- Split composition (bold color + product + hook)
- Full-bleed ingredient/texture backgrounds
- White space + bold copy
- Dark gradient + feature callouts
- Promotional/sale layouts
- Stats ladder (clinical proof)
- VS comparison tables
- Native/editorial disguise (including UGC screenshot style)
- Annotated ingredient callouts
- Before/after transformations
- Social proof comment constellations
- Lifestyle full-bleed with text overlay
- Copy-dominant text ads
- Product grid/range displays

Full specs, composition rules, and prompt templates for each live in `references/ad-archetypes.md`.

---

## Notes on accuracy

The skill enforces one hard rule: **never describe a product's physical form factor in the image prompt when a reference image is provided.** Words like "bottle," "tube," or "compact" conflict with the reference image and cause the model to invent an incorrect shape. Product identity comes from the reference image only — prompts describe register, lighting, and environment, never packaging geometry.

---

## License

MIT — use it, fork it, adapt it for your own brand or agency.

## Author

Built by [Dhruval] / TRIIIYE — an AI creative agency for DTC and ecommerce brands.