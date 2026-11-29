# Which models, where they run, and who pays

Answers the question "what model do we need, and should it be an API or the
user's own subscription?" — raised 2026-11-29 after
[C2](CLARIFICATIONS.md#c2-a-content-strategy-is-not-a-search-query) established
that photo matching alone is not enough.

---

## First, a correction

**"Link to the user's own subscribed model" does not work.** A ChatGPT Plus or
Claude Pro subscription grants no API access. They are separate products with
separate billing and unrelated credentials: a subscription login is not an API
credential, and API usage draws on a prepaid balance in a developer account that
has to be created and funded separately.

So "bring your own key" is possible, but it means asking someone to open a
developer account and load credit — not to connect the subscription they already
have. That is a reasonable ask of a developer and a poor one of a consumer.

---

## "Which model" is the wrong question

There is not one job here. There are four, with very different volumes and very
different quality requirements, and conflating them is what makes the problem
look expensive.

| Job | How often | What it actually needs | Where it should run |
|---|---|---|---|
| **Strategy interpretation** — paragraph → pillars, queries, cadence, tone | Once per strategy, then on revision | Structured output, modest reasoning | **On-device** (Apple Foundation Models) |
| **OCR** — menus, shopfront signs, receipts | Per candidate photo | Japanese and Chinese text recognition | **On-device** (Vision) |
| **Fine-grained visual ID** — uni vs ikura, which regional style | A shortlist per experience | Vision-language understanding | **Cloud**, selectively |
| **Caption writing** — English and Simplified Chinese, in the user's voice | ~13 posts/month | Genuinely idiomatic multilingual prose | **Cloud** |

The shape that falls out of this is the useful part: **the two highest-volume
jobs can run on-device for free**, and the two that need real quality only ever
touch a shortlist. Cost stays small and privacy improves at the same time,
rather than trading off against each other.

---

## Can Apple's on-device model do all four jobs?

Asked 2026-11-29. **No.** Verified against Apple's own documentation rather than
inferred:

| Job | On-device verdict | Why |
|---|---|---|
| Strategy interpretation | ✅ **Good fit**, iOS 26 | The framework's own abstract says "language understanding, **structured output**, and tool calling". Apple names extraction as an intended use, and `@Generable` is built for exactly this. |
| OCR | ✅ **Free, but not this model** | `SystemLanguageModel` is "the on-device **text** foundation model". OCR is Vision's job — also free and on-device, and from iOS 27 the model can call it as a tool. |
| Fine-grained visual ID | ⚠️ **iOS 27 only, and partial** | `Attachment` and `ImageAttachmentContent` are **iOS 27.0**, so there is no image input at all on iOS 26. Even then, see the knowledge limit below. |
| Caption writing | ⚠️ **Weakest fit, and Apple says so** | Apple states the model is "not built for world knowledge or advanced reasoning" and "not meant to act as a general world-knowledge chatbot". It is optimised for summarization, extraction and classification. |

So roughly **one and a half of four on iOS 26**, and **two and a half on
iOS 27** — with the two halves that matter most to the user's experience still
wanting a cloud model.

### The knowledge limit is the real constraint, not the modality

This is the part worth understanding. On iOS 27 the model can *see* a photo. It
still does not *know* things. It may well describe "orange roe and pale yellow
lobes over rice"; naming those as ikura and uni, and knowing that a particular
style is a Hokkaido speciality, is world knowledge the model does not have.

Apple's own remedy is the right one and happens to be what this product already
does: **pair the model with tool calling that supplies the facts.** The model
does not need to know about regional seafood if OCR read the menu, GPS and
Places identified the restaurant, and EXIF gave the date. It writes *from*
established facts rather than recalling them — which is also exactly what the
brief's §17.11 demands, since a model drawing on its own recall is a model that
can fabricate.

That genuinely improves the outlook for caption writing. What it does not fix is
prose quality: a roughly 3B-parameter model writing engaging, voice-matched,
idiomatic Xiaohongshu copy in Chinese is a stretch independent of how well
grounded it is. Apple's own positioning points away from it.

### Two iOS 27 additions worth noting

- **A `LanguageModel` protocol**, letting a Foundation Models session be backed
  by a third-party model. Apple's framework becomes the abstraction layer, so
  the same guided-generation code can target on-device or cloud. That reduces
  our integration surface, though `LanguageModelProvider` still earns its place
  by keeping the contract testable on Linux.
- **Vision-based tools the model can call directly** for text and barcodes, so
  the OCR step can be a tool invocation rather than a separate pipeline stage.

### Deployment target: stay on iOS 26, gate the rest

Keep the floor at **iOS 26** and put iOS 27 features behind
`if #available(iOS 27, *)`.

The reasoning: Apple Intelligence already requires capable hardware
(iPhone 15 Pro and newer), so a cloud fallback is **required rather than
optional** whatever the OS floor. Given that path must exist anyway, raising the
floor to iOS 27 buys on-device vision for some users at the cost of excluding
others, and adds nothing we could not already reach through the cloud.

**One practical verification gap, stated rather than discovered later:** the
GitHub macOS runner currently carries iOS 18.5, 18.6, 26.0, 26.1 and 26.2
simulators — **no iOS 27**. So iOS 27-only code paths cannot be tested in CI
today. Anything gated on 27 is unverified until the runner image catches up or a
real device is available.

## What Apple now gives us for free

Two on-device capabilities materially change the economics, both available
because the app targets iOS 26.

### Foundation Models framework (iOS 26)

An on-device language model, free, private, offline, no API key.

- **Guided generation** via `@Generable`: annotate a Swift type and the model
  fills it in, instead of returning free text to be parsed. That is almost
  exactly the shape of `StrategyInterpretation`, so strategy interpretation is a
  natural fit.
- **Japanese and Simplified Chinese are supported** — both are in Apple's
  launch language set, which matters directly for this product.
- **4,096-token context**, shared across instructions, prompt, tool definitions
  and response. Tight but workable for interpreting one strategy. Readable at
  runtime via `SystemLanguageModel.contextSize` since iOS 26.4.
- **Requires an Apple-Intelligence-capable device.** Not every iOS 26 device
  qualifies, so this needs a cloud fallback rather than being the only path.

**Where it is not good enough:** it is a small model. Supporting a language is
not the same as writing well in it, and idiomatic Xiaohongshu copy in Chinese is
exactly the kind of task a ~3B on-device model will do adequately and not well.
That is where a cloud call earns its cost.

### Vision text recognition

On-device OCR across 26 languages including Japanese and Chinese. Free, private,
no key.

This is the single highest-leverage unglamorous component in the product. "Find
the restaurant" is mostly a text problem, not a vision problem: the shopfront
sign, the menu header and the receipt usually name the place outright. OCR plus
GPS plus a Places lookup identifies a venue far more reliably, and far more
cheaply, than asking a vision model what it thinks a photo is of.

One caveat to note: word-level bounding boxes are not available for CJK
languages, so Japanese and Chinese come back as lines rather than words. Fine
for our purposes. The supported list should be read at runtime via
`supportedRecognitionLanguages(for:revision:)` rather than hardcoded.

---

## Recommended architecture

**A hybrid, selected per capability, behind the abstraction that already
exists.**

`LanguageModelProvider` and `ProviderSelector` are already in `TokinoKit`, with
the rule that a mock may never be chosen when a real credential is present. The
same mechanism extends to real providers:

```
LanguageModelProvider
├── AppleFoundationModelProvider   on-device, free, no key, iOS 26+
├── CloudLanguageModelProvider     our key, server-side
├── BYOKLanguageModelProvider      the user's own API key
└── MockLanguageModelProvider      loudly labelled, refused when a key exists
```

Selection by job rather than one global choice:

- **Strategy interpretation** → on-device when the device supports it, cloud
  otherwise.
- **OCR** → always on-device. No alternative needed.
- **Caption writing** → cloud. This is where quality is visible to the user's
  audience, and ~13 posts a month costs cents.
- **Fine-grained visual ID** → cloud, on a shortlist, and only when OCR has not
  already answered the question.

Order matters in that last line: **try the free local signal before paying for a
cloud call.** A menu photo that names the dish makes the vision call
unnecessary.

---

## Who pays

Three options, and the answer differs by phase.

| | Cost to us | Consumer UX | Fit |
|---|---|---|---|
| **Our key, server-side** | ~$1–2/user/month | Nothing to set up | Commercial launch |
| **User's own API key (BYOK)** | Zero | Must create a developer account and fund it | The MVP, and power users |
| **On-device only** | Zero | Nothing to set up, works offline | Fallback, and privacy-maximal users |

**Recommendation: BYOK now, our key later, on-device wherever it suffices
throughout.**

For the MVP there is one user — you — and you are the person for whom BYOK is
least friction and lowest cost. Build the cloud provider to read its key from
configuration, and the switch from "your key" to "our key plus a subscription"
is a deployment change rather than a rewrite.

The one genuinely open question is **whether BYOK survives into the commercial
product**. Keeping it would appeal to technical users and cap our costs; most
consumer products drop it because asking for an API key loses the majority of
sign-ups. That depends on who the product is for, which is a positioning call
rather than an engineering one. Worth deciding before pricing is set, not before
M4.

---

## What this costs

Revised from [COSTS.md](COSTS.md) now that two jobs move on-device.

| Item | Before | Now |
|---|---|---|
| Photo indexing (CLIP) | $0 | $0 — on-device |
| OCR of candidates | not costed | **$0** — on-device |
| Strategy interpretation | ~$0.12 each | **$0** on capable devices |
| Captions, 3/week, EN + ZH | ~$0.40/month | ~$0.40/month — cloud, unchanged |
| Fine-grained visual ID | ~$0.25/month | ~$0.25/month — shortlist only |

Marginal cost per active user stays **under $1/month**, and two of the five
lines are now free. Still estimates: nothing here has been measured against a
real invoice, and the on-device figures depend on device capability.

---

## Open and unverified

- **Whether the on-device model's Chinese output is usable** for Xiaohongshu, or
  whether every caption needs the cloud. Needs a side-by-side comparison on real
  content, not a judgement from benchmarks.
- **Whether 4,096 tokens is enough** for strategy interpretation once
  instructions, a library summary and the output schema are counted. Measurable
  with `tokenCount(for:)`.
- **Which devices qualify** for Apple Intelligence, and therefore how often the
  cloud fallback is the real path.
- **Whether a trained adapter closes the caption-quality gap.** Apple supports
  LoRA adapter training for the on-device model. If prose quality is the only
  thing standing between us and a free caption path, an adapter trained on
  approved examples is worth measuring — and the product already stores approved
  captions as a preference signal.
- **The iOS 27 server model.** Apple added a Private Cloud Compute foundation
  model with a 32k context and reasoning. If it is reachable from third-party
  apps on acceptable terms, it could cover the two cloud jobs at no API cost.
  Not yet investigated.
