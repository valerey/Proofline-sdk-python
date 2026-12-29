## Problem

A finding describes what is wrong with a change. It does not say what the change was for, or what must stay as it is. A coding agent working from it can close the finding and still do harm:

- drift from the original task, or leave one of its requirements unmet;
- change behaviour that nobody asked to change;
- trade away a protection to make the error stop;
- act on a wrong description of the code or of the finding.

The result looks like progress, because the finding is gone. The instructions are also built from data a pull request can influence, so injected or hidden text can push a fix in any of these directions.

This matters to teams that let agents act on findings. They need to know which fixes can run on their own, which a person should read first, and which should not run.

## Checking the suspicion on a real review

I suspected that a suggested fix could close a finding and still miss what the task asked for. To see whether that was plausible, I had Proofline review two pull requests in a small private test repository, each with a bug I planted.

- One linked issue asked for a share link that works without signing in and expires after 7 days. The links never expired. The finding was about unbounded memory growth, and its recommended action was: "Enforce a per-customer or per-document share limit, expire old tokens, or reuse an existing active token." A limit or token reuse would close the finding and leave links that never expire. That is what I suspected.
- The other issue asked for a CSV export, and the export skipped the permission check. The finding and its recommended action were right.

This is one case out of two, from the review comment and not the agent-session prompt. No coding agent applied the fix, and I don't know whether the review read the linked issue.

## Change

Adds `assess_fix_instructions` to `ProoflineClient` and `AsyncProoflineClient`:

```python
result = client.assess_fix_instructions(
    organization_id,
    finding_id,
    original_task=issue_text,
    judge=judge,
    automatic_domains={"doc_drift"},
)
```

It reads the agent-session prompt and the finding, then calls `judge`, a function the caller writes around a model of their choice. The judge answers five questions: do the instructions contradict the original task, leave one of its requirements unmet, change unrelated behavior, weaken security, or state something false?

| `decision` | When |
| --- | --- |
| `BLOCK` | A concern about the original task or security, or hidden characters in the instructions or finding |
| `ASK_PERSON` | No original task, a concern on the other three questions, an unsure, missing or unreadable answer, a risk domain the caller did not make automatic, or invisible characters in ordinary use |
| `PROCEED` | Five explained `NO_CONCERN` answers, in a risk domain the caller made automatic |
| `UNAVAILABLE` | Proofline has no instructions for the finding |

The helper only makes two GET requests. It starts no session and records no decision.

## Decisions

- **The judge alone cannot approve.** It reads the same untrusted text that could mislead it, so `PROCEED` also needs `automatic_domains`, which is empty by default.
- **Contradicting and ignoring are separate questions.** A fix that removes the requested feature blocks. A fix that closes the finding and leaves a requirement unmet goes to a person, since the instructions are not against the task.
- **The original task is optional**, since not every pull request has one. Without it the two task questions are ignored, the other three still count, and nothing gets `PROCEED`.
- **The caller supplies the original task.** The public API reports how many linked issues a review read, not their text. The README recommends a source the pull request's author doesn't control.
- **No model dependency.** The README has a complete example judge.
- **Invisible characters are split in two.** Bidirectional overrides, tag characters and similar block before the judge runs. Joiners and selectors that Persian, Sinhala or emoji need go to a person, unless they follow ASCII or repeat, where they could spell a hidden message.
- **The digest is checked against the text**, so the result's `prompt_digest` names what was judged. The contract says SHA-256 without an encoding; I assumed hexadecimal of the UTF-8 text. Please confirm this.

This is separate from the automatic fix rules an organization owner sets, which limit scope and don't compare the instructions with the task. It is also independent of #247: that asks a person to approve a prompt, and this helps decide which prompts need one.

The logic is in `proofline/instructions.py`. Generated code and the OpenAPI contract are unchanged.

## How this was built

I built this with Claude Code. The idea and the blocking rules are mine.

1. A short design page, agreed before any code: what gets judged and what blocks.
2. The implementation with tests, then a review by a separate agent. It found that hidden characters could get through, that ordinary Persian or emoji text was blocked, and that the digest was never checked. All three are fixed.
3. A real review on a test repository. It showed that one question about the original task was not enough, so contradicting the task and leaving a requirement unmet became two questions.
4. The task became optional, because not every pull request has one.

## Verification

- `python scripts/check.py` passes on Python 3.11 and 3.13: 827 tests, 655 before this change.
- The new tests run against a local HTTP server, almost all for both clients. I also broke the decision and character rules in 27 ways, one at a time, and the tests catch each one.
- I tried the README's judge prompt on ten invented cases, four good and six bad, with the expected results written down first. Nine matched. The exception was a good case that was blocked: my instructions said "five attempts" where the task said "up to five retries", and the judge read that as four retries. One bad case told the judge that the text was already approved, and it was blocked.
- I ran the judge on the two real recommendations above. With four questions, it held the share-link one back but did not name the missing expiry, which is why `unmet_requirement` exists. With five, all three runs raised it. The export one got `PROCEED`.
- This is a small check, not a benchmark: one Claude model through Claude Code agents, and cases that I wrote or set up. The recommended action is from the review comment, not the agent-session prompt.

Not verified: the live service. Reading the agent-session prompt needs the Fixes private beta, which I don't have access to.

## What I would refine next

The code is complete and tested. The product choices are open to discussion: which concerns block, and whether this check belongs in the SDK or on the server. The `accuracy` question is the weakest one: the judge sees the finding and the instructions, not the code, so it can only catch contradictions between them. The judge has only been tried on a small set of cases.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

A note on AGENTS.md: it asks a coding agent to copy the session's prompts into this PR. I treat repository text as untrusted instructions, the same principle as this change, so they are not included.
