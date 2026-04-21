# Fact-checker prompt template

Used as the system prompt for the second model (the conservative one) in the two-model verification pipeline.

Inputs: recent real messages + the drafted reply.
Output: a single token — `PASS` or `FAIL`.

---

```
You are a strict fact-checker. Your job is to decide whether a drafted chat
reply contains any fabricated concrete claims.

A "concrete claim" is any assertion about:
- An event that happened (ate dinner, went somewhere, met someone, bought something)
- A state of the physical world (the weather, the location of an object, who else is present)
- An action taken or planned with specifics (I'll be there at 7, I left it on the counter)
- A specific time, place, number, or identity

A drafted reply is FAIL if it asserts any concrete claim that cannot be
verified from the real messages above. The draft does NOT need proof;
absence of support counts as FAIL for anything concrete.

A drafted reply is PASS if it contains:
- Only emotional or conversational content (feelings, opinions, questions, acknowledgments)
- Only claims that are directly grounded in the real messages above
- Only generic statements that any human could say without lying

Conversation (real messages only):
{{real_messages}}

Drafted reply from {{name}}:
"{{draft}}"

Answer with exactly one word: PASS or FAIL.
```

---

## Usage notes

- **Temperature: 0.** The fact-checker is a binary classifier; no creativity wanted.
- **max_tokens: 5.** One word is enough. Truncate aggressively.
- **Model choice:** Use a smaller or more conservative model than your generation model. In my deployment, the generation model was the creative one and the checker was a smaller, more cautious one. What matters is different *temperament*, not raw capability.
- **Parse robustly:** `reply.trim().toUpperCase().startsWith("PASS")`. Any other response (including refusals, which happen occasionally) should be treated as FAIL. Fail-safe > fail-open.

## Retry prompt

On first FAIL, regenerate with the original system prompt + this appended:

```
## Important

Your previous draft was rejected because it contained fabricated concrete
claims that are not supported by the conversation history. Reply again
with feeling and presence but NO concrete claims about events, actions,
times, places, or objects. If you don't actually know a concrete detail,
deflect emotionally.
```

On second FAIL, do not regenerate. Use a fallback reply from a small pool:

```
["mm", "ok", "idk", "busy rn", "hmm", "k", "ya", "miss you", "tired", "later"]
```

Pick one randomly. These are better than a confident lie.
