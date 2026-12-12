# GitHub profile plan — Danneftw1 / Daniel Nilsson

Status: plan only. Nothing shipped. Next step is Daniel's pick on §7, then a PR (Daniel merges).
Plan only — nothing shipped. A personality/strengths synthesis from local (non-GitHub) sources was held locally by design and is intentionally not in this public copy. Implementation waits on Daniel's decisions in §7.

## 0. The one-sentence position

> Innovation developer at Quokka in Gothenburg. I build LLM pipelines in TypeScript and Python on Azure — and side projects where I work out the details in public.

Why this works for all three audiences at once:

- **Competence first, warmth second.** Role + employer + place + concrete thing built. Nothing to fact-check that isn't true, nothing puffed.
- **Quokka is the anchor, not a footnote.** Daniel: almost all day work lives in Quokka AB organisation repos. The profile says so plainly and links the org. A client or hiring contact gets "safe pair of hands at a named consultancy" in 3 seconds; a peer gets "consultant, so the sparse public graph is expected."
- **Humans judge on thin slices.** Bio and first README line are the slice. Specific nouns ("LLM pipelines, TypeScript/Python, Azure, Gothenburg") read as credible because they are falsifiable. Superlatives ("10x", "ninja", skill %, trophy walls) trigger arrogance inference and invite auditing everything else. Source: formats.md §2 intro, §3.

## 1. Current state (checked 2026-12-12)

| Field | Now | Problem |
|---|---|---|
| Bio | `Pacing the frontier one "PLEASE JUST FIX" at a time...` | Funny to peers, reads unprofessional/junior to a client screenshot. Wastes the one line seen everywhere (comments, PRs). |
| Company | `Quokka AB` | Correct — keep. |
| Location | `Göteborg` | Correct — keep, optionally `Göteborg, Sweden` for non-Swedish readers. |
| Blog / email | empty | No contact path. See §7 decision. |
| README | Plain text since 2026-12-06 strip-back. Accurate, but reads as a flat paragraph + coursework list. Quokka mentioned once, org not linked, no structure, no "where to click". | Source: inventory.md §Existing profile README |
| Public repos (17) | Coursework 2022–2024, `C`, `Timeguessr-Tracker`, profile repo. Stars 0–2. | Pinning these as headline work says "student". They are background, dated as such. |
| Strong side work | Neon Sumi (**dead/dormant** — Daniel 2026-12-12), knut (**frozen only**), stampla, genealogy site, everything-music — **all private** on GitHub today. | Cannot pin/link as public proof; dead/frozen repos must not headline (§5). No live public flagship exists today — newest public work is `Timeguessr-Tracker` (2025-09). |
| Quokka AB org (`Quokka-AB`) | 0 public repos, membership not public, blog `quokka.se`. | Correct professionally — but the profile must *name and link* it, or a cold visitor connects "Quokka" in company field to nothing. |

History that constrains this plan: Oct 2026 runs were redesigned repeatedly; Daniel rejected animated/multi-panel imagery as "too many things moving, dizzying". **Still, text-first is settled. Do not relitigate animation.**

## 2. Approaches considered

### A — Consultancy-anchored (recommended)
Quokka front and centre (bio names it, README line 2 links org + quokka.se), personal repos presented honestly as *side projects where I prototype and explore*, coursework dated and demoted to one line. Pins only when a repo is public and finished (§5).
Trade-off: peak credibility with clients/hiring; peers see a consultant profile, which is accurate. Least "OSS persona" glamour — because that isn't the real shape of the work.

### B — Developer-peer / OSS-first
Lead with Neon Sumi + knut as flagship builds, Quokka as a small footer line.
Trade-off: strongest peer signal, weakest client signal — and it *requires* flipping private repos public first, plus it misrepresents where most work actually happens (Quokka org). Rejected as primary; its pin discipline is kept inside A.

### C — Conservative CV
Bio (c) from formats.md, README = role + stack table + contact only. No side projects, no human line.
Trade-off: maximally safe, minimally memorable, and throws away the actual differentiator (see §4 signature). Kept only as fallback if Daniel wants zero personal surface.

**Pick: A.** It is the only approach that is true about where the work is, safe in a client screenshot, and still distinctive.

## 3. Sidebar fields (final wording)

Bio limit 160 chars. Company and bio are separate fields — company already says `Quokka AB`, so the bio should not waste chars repeating the legal name unless it needs the anchor in comments (it appears everywhere, company doesn't always).

| Option | Text | Chars | Verdict |
|---|---|---|---|
| A1 (pick) | `Innovation developer at Quokka in Gothenburg — LLM pipelines in TypeScript/Python on Azure.` | 91 | Names employer + place + work + stack. Works in a PR comment, a tender screenshot, and a recruiter shortlist. "Innovation developer" is the real title already in the README. |
| A2 | `Software developer based in Gothenburg. Focus: LLM pipelines, TypeScript/Python and Azure at a consultancy.` | 107 | Most conservative (formats.md (c)). Use if "innovation developer" feels insider to clients. |
| A3 | `Gothenburg developer building LLM pipelines in TypeScript/Python on Azure — mostly curious, learning in public.` | 111 | Warmest peer version. Risk: "learning in public" reads junior to clients. Not default; warmth belongs in README §6 line, not the bio. |

Retire the "PLEASE JUST FIX" bio to… nowhere public. It survives fine in commit humour; the bio seen by clients is not the place. Proposal — Daniel's taste call, §7.

- Company: `Quokka AB` (unchanged)
- Location: `Göteborg, Sweden` (proposal — non-Swedish readers parse it instantly; `Göteborg` alone is fine for Swedes)
- Blog: decision §7 — `https://quokka.se` if work-contact is the intent, empty if not. Never a placeholder.

## 4. README skeleton — copy-ready draft

Text only. No images, widgets, stats cards, animated anything. Every claim tagged `Source:` to D1 evidence.

```markdown
I'm an innovation developer at [Quokka](https://github.com/Quokka-AB) in Gothenburg.
I build LLM pipelines — multi-stage prompts, parallel model calls, structured output —
in TypeScript and Python, on Azure.          Source: inventory.md Evidence row 1

## Now

- Day work: LLM pipelines and the products around them, in private repos in the
  Quokka AB organisation.                            Source: Daniel 2026-12-12 + README.md:1-4
- Side projects run private (below); public repos here are finished experiments
  and older coursework, dated as such.               Source: inventory.md snapshot 2026-12-12

## How I work

- Systems over reminders: if a preference matters, it becomes a spec, a checklist or a
  test that fails the build. Starting is cheap; finishing is what I build systems for.
- Confidence capped at the evidence: claims dated and sourced — or my own drafts, marked
  as such — and nothing invented where a fact should be.
- Private by default: client work, personal data and half-finished ideas stay out of git,
  and nothing goes public without my say-so.
                                                     Source: local working-style documents + repo skim notes (local evidence files, not published)

## Stack

| Area | Tools |
|---|---|
| Day-to-day | TypeScript, Python |
| AI / cloud | Azure OpenAI, Microsoft Foundry, Bicep, Langfuse |
| Tooling | GitHub Actions, Claude Code |
                                                     Source: README.md:8-9 (self-claim, already public)

## Side projects

- **knut** — a small diagram engine: DSL → JSON → lint → layout → SVG. Frozen.   Source: inventory.md Proof §2; Daniel 2026-12-12 (frozen)
- **Utgrävningen** — one-file genealogy site; every fact graded by how well it is sourced.
                                                     Source: inventory.md Proof §3 (method only, never facts/site)

Earlier: Neon Sumi — a Claude Code status line/cockpit (MIT intent, now dormant).
                                                     Source: inventory.md Proof §1; Daniel 2026-12-12 (dead/dormant)

Most of my day work is private (Quokka client projects). Public repos here are side
projects, open-source tooling and older coursework (IT-högskolan, AI/ML 2022–2024).
                                                     Source: README.md:4,22-28; formats.md Pattern 6

Off the clock: drums with GOYA — played and recorded since about 2009. I build small
tools for our recordings, mixes and site.
                                                     Source: README.md:6 + personality-local.md Music row (everything-music CLAUDE.md L1-3; local working-style notes)
```

### The signature (the subtle standout)

Daniel's recurring creative move across unrelated projects is **provenance discipline**: genealogy facts carry a grade + source; stampla refuses to deploy if a path/link leaks; knut's layout is byte-identical with golden tests; Neon Sumi docs render from fixtures only, never real machine state. Source: inventory.md Skim notes.

That is a real, evidenced, non-cocky differentiator, and it transfers directly to LLM work (structured output, evals, leak-checks) without claiming product metrics. "How I work" above names it in plain words instead of a slogan. This — not decoration — is what a peer remembers and a client trusts: *this person makes outputs checkable and keeps private things private.*

Second signature, text pipeline (still, no image):
`prompt → parallel model calls → structured output → eval` — one mono line under the opening paragraph, if Daniel likes it. Proposal, not required.

## 5. Pinned repos — the honest sequence

GitHub pins: max 6, only public repos you own/contributed to recently. Today the five strongest proof points are **private**, so pinning coursework now would mislabel the profile. Order of operations:

1. **Quokka AB org is not pinnable proof** (0 public repos, private membership) — linked in README line 1 instead. That link *is* the pointer; do not apologise for it.
2. **Neon Sumi is dead/dormant — do not resurrect it for a pin** (Daniel, 2026-12-12). No flip-to-public campaign, no headline. One "Earlier:" line in the README (§4) is enough; its MIT/demo surface stays a historical footnote. Check: `gh api repos/Danneftw1/neon-sumi` last pushed 2026-10-30.
3. **knut is frozen — specimen only, if ever published.** Either leave private/unlinked (default), or publish once with licence + README explicitly labelled frozen/archived. Never present as current work. Check: `gh api repos/Danneftw1/knut` last pushed 2026-10-28.
4. **Genealogy / stampla / everything-music — stay private.** Describe the *method* in README (§4) without linking repos, facts, data, or the password-gated sites. Their evidence value is the working habit, not a click.
5. **Pins today: none.** No live public flagship exists (newest public: profile repo, then `Timeguessr-Tracker` 2025-09). Pinning coursework or dead/frozen repos to fill the grid mislabels the profile. First pin waits for the next finished public build; cap 3–4 when that happens, matched 1:1 to README. `navet` is active but private — same rule, no pin.

## 6. Visual and formatting rules (binding for implementation)

- Still page. Zero animation, zero GIFs, zero typing/snake/stat widgets (Oct lesson; formats.md §3).
- `##` headings only, ≤3-line paragraphs, generous whitespace. One 2-column stack table max (mobile scrolls wide tables).
- No emoji wall, no skill-percentage bars, no badge/trophy walls, no centred HTML, no coloured text.
- If an image is ever added later: `<picture>` light/dark pair + alt text, narrow, static — and Daniel approves it first. Default: none. Text adapts to both themes for free.
- Preview before shipping: logged-out, light, dark, phone width. Click every link.
- Achievements/contribution graph: leave GitHub's defaults alone. Ambient evidence, never quoted as credentials.

## 7. Decisions only Daniel can make (taste / public)

1. Bio A1 vs A2 (§3) — and retiring "PLEASE JUST FIX" from the bio.
2. Location `Göteborg, Sweden` vs `Göteborg`.
3. Blog field: `quokka.se` or empty.
4. Publish frozen `knut` as a labelled specimen, or keep private? (Neon Sumi: settled — dead, no resurrection, §5.)
5. Contact path: no LinkedIn (settled Oct), no public email on file — README ends at org link + GitHub, or add an email Daniel actually answers?
6. The mono pipeline line (§4 signature 2) in or out?

Everything else above is decided and written down; implementation follows it without re-asking.

## 8. Implementation checklist (later, on Daniel's go)

- [ ] Bio/company/location/blog per §3/§7 via `gh api` or UI (no neon-sumi flip — dead, §5)
- [ ] README PR on `Danneftw1/Danneftw1` using §4 draft; `node tools/check-readme.mjs` green if it still exists
- [ ] Pins per §5 sequence
- [ ] Screenshots light/dark/mobile in PR; Daniel merges (public profile — never auto-merge)
- [ ] Ledger line (navet) after merge

## 9. Explicitly not claimed

Client names or metrics, user counts, "open source" for any private repo, DrumbBrain as a product (Phase-00 research, no code — Source: inventory.md), genealogy facts/site, stampla data, band/private audio, config-machine state, anchor as released/shared. Full list: inventory.md `## Do not claim / sensitive`.
