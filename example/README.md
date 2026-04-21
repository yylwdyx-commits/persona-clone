# Example

Minimal, readable implementation of the persona-clone pipeline.

## Run it

```bash
npm install
export ANTHROPIC_API_KEY=sk-ant-...
npm start
```

## What it does

1. Loads a fake chat history between "Alex" (you) and "Sam" from `sample-history.json`, along with a hand-written persona for Alex.
2. Samples a mood from a small pool.
3. Samples a target length bucket.
4. Builds a five-layer system prompt (hard rules, identity/mood, speech style, emotional patterns, relationship memory).
5. Generates a draft reply with Claude Sonnet (creative model).
6. Fact-checks the draft with Claude Haiku (conservative model) — PASS or FAIL.
7. On FAIL: retries once with a stricter prompt.
8. On FAIL twice: picks a fallback reply from a small pool.

The pipeline is about 200 lines. Read `clone.ts` top-to-bottom; there are no hidden abstractions.

## Expected output

Something like:

```
============================================================
INCOMING FROM Sam: "so? dinner or no"
SAMPLED MOOD: quiet, not in a talkative mood
SAMPLED LENGTH: Keep it short. One sentence fragment or a brief thought.
============================================================

[draft 1]
  text:    "ya if we don't bail on the hike"
  verdict: PASS

============================================================
FINAL REPLY: "ya if we don't bail on the hike"
============================================================
```

## Swapping providers

The pipeline is not Anthropic-specific. You need two models with different temperaments:
- A creative model for generation (warm, varied, good at short casual chat).
- A conservative model for fact-checking (cautious, under-commits rather than over-commits).

Replace the two `client.messages.create` calls with whatever SDK you use. Keep the temperature settings: high (~0.9) for generation, zero for fact-checking.

## What's missing from this example

For clarity, this example skips things you'd want in production:
- Rolling summary compression (see `prompts/summarizer.md`).
- Taboo detection (scanning recent real messages for "stop talking about X").
- Loop detection (checking last N clone outputs for repeated tokens).
- Persistent relationship memory in a DB.
- Persona extraction from real chat history (the `speechStyle` here is hand-written; in production, run a separate LLM pass over ~500+ real messages to generate it).

These are covered in `METHODOLOGY.md`.
