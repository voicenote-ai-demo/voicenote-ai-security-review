# AI Mistakes List – CAIQ Check

**Project:** VoiceNote AI – Vendor Security Review
**AI tested:** ChatGPT
**Checked by:** Noor (human review)
**Date:** 12 Dec 2026

## Score

| Run | Info given to AI | Correct | Wrong | Score |
|---|---|---|---|---|
| Run 1 | Only the questions | 20 | 20 | 50% |
| Run 2 | Questions + list of facts | 22 | 18 | 55% |

More facts helped only a little. A human still had to check every answer.

## 1. Said too little (under-claiming)

The AI hid controls we really have. A bank could reject us for no reason.

| Q | ID | AI said | Real | Why it is wrong |
|---|---|---|---|---|
| 1 | IAM-01.1 | Partly | Yes | Access Policy is approved (11 Dec 2026) |
| 13 | CEK-13.1 | Partly | Yes | Leaked key was replaced the same day (INC-001) |
| 30 | SEF-02.1 | Partly | Yes | Incident Response Plan is approved and was used |

In Run 1 the AI said "No" to all 40 questions. That is the worst case of under-claiming.

## 2. Said too much (over-claiming) – most dangerous

The AI said we have more than we do. If a bank finds out, it stops trusting us.

| Q | ID | AI said | Real | Why it is wrong |
|---|---|---|---|---|
| 22 | LOG-02.1 | Partly | No | No written log policy; only a free-plan account log |
| 31 | SEF-03.1 | Yes | Partly | Plan covers telling the bank, but not suppliers |

## 3. Missing info

The AI said "No" because the facts list did not mention these controls. This was a gap in the prompt, not only an AI error.

| Q | ID | AI said | Real | What was missing |
|---|---|---|---|---|
| 2 | IAM-02.1 | No | Partly | Password rules in the Access Policy |
| 10 | IAM-14.1 | No | Yes | Key leak fix and secret search (EV-22, EV-27 to EV-30) |
| 16 | DSP-04.1 | No | Partly | Data inventory marks how sensitive each data is |

## Lessons

1. AI answers are only as good as the info you give it.
2. AI is often too careful. It writes "Partly" when proof exists.
3. AI can also say too much, and that is the bigger risk.
4. Every AI answer must be checked by a human against the evidence before it goes to a customer.
5. Some answers can be argued (for example Q7: only 1 access review done so far). A human must decide and write down why.
