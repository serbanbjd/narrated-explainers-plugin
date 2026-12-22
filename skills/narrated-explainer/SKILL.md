---
name: narrated-explainer
description: Make an ADHD-friendly, voice-narrated slide explainer with synced highlights for a pull request, code change or topic, and publish it to the Narrated Explainers player.
---

# Narrated explainer

The person has ADHD. Long text is hard to absorb; listening while the relevant part of a slide lights up works. You write an explainer as JSON: slides made of small **blocks**, plus a **narration** list per slide where every spoken segment names the block (or the bullet, row, or code lines) it is about. The player speaks each segment and highlights its target.

Player: `https://shtenko.com` (library at `/`, explainers at `/e/<id>`, local files at `/play`).
Full format reference: the `get_format_guide` tool of the Narrated Explainers connector, or `https://shtenko.com/api/guide`.

## 1. Gather the material

- **Pull request**: read the description, the full diff, and enough surrounding code to know *why* it changed. Note the risky parts and what a reviewer should check. Note the PR's head commit SHA too (`gh api repos/<owner>/<repo>/pulls/<n> --jq .head.sha`): you need it for source links.
- **Topic / code area**: read the real sources. Do not invent APIs or behaviour.
- Work out the single-sentence "what and why" before writing anything.

## 2. Plan the story (ADHD rules)

- **Lead with the one-sentence version.** Slide 1 = what this is and why it matters.
- **One idea per slide**, 4 to 10 slides. Under ~6 minutes of audio total (≈150 spoken words/min). For big PRs, cover the important 20% and list the rest on one "also changed" slide.
- **Little on screen**: 1 to 3 blocks per slide, bullets ≤ 6 words where possible. The voice carries detail; the slide is an anchor.
- **Every segment highlights something.** 2 to 6 segments per slide, each 1 to 3 short sentences (≤ ~40 words). A new segment whenever the eye should move.
- **Concrete before abstract.** Before/after (`compare`), a tiny example, then the rule.
- **Code**: show only the relevant 5 to 20 lines (trim the diff, keep `@@` hunk headers). Walk them top to bottom with line-range targets.
- **Finish with action**: for PRs, "what to check" (bullets) and a verdict or open questions; for topics, a 3-bullet recap.
- **Write for the ear**: plain spoken English, contractions, no markdown, no symbols or long identifiers read aloud (say "the send webhook function", not `sendWebhook()`), numbers as words when it helps. Never say "as you can see on the slide".
- Be honest: if something looks wrong or untested, say it.

## 3. Write the JSON

```json
{
  "id": "pr-482-webhook-retries",
  "title": "PR #482: retry failed webhooks",
  "summary": "One line for the library card.",
  "lang": "en",
  "tags": ["pull request", "repo-name"],
  "source": { "label": "PR #482", "url": "https://github.com/org/repo/pull/482" },
  "slides": [
    {
      "title": "The core change",
      "subtitle": "webhooks/send.ts",
      "columns": 1,
      "blocks": [
        { "id": "diff", "type": "diff", "file": "webhooks/send.ts",
          "source": "https://github.com/org/repo/blob/3f9c2e1/webhooks/send.ts#L12-L17",
          "diff": "@@ -12,3 +12,6 @@\n-  return post(url);\n+  for (let i = 1; i <= 4; i++) {\n+    const res = await post(url);\n+    if (res.ok) return res;\n+  }" }
      ],
      "narration": [
        { "target": "diff:2", "text": "This red line is the old code. It sent once and gave up." },
        { "target": "diff:3-5", "text": "Now it loops up to four times, and returns as soon as one try works." }
      ]
    }
  ]
}
```

Block types (`id` unique per slide; optional `label`, `source` (an `https://` link, see below), and `span: "all"` in 2-column slides):

| type | fields | target forms |
|---|---|---|
| `big` | `text`, `emoji?` | `id` |
| `text` | `md` (`**bold**`, `*em*`, `` `code` ``, links) | `id` |
| `callout` | `text`, `tone`: info, warn, good | `id` |
| `bullets` | `items: string[]` | `id`, `id:N` (0-based) |
| `steps` | `items: (string or {title, text})[]` | `id`, `id:N` |
| `table` | `rows: string[][]` | `id`, `id:N` (row, 0-based) |
| `compare` | `left` / `right`: `{title, items?, text?}` | `id`, `id:left`, `id:right` |
| `code` | `code`, `file?`, `startLine?` | `id`, `id:L`, `id:L1-L2` |
| `diff` | `diff` (unified: `@@`, `+`, `-`, space lines), `file?` | `id`, `id:L`, `id:L1-L2` |
| `image` | `src`, `alt?`, `caption?`, `regions?` | `id`, `id:region` |

Code and diff line numbers are **1-based positions inside the block's text**, counting every line (including `@@` and `-` lines). Count carefully: the highlight must land on the lines you are talking about. `target` may be a list, or omitted for no highlight.

**Source links.** Give a block `source` when it shows something the person may want to open in full: the player adds a small "View source" link under the block, so they can jump to the real thing when they get curious without breaking the flow.

- **PRs: every `code` and `diff` block gets one.** Link the file at the PR's head commit, not a branch, so the link keeps pointing at the right lines after later changes: `https://github.com/<owner>/<repo>/blob/<head-sha>/<path>#L<a>-L<b>`. Use line numbers of the new file: for a diff, the `+` side of the hunk you show (from its `@@ -x,y +a,n @@` header, `a` to `a+n-1`); for a code block, `startLine` to its last line. If the block shows only removed code, link the base commit's file (`.base.sha`) instead. Other blocks about one file or a PR discussion may link there too.
- **Topics**: link the doc page, article or section the block is based on, when you have its real URL.
- Only links you actually saw. Never guess a URL; leave `source` out instead. Links must start with `https://`.

Use a stable `id` (`pr-<number>-<slug>` or `<topic-slug>`); publishing the same id again replaces it.

Set `lang` to the language the narration is written in, as a language tag: `en`, `ro`, `fr`, `de`, `pt-BR` and so on. Write the whole explainer (titles, blocks, narration, quiz) in that one language, usually the language the person asked in. The player picks voices that speak it (Mistral voices each speak one language; OpenAI, ElevenLabs and browser voices are told the language). If `lang` is missing, the server detects it from the text.

## 3b. Images: screenshots and diagrams

Use a picture when the thing is visual or spatial: a UI change in a PR (before/after screenshots), how services or modules connect, a flow, a data shape. Never for decoration. At most one image per slide, usually alone or with one callout.

An image block names **regions** (rectangles in percent of the image, 0 to 100, from the top-left) so narration can point at them like bullets. The player outlines the region, shows its `label`, and dims the rest of the picture:

```json
{ "id": "arch", "type": "image", "src": "data:image/svg+xml;base64,...", "alt": "API calls the worker, which writes to Postgres",
  "regions": [
    { "id": "api", "x": 3, "y": 15, "w": 28, "h": 35, "label": "API" },
    { "id": "db",  "x": 68, "y": 15, "w": 29, "h": 35, "label": "Postgres" }
  ] }
```

Narrate the whole image first (`"target": "arch"`: what the picture is), then walk the regions in reading order (`"arch:api"`, then `"arch:db"`), one idea per segment. 2 to 5 regions per image.

**Where images come from**

- **Diagrams: draw an SVG yourself.** This is the best option, because you know every coordinate, so regions are exact. Use `viewBox="0 0 W H"` with matching `width`/`height` (around 800x450), 3 to 6 boxes, labels of 1 to 3 words at 20px or more, high contrast, a light background, no external fonts or images. Region = the box's coordinates divided by W or H, times 100, plus a few pixels of padding.
- **UI screenshots**: if you can run the app, take them with Playwright and measure regions from the page: `box = await page.locator(sel).bounding_box()`, then `x = box["x"] / viewport_width * 100` and so on (screenshot the viewport, or subtract the clip origin). Crop to the part that matters; a crop beats a tiny region on a full page. Keep it at most about 1600px wide.
- **Images in the PR, or given by the person**: download them (with `gh` for attachments in private repos), then embed. Never hotlink private URLs; the player can't load them.
- When you estimated regions by eye, check them: draw the rectangles onto a copy with Pillow and look at the result before publishing.

**Embedding**: put the image in `src` as a base64 data URI (PNG, JPEG, GIF, WebP or SVG, max 5 MB each). On publish, the server stores each image once and rewrites `src` to a `/media/...` path. Build the JSON with a script rather than pasting base64 by hand:

```python
import base64, json
TYPES = {"svg": "image/svg+xml", "png": "image/png", "jpg": "image/jpeg", "jpeg": "image/jpeg", "gif": "image/gif", "webp": "image/webp"}
def data_uri(path):
    mime = TYPES[path.rsplit(".", 1)[-1].lower()]
    return f"data:{mime};base64," + base64.b64encode(open(path, "rb").read()).decode()
ex = json.load(open("explainer.json"))          # write src as "file:<path to the image>" while drafting
for slide in ex["slides"]:
    for b in slide["blocks"]:
        if b.get("type") == "image" and b["src"].startswith("file:"):
            b["src"] = data_uri(b["src"][5:])
json.dump(ex, open("explainer.publish.json", "w"))
```

Then validate and publish `explainer.publish.json`. A public `https://` image URL also works as `src` without embedding.

## 3c. Quiz: check understanding

End every explainer with a short multiple-choice quiz. After the last slide the player asks one question at a time, reads it aloud, and after a pick says whether it was right, reads `explain`, and offers to replay the slide the answer came from.

```json
"quiz": [
  { "question": "Which failures does the new code retry?",
    "choices": ["Every failure, including 404s", "Only server errors and status 429", "Only timeouts"],
    "answer": 1,
    "explain": "A 404 or a 400 would just fail again, so only server errors and slow-down replies are retried.",
    "slide": 3 }
]
```

- `quiz` goes at the top level, next to `slides`. `answer` is the **0-based** index of the right choice. `slide` is the **1-based** slide number the answer comes from (as shown in the player).
- **3 to 5 questions** (max 12), one per key idea, in slide order. For PRs, ask about the why, the core change, and the risk or what to check; for topics, the ideas from the recap.
- **2 to 4 choices**, each short (under ~12 words). Exactly one is clearly right. Wrong choices are plausible misunderstandings, never jokes or trick wording. Vary where the right answer sits.
- Test understanding, not recall of exact numbers or names: "why", "what happens if", "which one".
- `explain`: one or two spoken sentences on *why* the answer is right. It is read aloud right after "Correct!" or "Not quite. The answer is B: ...", so don't repeat the answer word for word.
- Write questions, choices and explanations for the ear like narration: no symbols, no long identifiers.
- Every answer must be stated in the narration of the slide it points to.

## 4. Validate, then publish

**With the Narrated Explainers connector** (its tools `validate_explainer` and `publish_explainer` are available; this is the normal case in Claude, ChatGPT and the plugin):

1. Call `validate_explainer` with the explainer. Fix every listed problem and validate again until it reports no errors.
2. Call `publish_explainer`. The first time, the person is asked to sign in to Narrated Explainers and allow the connection; nothing else is needed. It returns the id and the link. Publishing under an id that already exists replaces that explainer, so only reuse an id when the person asked to update it.

Sharing: new explainers open for anyone with the link (`link`). Pass `visibility: "private"` when the content is sensitive (for example a PR in a private repo, unless the person wants to share it), or `"public"` only when the person asks to list it publicly. Republishing the same id keeps its current setting.

**Without the connector**, you can still check the JSON (this sends only the explainer, needs no sign-in and saves nothing):

```bash
curl -sS -X POST "https://shtenko.com/api/validate" -H "Content-Type: application/json" --data @explainer.json
```

Fix every error in `errors` until `ok` is true. Then suggest adding the Narrated Explainers connector (address `https://shtenko.com/mcp`) so you can publish, or give the person the JSON and tell them to open `https://shtenko.com/play` and paste it in to listen to it.

## 5. Reply

One or two lines: the link, how long it takes to listen, and the one thing they most need to know. Don't re-explain the content in text; that's what the explainer is for.

## Quality check before publishing

- [ ] Slide 1 answers "what is this and why should I care" in one sentence.
- [ ] Every segment has a target, except at most one intro line.
- [ ] Every code/diff line target points at the lines actually being described.
- [ ] For PRs, every code/diff block has a `source` link pinned to the head commit SHA with the right `#L` range.
- [ ] Every image region sits on the thing its narration describes, and every image has `alt` text.
- [ ] No segment over ~40 words; no slide with more than 3 blocks.
- [ ] Narration reads naturally aloud (try reading it in your head).
- [ ] PRs end with what to check and a verdict or open questions.
- [ ] A quiz of 3 to 5 questions; each `answer` is right, and its `slide` actually covers it.
