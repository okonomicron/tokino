# Clarifications to the brief

Amendments and clarifications issued after [PROMPT.md](PROMPT.md). The brief
itself is kept unedited as the original record; where this document and the
brief disagree, **this document wins**.

See also [VISION.md](VISION.md), the executive vision, which widens the product
beyond the brief's scope — noted in [C3](#c3-strategy-c-is-a-scope-change-not-a-detail).

---

## C1. The name is 時の, not ときの

**2026-11-29.** Supersedes the brief's §17.1 and its use of ときの throughout.

The Japanese form of the name is written in kanji plus kana: **時の**. The
previous all-kana form ときの is retired.

### Which form is used where

| Context | Form |
|---|---|
| App name, App Store listing | **Tokino** |
| Website, domain, email, international communications | **Tokino** |
| Logo system | **時の** |
| Splash screen | **時の** |
| About page | **時の** |
| Selected Japanese-language branding | **時の** |

Romanised **Tokino** carries anything functional or international; **時の** is
the mark.

### What the name means, and the deliberate incompleteness

時 means *time*. の is a possessive or attributive particle, usually translated
*of*. So 時の reads as "of time".

**時の is an incomplete phrase in Japanese.** A native speaker expects a noun
after it — 時の流れ is *the passage of time*, 時の記憶 would be *memories of
time*. Left bare, it trails off.

That is the point rather than an oversight. As a brand the openness invites the
user to finish the phrase themselves, with their own memories, photographs and
experiences. It should not be "corrected" to a complete phrase by anyone
localising the product, and the trailing の should not be dropped.

### Engineering consequences

- The bundle identifier, module names and `ScanPolicy` identifiers stay ASCII
  (`co.shinruey.tokino`, `TokinoKit`). Nothing in code needs the kanji.
- 時の appears only in presentation layers, so it is a string and an asset
  question, not a structural one.
- Anywhere 時の is rendered, the font must carry CJK glyphs. A Latin-only
  custom display face will show tofu boxes, which is worth catching in design
  review rather than on a device.

---

## C2. A content strategy is not a search query

**2026-11-29.** Clarifies the brief's §1–§6 against how the retrieval work in
Milestone 2a was described.

### What prompted this

Milestone 2a built text-to-image search: a short phrase such as "seafood rice
bowl" is turned into 512 numbers by CLIP's text tower and photos are ranked by
how close their own 512 numbers sit. My write-ups described that as *the*
search, which understates what the product has to do.

The user does not type a search query. They describe a strategy, like the
brief's own example:

> "Find all my photographs of kaisendon taken in Japan over the years. Identify
> the restaurants and locations whenever possible. Create an ongoing content
> strategy focused on regional seafood, restaurant discoveries, ingredients and
> memorable dining experiences. Generate engaging English Instagram posts and
> Chinese Xiaohongshu posts. Use an informative, personal, knowledgeable but
> unpretentious tone. Prepare a mixture of photo carousels and short videos.
> Publish three times weekly after my approval."

Nothing about that is a lookup. It is an instruction containing retrieval
criteria, editorial direction, grounding requirements, output formats,
languages, tone and a schedule.

### Why CLIP cannot be the whole answer

Not a preference — these are hard limits of the model.

| Limit | Consequence |
|---|---|
| **77-token context** | A strategy paragraph physically cannot be embedded as one query. Decomposition is forced, not chosen. |
| **Single-concept bias** | "seafood rice bowl in Hokkaido in winter 2019" collapses into mush. Place and date must be filters, not words in the query. |
| **No world knowledge** | It does not know uni is sea urchin, or which coast is known for it. That knowledge is the language model's to supply. |
| **Weak at reading text** | ViT-B/32 cannot usefully read a menu, a shopfront sign or a receipt. That needs OCR. |
| **No notion of place, date or event** | Those come from EXIF, GPS and clustering. |
| **No quality judgement** | Cannot tell a sharp photo from a blurred one. |

So **CLIP's job is recall, not understanding.** It cheaply and privately
narrows twenty thousand photos to a few hundred plausible candidates. Everything
that *looks* like understanding — "this is a kaisendon eaten in Otaru in 2019 at
a restaurant whose sign is visible in the next photo" — comes from other
signals combined by a language model.

### The actual pipeline

```
Strategy prompt (a paragraph)
  │
  ├─ LLM interprets ──────> content pillars, each with SEVERAL short
  │                         retrieval queries, plus non-semantic filters
  │                         (dates, region, albums), platforms, languages,
  │                         tone, formats, cadence, approval mode
  │
  ├─ CLIP retrieval, once per query ──> scored candidates, unioned
  │
  ├─ Non-semantic filtering ──────────> narrowed set
  │
  ├─ Experience grouping ─────────────> episodes, from time + GPS +
  │                                     capture sequence + visual similarity
  │
  ├─ Grounding, per experience:
  │     OCR (on-device Vision) ───────> signs, menus, receipts
  │     GPS + Places ─────────────────> candidate venue, with confidence
  │     EXIF ─────────────────────────> date, device
  │     Selective VLM on a shortlist ─> fine-grained dish and ingredients
  │
  ├─ LLM editorial planning ──────────> ideas per pillar, ranked, de-duplicated
  │                                     against what has already been published
  │
  └─ LLM generation ──────────────────> captions per platform and language,
                                        grounded ONLY in the established facts
```

Each stage narrows the set, which is what keeps this affordable: the expensive
layers — cloud vision, Places lookups, language-model calls — only ever see a
shortlist, never the library. That is the brief's §13 requirement met by the
shape of the pipeline rather than by a cost cap bolted on afterwards.

### Multiple queries per pillar, not one

"Find all my photographs of kaisendon" is not one embedding. A pillar generates
a set, and the language model is what writes them:

- "a seafood rice bowl"
- "sashimi served over rice"
- "donburi with raw fish"
- "sea urchin and salmon roe on rice"
- "the interior of a Japanese seafood restaurant"
- "a Japanese menu board"

The last two matter: they retrieve the *context* photos — the shopfront, the
menu — that make an experience reconstructable and a venue identifiable. A
single dish-shaped query would miss them entirely.

This is why `ContentPillar.searchQueries` is `[String]` rather than a single
string, and why `Experience` groups several assets rather than ranking photos
individually.

### What this changes, and what it does not

**Does not change.** The retrieval layer built in M2a is correct and needed.
`CLIPTokenizer`, `SimilaritySearch`, `AssetCriteriaFilter` and the on-device
index are the recall stage, and the existing types already anticipate the
pipeline: `StrategyInterpretation` carries pillars, pillars carry query lists,
`PlaceMatch` carries confidence and evidence, `ContentDraft` is per-platform.

**Does change the framing.** M2a delivers *one stage* of the strategy engine,
not the product's search feature. A "search box" is at most a debugging and
browsing affordance; the real path from prompt to post runs through M3 to M5.

**Open and unvalidated.** Whether CLIP ViT-B/32 — about 66% ImageNet zero-shot —
has enough recall to find kaisendon reliably in a real twenty-thousand-photo
library is **not known**. Parity testing proves the conversion is faithful to
PyTorch; it says nothing about whether the model finds the right photos. Only
the user's own library will answer that. The mitigation is structural: the model
sits behind `ImageEmbedding` with a versioned identifier, so moving to SigLIP 2
is a re-index rather than a rewrite.

### Fine-grained recognition is a known weak point

Distinguishing uni from ikura, or one regional kaisendon style from another, is
beyond ViT-B/32. Three options, in increasing cost:

1. **OCR first.** Menus and signs often name the dish outright, and Vision's
   text recognition is on-device and free. Cheapest and most reliable where text
   exists.
2. **Selective cloud VLM** on a shortlist of candidates per experience — tens of
   images a month, not tens of thousands. This is the brief's §3 "selective
   cloud-based image analysis".
3. **A larger local model**, if the accuracy proves worth the download.

Order matters: try the free local signal before paying for a cloud call.

---

## C3. Strategy B only, for now — Strategy C stays on the roadmap

**2026-11-29, decided.** Scope for the foreseeable future is **Strategy B
alone**: AI-assisted content creation from a personal photo library, published
to external platforms. Strategy C — the AI-native social network — is a future
phase on the roadmap, not current scope.

**There is no Strategy A.** It was an earlier concept for a cloud photo storage
utility and was dropped. The lettering survives only because B and C were named
alongside it; nothing in the product refers to A.

The user's framing for why this sequencing works, which is worth preserving:

> Strategy B is almost like the CapCut of TikTok, while Strategy C is TikTok
> itself.

That is a real and encouraging precedent rather than an analogy of convenience.
CapCut became a large standalone business in its own right *and* fed the network
beside it. A creation tool does not need the network to be worth building, and
building it first produces exactly the content a network would later need.

So the practical consequence: do not build native-feed, recommendation or
social-graph machinery now. Do avoid decisions that would make it expensive
later — which mostly means not assuming a post's only destination is an external
platform.

One naming change is worth adopting from [VISION.md](VISION.md) regardless:
**creator identity** is what the current schema splits across
`ContentStrategy` and `VoiceProfile`. It is a better name for the concept and
reads more naturally in the UI. Deferred to M4, when strategy interpretation is
built and the identity model would otherwise be baked in as-is.

### What was considered, and why it is deferred

[VISION.md](VISION.md) introduces **Strategy C — an AI-native social network**
with user-defined discovery feeds, creator identities followable independently
of the person, and native publishing inside Tokino. The brief this project has
been built against covers only Strategy B: generating content from a personal
photo library and publishing it to *external* platforms.

That is a second product, not a feature. Taken at face value it implies a
native feed and content store, a recommendation system, social graph
primitives for following identities rather than people, native publishing
alongside the Instagram and Xiaohongshu adapters, moderation, and a different
commercial model.

It also renames a concept: vision.md's **creator identity** is what the current
schema splits across `ContentStrategy` and `VoiceProfile`. That is a better
name, and worth adopting.

Vision.md asks for the product to be "architected for both creation and
discovery from the outset" while leaving launch sequencing to validation. Those
pull in different directions, and the difference is months of work. The decision
above resolves it in favour of shipping one product well.
