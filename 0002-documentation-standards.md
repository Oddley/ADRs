# ADR-0002: Documentation Standards

**Status:** Accepted
**Date:** 2026-05-20 (originally authored), adapted for general use
**Deciders:** Branden, Claude

## Context

This project is built collaboratively with an AI agent. Most project files will be read by the AI — repeatedly, across sessions, as part of working context — and rarely by a human directly. Some files are read primarily by humans. Both kinds of reading have costs (attention, compute, context, time), and the right structure for each is different.

Audience, locality, and concision are the levers. This ADR sets the standards.

## Decision

### 1. Documentation has an audience

Every project document is classified by primary audience:

- **Human-first** — written for humans to read directly. The audience must be specified or knowable from context. If neither is true, ask before writing.
- **AI-first** — written primarily for the AI agent. Humans are a far-distant secondary audience and will most often interact with this material through the agent, not directly.

### 2. Default audience: AI-first

Unless explicitly marked human-first, project files default to AI-first. This covers:

- ADRs
- Code and code comments
- The project rule file (e.g. `CLAUDE.md`) and other project rule files
- Plan documents, status docs, design notes
- Anything in `Docs/` not flagged otherwise

Human-first documents carry an explicit marker. Three forms, in order of preference:

1. **Folder convention.** Documents under `Docs/human-first/` are human-first by location. Default to placing human-first content here. Anything in this folder inherits human-first standards (audience known, inverted pyramid applied).
2. **Filename.** A name that signals audience when the doc lives outside the folder (e.g., a root-level `README.md` aimed at a public audience).
3. **Intro paragraph.** An explicit "Intended audience: X" line near the top of the file.

When in doubt, use the folder.

### 3. Human-first standard: inverted pyramid

Human-first writing follows the [inverted pyramid](https://en.wikipedia.org/wiki/Inverted_pyramid_(journalism)) — most important information first, progressively more detail further down. The reader may stop at any point; reward attention as early as possible.

This is strict. If a concept resists this shape, the concept isn't yet clear enough — ask questions or restructure until it does.

### 4. AI-first standard: locality and logical organization

The equivalent discipline for AI-first writing: **documentation lives close to what it describes, and files are organized so the relevant doc is findable without loading the whole project.**

Concrete forms:
- Doc that explains a module sits in or next to that module.
- Doc that explains a decision sits in the ADR index.
- Doc that explains a plan sits next to the plan it's about.
- File / directory structure encodes meaning. Folder names announce what's inside; file naming carries information about role and scope.

Locality reduces context cost for the AI (less to load to answer a query) and cognitive cost for the occasional human (less to wade through).

### 5. Both audiences: concise by default

Conciseness costs more to author and less to read. Lifetime cost — compute, context, human attention — favors the second. *"I would have written a shorter letter, but I did not have the time"* is the operating principle.

When a document grows beyond what its job requires, the fix is to **extract subordinate details to their own document** rather than padding the original. The primary doc says what's load-bearing; the secondary doc holds the depth.

### 6. Code comments are AI-first documentation

Comments default to AI-first locality (live with the code they describe) and AI-first concision (don't say what the code already says). Comments should explain *why*, not *what* — the non-obvious reason a piece of code is the way it is. If the comment restates the code or the function name, delete it.

## Reasons

### Why inverted pyramid for humans

Attention is the constraint. A reader who stops at the first paragraph should still walk away with the most important thing. A reader who reads the whole document should find depth waiting at the bottom. The pyramid shape makes both reading modes efficient.

### Why locality for AI

Context windows are finite and reloaded per session. An AI answering a question about module X needs to load files that mention X — locality means those files are *near* X, not scattered across the project. The same principle helps the rare human reader: structure-as-index is faster than text-as-index.

### Why concision is a discipline, not an instinct

Both default writers — models trained on internet text, and humans writing under time pressure — produce longer-than-necessary output. Conciseness has to be applied as a pass, not assumed as a baseline. A future skill ("shorterizer" or similar) may automate the "can I say this with less?" pass; until then, the discipline is manual.

### Why audience matters more than format

The same content might land as a tight checklist for AI consumption and a narrative explainer for human consumption. The right shape depends on who's reading, not on what's being said. Picking the audience first prevents writing something that serves neither well.

## Consequences

### Defaults

Treat all existing and future project files as AI-first unless they say otherwise. The collaboration-norms ADR is AI-first. This ADR is AI-first. The project rule file is AI-first.

### Writing a new doc

- If human-first: confirm the audience (or ask). Apply inverted pyramid strictly.
- If AI-first: place the doc next to what it documents. Keep file and folder structure expressive of meaning.
- Either way: write concisely. If "and also here's a lot of additional details" starts to emerge, extract the details to a subordinate document and link.

### Updating an existing doc

- Audit length. If the doc has grown past its purpose, extract or trim before adding more.
- Audit location. If the doc has drifted from what it documents, move it.

### Code comments

- Default to no comment.
- Write a comment when the *why* is non-obvious — a hidden constraint, a workaround, a surprising invariant.
- Never write a comment that restates what the code says.

### Future work

A "shorterizer" pass — a skill or repeatable check that asks "can the same content land with simpler structure, shorter sentences, less embellishment?" — is open as future work. Author on the second concrete instance of needing it.

## See Also

- [Inverted pyramid (Wikipedia)](https://en.wikipedia.org/wiki/Inverted_pyramid_(journalism)) — the human-first standard.
- ADR-0001 — collaboration norms; establishes who the AI agent is and how it works with the human, which is why AI-first defaults make sense.
