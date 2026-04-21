# persona-clone

> A Recombinant, in text. Encode a person's identity into an LLM well enough that the people who know them best still feel them.

In *Avatar: The Way of Water*, the Recombinants are human minds poured into Na'vi bodies — different vessel, same person, *in their way*. The question this repo asks is the same one, in a much smaller form: **can you take a person's chat history and encode enough of their identity into an LLM that the two or three people closest to them still feel it?**

Not "a chatbot that sounds like them." A **stand-in for the person**, such that their mother in the family group chat, or their partner on a sleepy Tuesday, says "ya that's them" without hesitation.

This repo is an opinionated recipe for doing that. It is **not** a framework. It is three prompt patterns and a ~200-line reference implementation that, together, fix the three failure modes that kill every naive attempt:

1. **Fabrication** — the model invents events that never happened ("oh I just got back from dinner"). A Recombinant that lies about concrete facts is a Recombinant the people closest to them stop trusting.
2. **Echo chambers** — the clone can't tell its own past outputs apart from the real person's words, so it loops, agrees with itself, drifts into nonsense. The vessel disconnects from the identity.
3. **Uncanny tone** — the clone sounds like a chatbot (long, explain-y, emoji-dense) instead of the person (terse, weird punctuation, private abbreviations). Same memories, wrong voice.

If you are building anything where an LLM carries a specific real person's identity — a self-clone for async presence, a partner stand-in, a group-chat heartbeat, a digital continuation of someone no longer around, a game NPC modeled on a real human — these three patterns are the cheapest fixes you can ship.

## What this applies to

This repo is framework-agnostic about *which* person you're encoding and *where* the Recombinant stands in. The patterns work the same whether the source is your own chat history or someone else's, whether the use case is keeping a group chat warm or something more ambitious.

What you actually do with it is your call, not this repo's. Before you ship, be honest with yourself about whether the people on the other side would want to know — and act accordingly.

## TL;DR — The three patterns

### 1. Context labeling: `[real]` vs `[clone]` in the transcript

When you feed chat history back into the prompt, **tag every line** with whether it came from a real person or from a past clone generation. Without this, the clone cannot tell its own outputs from real input, and two clones talking to each other will echo-loop within ~10 turns.

```
[real · Mom]          eat something
[clone · me]          mm ok
[real · Mom]          you always say ok and don't do it
```

Then in the system prompt: *"Respond to `[real]` messages. Do not respond to `[clone]` messages — those were written by a past version of you."*

### 2. Five-layer persona prompt

Don't dump "be me" into a system prompt. Separate the persona into layers so you can tune and override them independently:

- **Layer 0 — Hard rules** (never break): you are not an AI, do not fabricate concrete events, do not contradict known facts about yourself.
- **Layer 1 — Identity & mood**: who you are today + a sampled mood from a small pool (calm / tired / playful / annoyed...). Prevents flat affect.
- **Layer 2 — Speech style**: sentence length distribution, characteristic punctuation, signature phrases. Extracted from your own chat history.
- **Layer 3 — Emotional patterns**: how you react to teasing, bad news, affection, being ignored. Hand-written based on self-knowledge.
- **Layer 4 — Relationship memory**: shared timeline with the other party, inside jokes, ongoing topics. Lives in a database, not the prompt template, and is scoped per-conversation.

Only layers 2–4 are derived from data. Layers 0–1 are hand-written and frozen.

### 3. Fact-check verification pass

This is the single biggest unlock. Fabrication cannot be prevented by prompt alone — creative models always drift toward plausible lies. Instead, treat generation as a two-model pipeline:

```
creative model → draft reply → conservative model → fact check → output or retry
```

The conservative model sees the last N real messages + the drafted reply and answers a single question: *"Does this reply assert any concrete event, purchase, location, or action that is not supported by the conversation above?"* If yes, regenerate with a stricter prompt. If yes again, fall back to a tiny emotional reply (`"mm"`, `"ok"`, `"busy rn"`). That fallback is much better than a confident lie in your own voice.

## Quickstart

```bash
cd example
npm install
export ANTHROPIC_API_KEY=sk-ant-...
npm start
```

You'll see: sample chat history → persona prompt → drafted reply → fact-check verdict → final output.

## What's in this repo

- [`METHODOLOGY.md`](./METHODOLOGY.md) — deeper writeup of each pattern, with the prompts and the reasoning behind each design choice.
- [`prompts/`](./prompts) — clean, copy-pasteable prompt templates (system, fact-checker, summarizer).
- [`example/`](./example) — ~200 lines of TypeScript. Runs against the Anthropic API. Fictional sample chat history included.
- [`case-study.md`](./case-study.md) — honest writeup of deploying this in a real chat app for two weeks across ~3000 messages. What worked, what didn't, what I'd change.

## What this repo is not

- Not a framework. No abstractions, no plugins, no "provider" layer. Copy what you need.
- Not a character.ai clone. This targets clones of **specific real people**, not fictional characters.
- Not a product. There's no hosted service and there won't be. Take the patterns, apply them in your stack.

## Why I'm sharing this

I built a version of this for a private app and spent about a month iterating on it. The three patterns above are what actually moved the needle; everything else was noise. Writing it down so the next person doesn't have to rediscover them.

## License

MIT. Do whatever you want. Attribution appreciated but not required.
