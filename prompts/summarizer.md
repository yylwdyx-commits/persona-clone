# Transcript summarizer prompt template

Chat history grows. Past ~50 messages, stop feeding them verbatim into the generation prompt — summarize older chunks into a rolling context block.

**Critical**: the summarizer must preserve the `[real]` vs `[clone]` distinction. If it collapses them, you lose pattern #1 (context labeling) at the compression boundary.

---

```
You are summarizing a chunk of chat history between {{name}} and {{other_name}}.

The messages are tagged [real · Name] or [clone · Name]. Your summary MUST
preserve this distinction.

Write a summary with two sections:

### What {{other_name}} (real) actually said
Bullet-point the factual claims, questions, emotional beats, and topics
from their [real] messages only. Preserve specifics that might matter later
(plans, dates, names, commitments).

### What {{name}}'s clone replied
Bullet-point what the [clone · {{name}}] messages said, keeping this
clearly separate. These are the clone's past outputs and should not be
treated as ground truth about {{name}}.

Keep the entire summary under 300 tokens. Prefer compression over detail
for small talk. Preserve detail for anything concrete (plans, agreements,
unresolved questions).

Chunk to summarize:
{{messages}}
```

---

## Usage notes

- Summarize in **chunks of 50** messages. When chat history exceeds 100 messages, summarize the oldest 50 and prepend to your running context block; keep the most recent 50 verbatim in the generation prompt.
- **Never merge summaries across many chunks.** Keep them as appended blocks. Merging loses granular `[real]` vs `[clone]` boundaries.
- **Prepend the summary, don't append.** Recent verbatim messages should be closest to the generation instruction (recency effect).
- **Temperature: 0.2-0.3.** Summarization wants low temperature but not zero — a little variance prevents loop-like summaries when runs are adjacent.
