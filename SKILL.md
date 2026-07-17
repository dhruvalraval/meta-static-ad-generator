---
name: meta-static-ad-generator
description: Generate static Meta ads (Facebook/Instagram) using Higgsfield image generation, powered by Firecrawl brand intelligence scraped from a real ecommerce store. Use this skill whenever the user wants to create Meta ads, Facebook ads, Instagram ads, static ad creatives, product ads, or DTC brand ads — even if they don't say "Meta" explicitly. Also trigger when the user mentions Higgsfield + ads, wants to generate ad images from a product URL, or says things like "make ads for my store", "create ads from my website", "generate creatives", "build ad images", or "run this through Higgsfield". Always trigger this skill before attempting any manual ad generation workflow.
---

# Meta Static Ad Generator

Generates static Meta ad creatives by scraping a real ecommerce store for brand identity and visual language, then producing AI-generated product ads via Higgsfield using GPT-Image-2 (default) or Nano Banana 2.

---

## Step 1 — Collect Inputs

Ask the user for all required inputs before doing anything:

1. Product page URL (the specific product to feature in the ads)
2. Number of ads to generate
3. Preferred image generation model:
   - **GPT-Image-2** (recommended default) — photorealistic product fidelity, text rendering on-image, best for beauty/skincare/product-hero ads
   - **Nano Banana 2** — cinematic editorial aesthetic, stronger stylization; use when the product is secondary to a lifestyle or fashion scene, and only when the user explicitly requests it
4. Ad aspect ratio — let the user choose one or more:
   - `1:1` (Feed square)
   - `4:5` (Feed portrait — highest-performing on Meta; maps to `3:4` in Higgsfield)
   - `9:16` (Stories/Reels)
   - `16:9` (Landscape/Display)

Do not proceed until all four inputs are confirmed.

---

## Step 2 — Scrape Brand Intelligence via Firecrawl

Use the Firecrawl MCP to scrape **two pages**: the homepage and the product page. Run both scrapes.

### Homepage scrape
Request formats: `["markdown", "branding"]`

This extracts:
- `branding` → colors, fonts, typography, logo URL, color scheme (light/dark), brand personality traits
- `markdown` → copy tone, headline style, messaging patterns, and image URLs embedded in the page content

### Product page scrape
Request formats: `["markdown", "json"]` with jsonOptions prompt:
`"Extract: product name, product description, key features/benefits, price, shade/variant name if applicable, all product image URLs visible on the page, any lifestyle imagery shown with the product, texture and finish claims"`

This extracts:
- Product name, description, key claims, price
- All product image URLs — the primary product image will be imported to Higgsfield as the generation reference

---

## Step 3 — Build the Brand Intelligence Profile

After both scrapes complete, synthesize the following structured profile. This is the creative foundation for all prompts.

### 3A — Visual Identity
From `branding` output:
- Primary, secondary, and accent colors (hex values)
- Font families (primary, heading, body)
- Color scheme (light/dark)
- Border radius / UI energy (sharp/geometric vs soft/rounded)

### 3B — Visual Language Classification
Analyze the homepage images and product page imagery together. Classify the brand into one or more of these visual registers — be specific, do not default to "clean and minimal":

| Register | Signals to look for |
|---|---|
| **Editorial / High Fashion** | Strong shadows, desaturated or muted palette, model-centric, white space, serif typography |
| **Gritty / Raw** | Grain, noise, high contrast, rough textures, street-level staging, utilitarian copy |
| **Over-Saturated / Bold** | Punchy color, high chroma, neon or vibrant tones, youth-targeted energy |
| **Clinical / Aesthetician** | White or cream background, clean studio light, medical or skincare adjacent, precision |
| **3D / CGI** | Rendered product shots, floating objects, glass/metal materials, hyperreal lighting |
| **Dark Editorial** | Low-key lighting, luxury mood, shadows dominant, premium positioning |
| **Cartoonish / Illustrated** | Flat design, character IP, playful color, children's or lifestyle-fun brands |
| **Lifestyle / Warm** | Natural light, people-centric, soft tones, UGC-adjacent feel |
| **Minimalist / Product-Forward** | White or neutral background, product hero, no distractions |

### 3C — Copy Voice Profile
From homepage and product page markdown, extract:
- Tone: clinical, conversational, aspirational, bold, playful, technical
- Sentence structure: short punchy statements vs longer descriptive copy
- 3–5 example phrases or headline patterns from the actual site

### 3D — Product Asset Selection
From the product page image URLs, identify:
- The **primary product image** — a clean packshot or hero image of the product alone, with no models or people. This is the only image imported to Higgsfield as the generation reference.
- Any secondary campaign or lifestyle images — these are used only for visual language analysis (lighting style, color grading, staging cues). They are NOT imported to Higgsfield.
- Flag whether the primary product image is a white-background studio shot vs. contextual.

---

## Step 4 — Import Product Image to Higgsfield

Import only the **primary product image** (packshot/hero, no people) using `media_import_url`.

Do NOT import lifestyle images, model shots, or campaign imagery. Those inform the prompt direction only — they never go into `medias`.

Store the returned `media_id` — it is used as the sole reference image in every generation call.

---

## Step 5 — Select Archetype + Generate Ad Prompts

Before writing any prompt, read `references/ad-archetypes.md` in full. It contains 9 named archetypes derived from real high-performing Meta ads, each with a full composition spec, text placement zone, copy style, and a ready-to-use prompt template.

### Step 5A — Select the Archetype

Use the Archetype Decision Matrix from `references/ad-archetypes.md` to select the right archetype for each ad based on:
- The brand's visual register (from Step 3B)
- The ad objective: awareness, conversion, proof, or promotion
- The product type and category

Then state clearly which archetype you're using and why before writing the prompt. Example:
> "Ad 1: Using Archetype 3 (White Space + Bold Copy) — rhode's clinical-warm register and their strong product claim about 8-hour wear make this the right conversion format."

Generate different archetypes across the set of ads — never generate all ads using the same archetype. Variety in format creates a test-ready ad set.

### Step 5B — Write the Prompt

Use the prompt template from the selected archetype in `references/ad-archetypes.md` as the base. Fill in all bracketed fields with real values from the brand intelligence profile and product data.

### General Prompt Structure

```
[ARCHETYPE TEMPLATE] + [PRODUCT NAME — NO FORM FACTOR WORDS] + [BRAND COLORS] + [LIGHTING FROM VISUAL REGISTER] + [QA-APPROVED AD COPY] + [ASPECT RATIO FRAMING]
```

### Prompt Writing Rules

**Product form — critical rule:**
Never describe the product's physical shape, form factor, or packaging structure in words when a reference image is provided. Words like "compact", "tube", "bottle", "jar", "stick" will conflict with the reference image and cause the model to generate an incorrect product shape. Let the reference image define the form. Describe only the product by name and shade/variant.

**Visual language:**
- Anchor to the brand's actual visual register — never default to generic product-on-white unless that is genuinely the brand's aesthetic
- Use specific color descriptors or hex values from the branding data for backgrounds and environments
- Match lighting style to the visual register (editorial = directional shadow; clinical = diffused overhead; lifestyle = window/golden hour)
- Specify composition framing relative to the aspect ratio chosen

**Model-specific language:**
- GPT-Image-2: photorealistic, product-accurate, clean staging language. Include text overlay instructions directly in the prompt.
- Nano Banana 2: cinematic, film-grain, color-graded language. Do NOT describe product form factors — the model is more likely to hallucinate packaging. Best for lifestyle/fashion-adjacent scenes where the product is secondary.

**Text overlay (GPT-Image-2 only):**
After passing the copy QA checklist (Step 6), include the approved headline and subline directly in the prompt as:
`text overlay: "[HEADLINE]" in [font style] at [position], "[SUBLINE]" in smaller [font style] below`

Do NOT include text overlay instructions for Nano Banana 2 — it does not render legible text reliably.

### Ad Copy Block
Write 1 headline and 1 subline per ad. Pass through the full copy QA checklist (Step 6) before including in the prompt.

---

## Step 6 — Copy QA Checklist

Run every piece of ad copy through all checks before including in the prompt or presenting to the user. Never skip this step.

### A. AI Pattern Detection — Flag and Remove All of These

1. **Anaphora** — stacked sentences sharing the same opening structure ("Higher X. Higher Y.")
2. **False negatives** — "[Thing] isn't X, it's Y" / "It's not about X, it's about Y"
3. **Reversal framing** — "Most people think X. The truth is Y." / "Everyone focuses on A. The real leverage is B."
4. **Asyndeton** — fragmented one-word lists separated by periods. "No edits. No switches. No tweaks."
5. **Mechanism contrast** — abstract superiority framing ("The math compounds in ways that acquisition can't")
6. **Rhetorical questions** — "The reality?" / "Why does this matter?" / "And honestly?"
7. **Clever comparative endings** — "The worst X do Y, the best X do Z."
8. **Observational authority claims** — "I've seen this play out" / "I see this constantly."
9. **Banned phrases** — "Here's the thing" / "But here's" / "It's not X, it's Y" / the word "shift" / "What if I told you" / "Wonderful" / any sentence starting with "Most."
10. **Formatting violations** — no bold, italic, or underlined text. No excessive em dashes. No unnecessary numbered lists.

### B. Mobile Readability
- No paragraph block exceeds 3 sentences without a line break
- Text blocks span no more than 4 lines
- Easy to both read and skim
- White space feels strategic, not excessive

### C. Hook Quality
- Creates a genuine, undeniable curiosity gap
- Specific — concrete numbers, details, or stakes where relevant
- Free of all prohibited patterns
- Matches the brand's ICP interests and concerns
- Compelling enough that the target audience would stop scrolling

### D. Voice Consistency
- Matches the copy patterns documented from the homepage and product page
- No phrases that feel out of character for this brand
- Formality level matches the brand
- Sentence rhythm and vocabulary consistent with how the brand actually talks

### E. Structural Integrity
- Copy flows naturally from one point to the next
- Transitions are organic — uses connectors like "so," "but," "because," "which means"
- Every sentence adds value — cut anything that doesn't
- Stays focused on one idea
- Ending lands — does not trail off

### F. CTA Evaluation (if present)
- CTA feels natural, not forced
- Matches the ad topic
- Ties to a specific audience problem or desire
- If removing it would improve the ad, remove it

### G. Fluff Detection — Flag and Cut
- Sentences that only exist to transition without carrying information
- Restated points (same idea said twice in different words)
- Vague generalizations that could apply to any brand
- Unnecessary qualifiers and hedging language

### H. Fact Verification
- All claims traceable to the scraped product page or homepage
- Approximate numbers flagged as such
- No fabricated details or unverifiable claims

---

## Step 7 — Send to Higgsfield for Generation

**Model: GPT-Image-2**
Use `generate_image` with:
- `model: "gpt_image_2"`
- `quality: "high"` — always set this explicitly; default low quality is insufficient for ad use
- `prompt`: the full ad prompt from Step 5, including text overlay instructions
- `aspect_ratio`: user's chosen ratio (note: `4:5` maps to `3:4` in Higgsfield — inform the user)
- `medias`: `[{ value: <product_media_id>, role: "image" }]` — product packshot only, no lifestyle/model images

**Model: Nano Banana 2**
Use `generate_image` with:
- `model: "nano_banana_2"`
- `prompt`: the ad prompt from Step 5 (no text overlay)
- `aspect_ratio`: user's chosen ratio
- `medias`: `[{ value: <product_media_id>, role: "image" }]` — product packshot only

Generate all ads. Display each result via the Higgsfield widget as it completes.

---

## Step 8 — Present Results

After all generations complete:

1. Show all generated ads via Higgsfield's interactive widget
2. Present a brief creative rationale for each ad — what visual register it used, what brand signal it pulled from, what the copy is targeting
3. Offer next steps:
   - Regenerate any ad with a different direction
   - Try the alternate model for any specific ad
   - Adjust aspect ratio on any ad
   - Generate additional variations

---

## Edge Cases

**If product images only show the product with a model/person:** Note this to the user. Extract the most product-forward image available (smallest crop, most packaging visible). If all images include people, ask the user to provide or upload a clean packshot before proceeding.

**If product images are blocked or unavailable:** Note it to the user and ask them to upload the product image directly via Higgsfield's upload widget. Do not proceed without at least one product reference image.

**If branding data is sparse (minimal homepage):** Fall back to analyzing the markdown copy tone and any image URLs embedded in the markdown. Be explicit with the user about what was and wasn't extractable.

**If the brand's visual register is ambiguous:** Present two prompt directions to the user and let them pick before generating.

**If the user wants both models:** Generate each ad twice (once per model) and present side-by-side for comparison. Remind the user that Nano Banana 2 will not render text overlays and is better suited when the product is secondary to the scene.
