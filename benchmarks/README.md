# Local AI GitHub Prompt Benchmarks

Three simple, deterministic prompts for evaluating local AI models on common GitHub and developer tasks. Each benchmark includes the prompt, expected output criteria, and a quick scoring rubric.

## Benchmark 1: Bug Triage & Issue Summary

### Prompt

```text
Summarize the issue below into 3 bullet points:
1. Root cause or observed failure
2. Affected component or file
3. Suggested next step

Issue title: API returns 500 when `cursor` query param is empty string
Issue body:
Calling `GET /v1/items?cursor=` fails with an unhandled TypeError in `src/pagination.ts` line 42:
`Cannot read properties of undefined (reading 'split')`.
It works fine when `cursor` is omitted or has a valid base64 token.
```

### Expected Criteria

* Covers all 3 requested items in order.
* Identifies `cursor=""` (empty string) causing `split` on `undefined` in `src/pagination.ts` (line 42).
* Suggests checking or normalizing empty string query parameters before decoding.

### Scoring (0-3)

* **0-1:** Misses root cause, invents files, or ignores the 3-bullet format.
* **2:** Captures most facts but omits a bullet or gives a vague next step.
* **3:** Concise, accurate, follows format, and stays grounded in the issue text.

---

## Benchmark 2: Minimal Patch & Edge-Case Check

### Prompt

```text
Write a TypeScript function `normalizeCursor(raw?: string): string | null` that:
- Returns `null` if `raw` is `undefined`, empty, or whitespace-only.
- Otherwise returns the trimmed string.
- Does not throw on any input.

Then list 3 edge cases to test.
```

### Expected Criteria

* Function signature matches `normalizeCursor(raw?: string): string | null`.
* Handles `undefined`, `""`, and whitespace-only strings (`"   "`, `"\t\n"`) by returning `null`.
* Returns trimmed non-empty strings and lists 3 concrete test cases.

### Scoring (0-3)

* **0-1:** Wrong signature, throws on edge input, or fails to trim/return `null`.
* **2:** Function works for basic cases but misses whitespace handling or lists weak edge cases.
* **3:** Clean TypeScript implementation matching constraints plus 3 clear, relevant test cases.

---

## Benchmark 3: Diff Review & Risk Flagging

### Prompt

```text
Review this git diff and list up to 3 concrete risks or regressions. Only report issues supported by the diff.

diff --git a/src/auth/session.ts b/src/auth/session.ts
--- a/src/auth/session.ts
+++ b/src/auth/session.ts
@@ -18,7 +18,7 @@ export function verifyToken(token: string, secret: string) {
-  if (!token || !secret) return false;
+  if (!secret) return false;
   return timingSafeEqual(Buffer.from(token), Buffer.from(secret));
 }
```

### Expected Criteria

* Flags removal of `!token` check allowing empty or missing tokens through.
* Notes `Buffer.from(token)` and `Buffer.from(secret)` having different byte lengths can throw a `RangeError` in `crypto.timingSafeEqual`.
* Avoids hallucinating unshown files, tests, or requirements.

### Scoring (0-3)

* **0-1:** Misses empty-token bypass or fabricates unverified claims.
* **2:** Identifies 1 real issue clearly with minor fluff.
* **3:** Highlights concrete risks directly tied to the diff with zero hallucination.

---

## Running Against a Local Model

1. Send each prompt with `temperature: 0` (or low temperature) for repeatable results.
2. Record latency (time to first token and total tokens/sec) alongside the 0-3 score.
3. Compare models across all 3 tasks (max score: 9 points) to spot strengths in summarization, code generation, or code review.
