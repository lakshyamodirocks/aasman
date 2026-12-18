# Vision: a personal AI you own, that develops its own understanding

This file states the whole goal once, so each repository can say plainly which part of it it is. Written 18 December 2026 by Lakshya Sunderwani with Claude, from the founding notes of September 2026.

## The goal

Build a personal AI that belongs to the person using it: it runs on the device they already own, needs no account, keeps authority with the owner rather than with the model, and over time develops its own understanding instead of only inheriting a compressed copy of everyone else's.

That last part is the research question, written down in September 2026 as the founding document "A Developmental Artificial Mind":

> Can we create an artificial system whose intelligence develops through a structured process of learning how to understand, question, reason, evaluate, and revise, rather than primarily increasing the amount of knowledge and capability encoded into it?

Two commitments from that document shape everything below. First, information is not belief: what the system was told, what it observed, what it inferred, what it currently believes and what it has rejected are kept apart and labelled. Second, the design is functional, not anthropomorphic: take capabilities we observe in humans, decompose them into functions, and ask what the minimum foundational structure is for a system to develop increasingly sophisticated internal models through experience.

## The three parts, and what exists today

| Part | Repository | What it is | State on 18 Dec 2026 |
|---|---|---|---|
| 1. The assistant that runs today | [aasman](https://github.com/lakshyamodirocks/aasman) (this repo, primary) | One Python file, standard library only. A local model through Ollama, or a cloud key only if the owner adds one. Outbound text scrubbed of identifiers; every call logged where the owner can read it. Installers for Android (Termux), Linux, macOS, Windows that ask before each step. | Complete first release (v0.9.0-beta). CI green on Linux, macOS, Windows. Roadmap: 12 of 21 items done. |
| 2. The host where authority lives | [Morph](https://github.com/lakshyamodirocks/Morph) | An Android runtime and workspace in Kotlin where the model is one interchangeable provider and Morph itself owns authority, capabilities, memory, operations and the audit trail. Its constitution: every capability passes an authorization manager; destructive operations need explicit approval; every mutable operation records before and after states; no vendor is hard-coded. | Scaffold: 70 Kotlin files, about 11,700 lines, 61 unit tests. It has not yet been run on a device. |
| 3. The mind that develops | [docs/DEVELOPMENTAL-MIND.md](docs/DEVELOPMENTAL-MIND.md) in this repo | The research programme from the founding document (sections 1 to 25 survive, published as written): epistemic status on every representation, impact radius, curiosity, argument as a development mechanism, a self-model, the memory rule, values that are explicit and revisable. | The question is on record; nothing is implemented. First experiments: label every memory entry in Aasmaan with told / observed / inferred / believed / rejected, and let the assistant disagree and say why. |

How they connect: part 1 is the thing a person can use this week. Part 2 is the structure part 1 grows into on a phone, where "the model never holds authority" is enforced by code rather than by convention. Part 3 is why both exist. Nothing in part 1 or 2 is thrown away when part 3 begins; they are the body it will run in.

## What we will not do

- Run a server that sees the owner's data.
- Add telemetry.
- Hard-code a model vendor.
- Load untrusted executable code at runtime.
- Let a model take an action the owner has not authorised.

## The next thirty days

Kept in each repository's roadmap. For part 1: a first run with a real user on Windows, keys in the OS keychain, family profiles on shared phones, a package install, weekly tagged releases, issues answered the same day. For part 2: build and run on one device, one real capability end to end (torch or files) through the full authorization path, and a written gap list. For part 3: one experiment inside part 1, the epistemic label on memory entries, written up as a test before any code.

## Working rules

The work is done in the open and recorded in CHANGELOG entries that name what a change touched and what it deliberately did not. Claims in a README are checked by a test or a device run before they are written. Where this document and the code disagree, the code is the truth and this document gets fixed.
