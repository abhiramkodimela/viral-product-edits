# Copy-Paste Prompts

Prompts for using this repo with Claude or another AI assistant. Replace the [BRACKETED] parts.

---

## (a) Give this repo to Claude and ask for a style breakdown

```text
Read this repository: [REPO URL]

Start with README.md and STYLE-GUIDE.md, and use links.json as the full dataset
(61 viral product-edit references across 7 categories, collected 2026-12-21).

Then give me a style breakdown:
1. The 5 strongest recurring styles in the dataset, ranked by how well they
   would work for a small brand with no CGI studio.
2. For each style: the hook, the shot recipe second by second, camera and
   lighting notes, and which reference links best demonstrate it.
3. Which styles are realistic to produce with AI video tools today, and which
   need real CGI/VFX — be honest about label/text warping and realism limits.
4. One recommendation: the single style I should build my signature around,
   and why.

Do not just summarise the README — compare across categories and tell me
what the references have in common.
```

## (b) Ask an AI to design an original edit for my product in a chosen style

```text
Read README.md and STYLE-GUIDE.md in this repository: [REPO URL]

Design an ORIGINAL 9-second vertical product edit for my product:
- Product: [MY PRODUCT, e.g. a 250ml sparkling mango drink]
- Flavour/variant: [FLAVOUR]
- Brand feeling: [e.g. premium but playful]
- Chosen style from the guide: [e.g. Fruit Burst / Splash Hero]
- Setting idea (optional): [e.g. rooftop at golden hour]

Requirements:
1. Second-by-second shot list (hook 0-2s, build, payoff, loop/end).
2. The single screenshot frame I should design first, described in detail.
3. Camera movement, lighting, colour palette and sound design.
4. How it differs from the reference examples in the repo — I want the same
   style grammar, not a copy of any specific ad. Change setting, scale,
   props and the benefit action.
5. A caption and 5 hashtags for posting it.
6. Production notes: what to shoot/generate, in what order, and where AI
   video will struggle (labels, hands, text) with workarounds.
```

## (c) Text-to-video prompt generator prompt

```text
You are an expert prompt writer for AI text-to-video generators
(Runway / Kling / Veo / Pika style tools).

Using the style templates in STYLE-GUIDE.md from this repository: [REPO URL]

Write me 3 ready-to-paste text-to-video prompts for:
- Product: [MY PRODUCT]
- Flavour/variant: [FLAVOUR]
- Style: [CHOSEN STYLE, e.g. FOOH Giant Product]
- Setting: [SETTING / LANDMARK / CITY]

For each prompt give me:
1. The main prompt (vertical 9:16, duration, photorealism, camera move,
   lighting, the benefit action, final hero frame, seamless loop if relevant).
2. A negative prompt (text, warped label, deformed product, extra objects...).
3. Suggested settings: duration, aspect ratio, motion/camera controls.
4. One variation line I can swap to make a second flavour/version.

Keep the product description simple and consistent across all 3 prompts so
the generated product looks the same in every shot. Do not put brand text or
logos in the generation prompt — I will composite the real label in post.
```

## (d) Shot-list / storyboard prompt

```text
Read STYLE-GUIDE.md in this repository: [REPO URL]

Turn this concept into a production-ready shot list and storyboard:
- Product: [MY PRODUCT]
- Style: [CHOSEN STYLE]
- Concept in one line: [MY IDEA, e.g. giant bottle pours over a city tower]

Output a table with one row per shot:
| Shot | Time | Framing | Camera move | Action | Lighting | Sound | AI-generate or shoot? |

Rules:
- Total runtime 7-12 seconds, vertical 9:16.
- Hook must land in the first frame; payoff by second 8.
- Last shot must loop back to the first frame.
- Mark the screenshot/thumbnail frame.
- After the table: a props/ingredients list, a colour palette (hex codes),
  and a checklist of failure points to check in generation
  (label warping, extra fingers/objects, shadow direction, text artefacts).
```
