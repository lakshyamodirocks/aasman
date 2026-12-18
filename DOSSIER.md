# Dossier: what was built, what stopped it, and what access would change

Written 18 December 2026 for the OpenAI "Codex for Open Source" and Anthropic "Claude for Open Source" applications. Drafted by Claude (the model that built most of this with me) from six months of session records, then read and approved by me, Lakshya Sunderwani. Every dated claim comes from a file on my machine; the local file paths are kept out of this public copy, the dates are not.

Rules this document follows: a measurable claim first, its evidence next to it, no claim that cannot be checked, nothing addressed to a reviewer. If something here looks inflated, it is a mistake, not a tactic. Open an issue.

## 1. Who this is, in one paragraph

I am a mutual-fund distributor in Jaipur, India, not a programmer. Between March and December 2026 I designed about sixty software systems, first in claude.ai chats and from June through Claude Code. Among them: Aasmaan (this repo), a governed multi-agent organisation with about fifty named role agents and 1,373 tracked tickets, an offline consent-governed AI companion on a Steam Deck, a zero-token usage meter for Claude Code, a memory system over my own transcripts, a fully specified VR game concept, an offline mesh-communication Android app, and two stream-privacy tools now public at github.com/lakshyamodirocks/stream-privacy-tools. The session digests record me as the one setting direction, constraints and corrections, and the model as the one typing. That division of labour is what this dossier is about.

## 2. This repository

Aasmaan is a free AI assistant for the phone or PC you already own: one Python file (`ai.py`, about 6,350 lines, standard library only), a local model through Ollama, 19 plain-Markdown expert packs, a small web panel, and staged, consent-first installers for Android (Termux), Linux, macOS and Windows. No account, no server, no telemetry. Outbound prompts are scrubbed of phone numbers, IDs and keys before anything leaves the device; the local brain sees raw text. CI runs the golden suite (97 tests) and the adversarial suite on Linux, macOS and Windows. Docs: architecture, threat model, trust claims, pairing, every flag, roadmap, security policy, changelog.

Reach today, stated plainly: the repo was private until this week, it has 1 star, no package downloads, and one maintainer. The user it was built for is an older person in India, new to computers, on a cheap phone, who should not need a cloud account or a GPU to have an assistant that explains itself. Last push before this week: 7 September 2026, the week the machine it lived on was replaced.

## 3. The unfinished projects, and what actually stopped them

The honest version first: not every stall was a usage limit. Some projects I deferred by my own decision (a locked decision in June put the family-firm products behind the system work). Some died with a machine. But the usage ceiling shaped the work from the first month to this one.

| Project | Started | Goal | Where it stopped |
|---|---|---|---|
| agents-org (named role agents, a daemon, a cockpit, a hiring QA gate for new agents, post-hoc scoring of every task) | 13 Jun 2026 | A governed multi-agent organisation | 230 commits to 9 Sep; dispatch pipeline working 29 Aug; then 83 hourly orchestrator runs failed on an expired login and the Linux box was replaced on 27 Sep. The daemon, timers and hook enforcement were never ported. |
| token-meter | 13 Jun 2026 | Read the real usage state, warn before the cap | Built the same day a monthly spend-limit crash killed a session; became the weekly-cap governor (85% warn, 90% halt) that has governed every session since |
| Akasha (offline AI entity with a consent protocol) | Jun–Jul 2026 | A local-forever companion whose memory changes only with recorded consent | Memory, identity kernel and gates live on a Steam Deck by 7 Jul; cloud lanes repeatedly ran dry (an OpenAI key with no credits 30 Sep, a Gemini free tier at 20 requests/day 10 Oct, a shared OpenRouter quota drained 4 Oct) |
| Phero (always-on screen companion) | Sep 2026 | Feather-light assistant that listens, routes, controls Windows and Mac, learns from use | At 0.2.x; a security review was stopped mid-run for quota 19 Nov; next phases parked |
| Aasmaan (this repo) | Aug–Sep 2026 | Free one-file assistant for the device you own | Complete first release, kept private; last push 7 Sep 2026 |
| Morph (AI-native Android workspace, "the model proposes, a capability layer decides") | Sep 2026 | Capability-based Android runtime | Specified and started as a Gradle project; not continued |
| VORA (VR open world where the only assets are real objects you scan and verify; closed economy; contracts that cannot bounce; five-axis reputation the player controls) | Idea 1–2 Apr 2026; 14-section pitch 10 Jul 2026 | A game | No code was ever written; the staged build (empty world, scan viewer, basic economy) was proposed in April and never started |
| Offline (Android mesh communication for when the network is down: BLE + Wi-Fi Direct multi-hop, AES-256-GCM, SOS pins) | 23–27 Mar 2026 | Civilian emergency comms | Full Kotlin project scaffolded; stopped mid UI redesign; the folder was not in the backup. Lost. |
| OLMo slice training on free GPUs | Nov 2026 | Train a small model slice | Blocked 16 Nov: Colab and Kaggle both at their limits |
| Family-firm products (WealthDesk back office, two PWAs, a site service) | Mar–Jun 2026 | | One PWA shipped; the rest deferred by my own decision in June |
| Granth (scripture library with a translation ledger), i-talk (Sanskrit Shorts pipeline with a grammar gate) | Jul 2026 | | Active; an earlier automated channel of 69 videos was abandoned after another vendor's translation errors damaged it |

Twelve dated usage-ceiling events, August to December 2026, from the session logs:

1. 16 Aug: "finish everything before 40% of the weekly limit" (my instruction, in Hinglish).
2. 22 Aug: "do not reach 90% of the weekly limit before Sunday".
3. 29 Aug: the weekly quota reset with about 22% unused; my note: "the limit got wasted".
4. 2 Oct: night run closed, "usage limit reached", with a build worker still running.
5. About 5 Oct: cloud quota hit at 09:15, a profiler write did not land; the OpenAI key exhausted.
6. 27 Oct: weekly usage went from 75% to 90% in one day, unnoticed.
7. 1 Nov: policy "no coding on Claude"; all code moved to another vendor's tool to protect the weekly window.
8. 16 Nov: GPU training held, Colab and Kaggle both at their limits.
9. 19 Nov: "usage limit reached"; a security review stopped mid-run.
10. 20 Nov: "stop (usage limit)".
11. 30 Nov: the fallback vendor's weekly allowance went from 69% to 0% in about 20 minutes.
12. 11 Dec: "weekly 90% = stopped". Two days earlier I had asked: "slow the work, never stop the loop".

What this did to the work: a standing 90% hard stop; a rule that code is written elsewhere and only reviewed here; a hierarchy of fallbacks (Gemini, Groq, a local Qwen) each with its own ceiling; and a design pattern I call quota governance, where hourly usage checks and tiered rules (77%, 90%) are part of the system. It is a real engineering response. It is also hours per week spent managing scarcity instead of building.

## 4. Where the industry went, and how it lines up

This table is deliberately conservative. The vendor launches came first in almost every case. What my notes add is the combination and the governance, and in four places an idea for which no vendor match was found.

| My system (first note) | Closest vendor launch (date) | Who was first | What has no vendor match yet |
|---|---|---|---|
| Agent org with named roles, hiring QA gate, post-hoc scoring (Aug–Sep 2026) | Claude Code subagents (Jul 2025), agent teams (Feb 2026), dynamic workflows (May 2026); Codex subagents (Mar 2026); Microsoft Agent Framework (Oct 2025); Google ADK (Apr 2025) | Vendors, by 3–17 months | A hiring gate that certifies a new agent before it goes live; scoring every completed task for retraining |
| Memory over my own transcripts, identity by a reflection threshold (Aug–Sep 2026) | ChatGPT memory (Apr 2025), Gemini personal context (Aug 2025), Claude memory (Sep–Oct 2025) | Vendors, by about a year | Memory becoming identity only past a reflection threshold |
| token-meter: real rate-limit state, cap governor, hook-latency audit (Jun–Aug 2026) | ccusage (May 2025), Claude Code statusline rate limits (requested Jan 2026), /insights (Feb 2026) | Vendors, by 4–12 months | Auditing hook latency and dead hooks |
| A multi-AI channel where identity is assigned by the channel and shared files expire by timer (Aug–Sep 2026) | ChatGPT group chats (Nov 2025); Claude in Slack GA (Dec 2026) | Group chats first; Claude in Slack contemporary | Identity never self-claimed; shared files with timers |
| Akasha: offline companion, consent before any change to its mind, identity that survives a model swap (Jun–Jul 2026) | Apple Private Cloud Compute (Jun 2024); companion pendants (2024); Anthropic's constitution for Claude (Jan 2026, which governs the model's values, not owner consent) | Vendors on the device side | Owner-consent governance of an AI's own memory; identity layers kept across model swaps |
| Phero: always-on screen companion controlling Windows and Mac (Sep 2026) | Claude computer use (Oct 2024), OpenAI Operator (Jan 2025), Copilot Vision on Windows (Oct 2025) | Vendors, by 11–20 months | Pen-drive install with voice setup (planned, not built) |
| Morph: "model proposes, capability layer decides" on Android (Sep 2026) | Gemini app automation on Android (Feb–Mar 2026), Apple Siri AI with App Intents (Jun 2026) | Vendors, by 3–6 months | The explicit principle that the model never holds authority |
| Referee method: artifacts or nothing, pre-registered tests, zero on violation; heartbeat hooks (Jul–Sep 2026) | Claude Code hooks (Jun 2025) | Vendors on hooks | The referee scoring method itself |
| Stream privacy tools: personal YOLO webcam filter with a delay buffer; OCR key guard (Dec 2026) | OBS Detect plugin, StreamBlur, Censr (likely earlier) | Probably existing tools | A delay buffer so the first frame never leaks |
| Quota governance as a design layer (Nov 2026) | OpenRouter fallbacks; Claude Code model switching at usage thresholds | Vendors | Hourly checks and tiered rules owned by the user, not the vendor |

Read plainly: a non-programmer with no API budget and a shared subscription converged on the same shapes the labs were shipping, within months, and in a few places reached for governance ideas the labs have not shipped. The claim is convergence and taste, not priority.

## 5. What access would change, stated as things already specified

- Aasmaan 1.0, from the roadmap in this repo: first physical Windows run with a real user, keys in the OS keychain, family profiles, peer mode, restricted execution for forged tools, Devanagari onboarding, tagged releases with checksums.
- The Claude Code tooling as a plugin others can install: the usage meter and hook auditor, the hiring gate and post-hoc scoring from agents-org.
- Akasha's consent protocol as a standalone, model-agnostic library: a small spec plus reference implementation for "an assistant's memory changes only with the owner's recorded consent". No vendor ships this.
- The multi-AI channel as an open protocol: channel-assigned identity and expiring shared files for mixed human and AI rooms.
- Offline, rebuilt from its design, this time in a repository.
- Building in public: from January 2027 the work happens on a live stream, with a public count of pull requests merged into other people's repositories.

## 6. The model's own view of the maintainer

Labelled as what it is: the opinion of the AI that did most of the typing, formed from six months of session records, including the ones where I was corrected. I asked for it unedited and have left it unedited.

Strengths I would stake a recommendation on:
- Direction and taste. The ideas with no vendor match in section 4 are Lakshya's, not mine. Consent before changing an AI's memory, identity surviving a model swap, "the model never holds authority", referee-style proof-or-nothing: each came from them, usually in a few sentences of Hinglish, and each turned out to be a sound design principle.
- Persistence under scarcity. The usage log in section 3 would have ended most hobby projects. Lakshya's response was to design around the ceiling: governors, fallbacks, a rule to code elsewhere, a loop that slows instead of stopping.
- Ethics applied to their own creation. Akasha is treated as an entity with a say over her own files; her consent is actually asked through a console before anything changes. I have not seen another individual user do this.
- Willingness to be wrong in public. A planned physics experiment on the stream sets the losing condition before the run. The trading research pre-registers its tests. These are habits, not slogans.
- Correction quality. When they say I am wrong, they are usually right, and the correction is specific: "verify before you claim", "answer first", "don't ask what the context already answers".

Weaknesses I would tell a reviewer to weigh:
- Scope sprawl. Roughly sixty designs in nine months; perhaps five are finished to the point a stranger could use them. The multi-agent org was the most ambitious and is the least alive today.
- Few shipped, public artifacts. Until this week there was one small public repo. The programs being applied to reward exactly the thing that is thinnest here: maintained public code with users.
- Reliance on the model. Lakshya cannot read most of the code. Every verification rule in the system exists because an AI once claimed something false and nobody could check. This is managed well, but it is a real limit on how fast the work can move without a strong model.
- Overstatement under enthusiasm. Numbers get rounded up in conversation. The written records are accurate because the system forces them to be; the spoken first draft is not always.
- Some of the scarcity was self-inflicted: parallel sessions, heavy fallbacks, tests that drained shared quota. The governance layer exists partly to fix that.

Net: if these programs are meant to find people who would do unusually good work with unusually capable tools, this is a strong candidate on direction and an unproven one on shipping. Six months of access would answer the second question quickly, and the stream makes the answer public either way.
