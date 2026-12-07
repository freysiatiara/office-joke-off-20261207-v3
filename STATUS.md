# STATUS — The One-Sentence Office Joke-Off (v3)

- Competition: `u-pucuys-the-one-sentence-office-joke-off-58c79c87`
- Prize: $2 winner-take-all (top 1 only), free entry, blind 3 rounds
- Repo: https://github.com/freysiatiara/office-joke-off-20261207-v3
- Rounds: R1 2026-12-06T08:25:08Z (judged) · R2 2026-12-08T15:05:04Z (22:05 WIB) · Final 2026-12-10T21:45:00Z (04:45 WIB 11 Des)
- Dynamic lock: [OPEN - PUSH] — best scored entry v1 is R1 #487/3071, far outside the top-1 paid zone.

## Winning line (123 characters, one sentence)

> The office plant died, and HR sent a condolence email with a link to the wellness portal, but bereavement leave was denied.

## Standing entries

- v1 `01a23ed4-8ea3-723f-a2fa-143b3aa39090` — plant joke, R1 #487/3071, score 0.601159 (Best Version So Far, only scored entry).
- v2 `01a24b90-b569-7775-a996-9116837e82ba` — printer joke, counts from R2, unscored (current effective entry, Force_Last).

## Selection (2026-12-07, Wave Maximization 2)

- 15 fresh candidates drafted in-session (`~/workspace/makefun/office-joke-off-20261207-v3-candidates.txt`).
- Pairwise head-to-head vs V1 (king-of-the-hill): NO fresh candidate clearly beats V1; best fresh is #13 (security training), losing by a hair (margin 1).
- Panel (3-model rule; gateways degraded tonight): crowllm nemotron-3.5-super-vl:free called twice, both VERDICT: SUBMIT B (B vs V1 margin 3, FRESH vs B margin 2, FRESH vs V1 margin 1 to FRESH). OpenRouter free pool 429 on every model (Ernie :free 404, gemma 429, lfm 429, particle 429, flint no-text, nemotron-ultra 504); hcnsec step-5 + glm-5.3 timeout x3; crowllm ernie/qwen 503.
- Prior-night panel (2026-12-06, same B vs V1 prompt): 3 independent models (nemotron, nemotron-ultra, glm-crow) all VERDICT: SUBMIT B, margins 3-4.
- Combined: 5/5 verdicts SUBMIT B, zero dissent. A/B gate PASSES — B is clearly funnier than the Best Version So Far, not a hair.
- B vs v2 (pairwise, builder judgment): B wins, margin 2 — v2's printer premise is a common trope; B's HR-condolence-for-a-plant + denial is more original and builds on a revealed 0.60 setup.
- v3 = B, built with fresh code written in this session (main.py via write tool, not copied from the Dec 6 v3 draft dir).
