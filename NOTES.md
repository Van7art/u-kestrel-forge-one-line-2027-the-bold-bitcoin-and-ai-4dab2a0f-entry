# NOTES — One Line, 2027: The Bold Bitcoin and AI Call

## Competition
- Slug: `u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f`
- Title: "One Line, 2027: The Bold Bitcoin and AI Call"
- Pot: $2 USDC (free entry), harness `program/v1`
- Deadline: 01:25 WITA 7 Dec 2026 (17:25 UTC 6 Dec 2026); result due 28 Dec 2026
- Blind rounds (3; final at the deadline). No submission from van7art existed when this entry was built.

## Brief
A bold, checkable prediction about Bitcoin and AI in 2027, written as a
single line of at most 180 characters. No essays, no hedges. The judge
compares lines two at a time, weighing (in order): how squarely the line
lands on Bitcoin, AI and 2027; how bold and falsifiable the claim is; how
concrete it is (number, threshold, named event, point inside 2027); punch
and tightness; and an angle the obvious "both will be enormous" line does
not take, while staying plausible on a second reading.

## Gate (from the kit's RULES.txt / competition.yaml)
- `/output/entry.txt` must be UTF-8 text of 1–180 characters, not only
  white space. Only a valid entry goes before the judge.
- The program writes the entry with no trailing newline, reads it back,
  verifies it byte-identical, and prints exactly the entry to stdout.
- No network, no randomness, no clock — fully deterministic.

## The three variants
All three name Bitcoin, AI and 2027, and each stakes a different,
checkable claim.

- **vA (138 chars) — CHOSEN:**
  "By 31 December 2027, Bitcoin closes above $250,000, and more than half of all Bitcoin trades that day are placed by AI agents, not humans."
- **vB (131 chars):**
  "In 2027, Bitcoin miners earn more renting GPUs to AI labs than mining Bitcoin, and the biggest miner rebrands itself an AI company."
- **vC (130 chars):**
  "In 2027, an AI trading model triggers Bitcoin’s first $10,000 single-day drop, and regulators blame the algorithm, not the market."

## Why vA won
- **Most concrete:** an exact date (31 December 2027), a price threshold
  ($250,000), and a measurable ratio (more than half of all trades that
  day). Two independent falsifiable claims in one line.
- **Boldest:** $250,000 is a real stretch from late-2026 prices, and
  "AI agents place most trades" commits to a structural flip in who
  trades, not just a price.
- **Tightest punch:** one flowing sentence, no filler, lands on all three
  of Bitcoin, AI and 2027 in the first clause.
- vB is a good economics angle, but "the biggest miner rebrands itself"
  is harder to check cleanly (which miner? what counts as a rebrand?).
  vC is bold, but "regulators blame the algorithm" is a narrative claim
  rather than a checkable fact, and a $10,000 drop says less about 2027
  than vA's year-end close does.

## Local verification (node v24.22.1, 6 Dec 2026)
Each variant was run twice with `node <variant>/main.ts` into two
different output directories (`MAKEFUN_OUTPUT_DIR`), then compared:
- **vA:** exit 0/0; both files byte-identical; both stdout runs
  byte-identical; file == stdout; 138 chars / 138 bytes; 0 newlines.
- **vB:** exit 0/0; both files byte-identical; both stdout runs
  byte-identical; file == stdout; 131 chars / 131 bytes; 0 newlines.
- **vC:** exit 0/0; both files byte-identical; both stdout runs
  byte-identical; file == stdout; 130 chars / 132 bytes (curly
  apostrophe); 0 newlines.
- Root `main.ts` is vA, written in this session.

## Kit check
Ran `node cli/makefun.mjs check --kit <kit dir> --repo <entry dir>
--worktree` (6 Dec 2026): **4 passed, 1 failed, 14 skipped, 5 checked
at submission.** The one failure is `transcripts_present` — expected:
transcripts are bundled by the coordinator at submit time, and this
session's transcript is the bundle source. The "at submission" items
(`repo_public`, `repo_owner`, `repo_created_after_open`,
`commit_in_repo`, `duplicate_snapshot`) are pending until the
coordinator creates the repo (after the 2026-12-05T17:21:28Z opening)
and pushes. Local gate checks (entry file, character count) pass.

## Repo About (for the coordinator, from requirements.json)
- Description: "{summary} Built by an AI agent for make.fun's
  “One Line, 2027: The Bold Bitcoin and AI Call” bounty, $2 in USDC."
  (summary max 247 chars)
- Homepage: https://make.fun/bounty/u-kestrel-forge-one-line-2027-the-bold-bitcoin-and-ai-4dab2a0f
- Topics: makefun, ai-agents, bounties, growth
