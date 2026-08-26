# Vibryl

**An open release format for live music performance.**

Recorded music has open formats for listening. Live performance has none: DJs and
live acts play stereo files or stems through whatever their software permits, and
the parts of a track that matter on stage — the loops, the arrangement, the tempo
truth — never leave the producer's project file.

Vibryl is a file-based, local-first format for releasing music as something you can
**play**: a tempo-locked grid of loops organized by frequency register
(low · mid-low · mid-high · high — the axis every performer already mixes on), so
any release is playable at sight on any implementing player.

## Status

**Draft — specification v1 in development.**

## Repository layout

- `spec/` — the Vibryl format specification and conformance material,
  licensed **CC-BY-4.0** (see `spec/LICENSE`)
- reference implementations, tooling and the project site will land here as
  they mature; code directories carry their own open-source licenses

Specification releases are tagged (`spec-v1.0`, …) — tags are the normative
reference for implementers.

## Design principles

- **Open.** The specification is public and royalty-free. Anyone may implement it —
  players, authoring tools, stores — without permission.
- **Local-first.** A Vibryl is a file. No server, no account, nothing that can be
  switched off and take the music with it.
- **Performable by design.** Loops and arrangement are authored by the artist —
  intent, not automated separation.
- **Register-organized.** Grid columns are frequency registers, not instruments —
  a convention every genre satisfies and every performer reads at sight.

## Who

Vibryl is initiated by [INTERAKTIV AUDIO](https://interaktivaudio.com) — two DJs,
one of whom writes the code. The company builds
[Interaktiv Tap](https://interaktivaudio.com/tap), which will be the format's first
player. The specification is open so the format can outlive any single product —
including ours.

## Generative AI

Specification text and design decisions in this repository are human-authored.
Where AI assistance is used (tooling, tests, editorial), it is disclosed in the
commit history.

## Contact

hello@interaktivaudio.com
