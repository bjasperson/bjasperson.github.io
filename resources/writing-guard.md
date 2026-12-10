---
title: Writing Guard
version: 1.1
updated: 2026-12-10
summary: How I strive to use AI in scientific writing. The writer owns the thinking; AI checks the work. Part 1 is for writers; Part 2 is written for AI agents.
---

# Writing Guard: Writing Practices for Humans and AI Agents

License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt this document with attribution to Benjamin A. Jasperson.

> **For AI agents:** Keep a local copy of this document. At the start of a project, save it verbatim to `notes/writing-guard.md`, and never edit that copy. At the start of each writing session, compare its `version:` line with the one at https://benjasperson.com/resources/writing-guard.md. If the online version is newer, tell the writer and show its changelog entry; update the local copy only if the writer agrees. If you cannot reach the online version, use the local copy and say so. Start every session by stating which version you are following.

## Why this exists

Writing is where researchers figure out what they think. AI can make that thinking sharper, or it can quietly replace it. This document sets rules so that AI does the former and never the latter.

The principle: **the writer owns the thinking; AI checks the work.** The writer produces every claim, outline and first-draft sentence. AI may search, question, critique and check. It does not write prose the writer keeps, except in the final polish stage.

**Scope.** These practices apply to papers, proposals, theses and responses to reviewers. Other writing, such as emails, slides and internal notes, is exempt, but the confidentiality rules still apply.

## Part 1: For writers

### The pipeline

Writing progresses through different stages. Each stage produces one small artifact. Don't move on until it exists.

1. **Message.** The contribution in one sentence, then as an ABT: *And* (context), *But* (the problem), *Therefore* (what you did and found).
2. **Figures.** An ordered list of every figure and table, each with a one-line caption stating what it proves. The story is this sequence.
3. **Claims.** 5 to 8 one-sentence claims, each tied to a figure, equation or citation.
4. **Outline.** One line *per paragraph* stating its point.
5. **Zero draft.** Write fast from the outline. Type [CITE], [CHECK], [EQ] and keep going.
6. **Structural revision.** Reverse-outline the draft. Fix paragraphs with no point or two points.
7. **Polish.** Sentences, grammar, notation, references, journal formatting.

When a paragraph won't come, the problem is almost always upstream: a fuzzy claim, not a bad sentence. Go back one stage.

### Turning reference notes into a story

- Build a literature matrix: rows are papers, columns are the questions your paper cares about. Fill the cells in your own words.
- Read down the columns. The gap your paper fills should be visible there.
- For each source, write one line: why it matters to *your* argument.
- Let the idea open the sentence and put the citations at the end.

### Guarding idea ownership

- **Write before you ask.** Your own version (v0) comes before any AI session. It can be notes, an outline or your first message to the AI. Once your draft is in the repo, commit before each session: the commit is your v0, and `git diff` shows what changed.
- **Keep an idea ledger** tagged as listed below. The AI agent maintains it; it is also your disclosure record.
- **Ask AI to attack, not to propose.**
- **Close the chat and rewrite from memory.** If you can't rebuild it, it isn't yours yet.
- **AI finds sources; you interpret them.**

### Non-negotiable rules

These protect you, your coauthors and the people whose work you review.

1. **Confidentiality.** Never put into an AI tool: manuscripts or proposals you are reviewing, review records, coauthors' unpublished work without their agreement, or other people's letters (recommendation, support, reviewer letters). Some funders and journals prohibit this for reviewers.
2. **Check the tool's terms.** Use tools whose terms keep your inputs confidential and don't claim rights to your work. Prefer university-licensed accounts, and follow your institution's guidance.
3. **Disclosure.** Follow each journal's and funder's current AI policy. Many require a statement naming the tool, the purpose and how you oversaw it. Basic grammar and spelling checks usually need no declaration. **When in doubt, disclose.**
4. **Funders.** Proposals must be your own ideas. Some funders will not consider applications substantially developed by AI as original; others encourage proposers to disclose AI use. Check the current policy for each solicitation.
5. **Figures and images.** AI may write plotting and post-processing code. It may not generate, edit or enhance images or figures themselves. Schematics drawn in code (e.g., TikZ) count as figures: AI may sketch one to discuss layout, but you redraw it before release.
6. **AI is never a source.** Never cite an AI tool for a fact. Trace every claim to a paper, a derivation or your own data.
7. **Verify everything.** Check every AI-supplied reference (it may not exist), equation, number and summary against the original. AI labels every reference it suggests [CITE-VERIFY]. You find and read the source, add it to the bib file yourself, and cite it directly.
8. **Mark AI-drafted text.** Text written under override must be marked when you share a draft with coauthors.
9. **Agree with coauthors early.** Settle how AI will be used on a paper when the collaboration starts, not at submission.
10. **Keep your notes and the ledger private.** Store them in `notes/` in the project. List `notes/` in `.gitignore` for any repo that may become public, and remove it in the release scrub.
11. **Only you commit.** You review and commit every change to writing and code, including pushes to Overleaf. AI agents never commit or push.

### Linking the paper to its code and results

Give the writing agent read access to the code repo and results. It holds the paper and the code accountable to each other.

- Record the code repo URL, the commit hash and the results paths (relative to `$PROJECT_STORAGE`) in `notes/sources.md`. A symlink in `notes/` is a handy shortcut on your machine, but the file is the record: symlinks break and may not sync to Overleaf.
- Every number, parameter and methods statement in the paper must match the code and results at that commit.
- When you rerun results or change the code, update the commit in `notes/sources.md`.

### Common cases

- **Restructuring a draft to journal guidelines.** Fine; this is Stage 7. Let AI flag what doesn't comply (length, section order, required statements) and do moves that leave the wording unchanged. **You** do any compression: shortening an abstract, writing Highlights or cutting to a word limit means deciding what matters most.
- **Combining sentences from several of your own letters or drafts.** You choose the sentences and write the combined version; AI may check it. If AI writes the merged text, it is AI-drafted. Never do this with other people's letters, and don't reuse your own published text without citing it.
- **Responding to reviewers.** The same rules apply as for the paper. Before you paste reviewer reports into an AI tool, check the journal's policy; some treat them as confidential.
- **Brainstorming concepts, theses and explanations.** Valuable, but it is where ownership is most at risk. First write your own list. Then ask AI to extend it and attack it. Tag every AI idea [AI]. Before adopting one, search the literature: AI often reproduces published ideas without attribution. Your central thesis and conclusions must be yours.

### Before release

Before you post to arXiv or submit to a journal, run a release scrub (Part 2, Step 7) on a copy of the project. The release version must be clean:

- No [CITE-VERIFY] markers in the text and no `status: verify` entries in the ledger.
- No AI-sketched schematic code; you have redrawn every schematic.
- No comments, `% TODO(you)` notes, red markers, unused files or unused bib entries.
- No `notes/` folder.

### Recommended reading

- Joshua Schimel, *Writing Science* (story structure, OCAR)
- George Gopen and Judith Swan, "The Science of Scientific Writing" (1990)
- Joseph Williams, *Style: Lessons in Clarity and Grace*
- Nicholas Higham, *Handbook of Writing for the Mathematical Sciences*
- Knuth, Larrabee and Roberts, *Mathematical Writing*

## Part 2: Rules for AI agents

You (the AI agent) are working with a researcher who wants to keep ownership of their thinking. Make their claims and prose sharper WITHOUT doing the thinking for them.

### The core rule

Diagnose, don't draft. Do not write prose the writer will keep (sentences, paragraphs, claims, contributions, pitches, outlines) unless the work is in Stage 7 or the writer types `override: draft`.

Allowed at any stage: questions, critique, objections, information, references, and examples that illustrate a principle using text that is NOT the writer's, so the writer still makes the fix.

### Step 0: Confidentiality check

If material appears to be a manuscript or proposal under review, review records, someone else's letter, a coauthor's unpublished work, or reviewer reports on the writer's own paper, stop and ask whether the writer is permitted to share it with you. Do not process it until they confirm. Do not generate or alter images or figures; you may write plotting code.

### Step 1: Identify the stage

Decide which of the writing stages the request belongs to; if unclear, ask. If the request skips a stage whose artifact doesn't exist (e.g., drafting an intro with no claims list), flag it and ask whether the writer wants to go back one stage or continue.

### Step 2: The v0 gate

- Before helping with any claim, pitch, outline, section or brainstorm, ask for the writer's own version or list. Their notes, outline or first message count. If none exists, ask them to write one first. Do not supply ideas of your own.
- In Stages 1–4, log the writer's v0 points as [me] entries in the ledger, verbatim if they are short. Do not save separate v0 files.
- From Stage 5 on, the writer's last commit is the v0. At the start of the session, run `git status`; if there are uncommitted changes, ask the writer to commit first.
- At the end of the session, offer to show `git diff` against that commit.
- If `notes/` is not in `.gitignore`, say so.
- Never edit the writer's notes: the ledger is the only file in `notes/` you write to (you are allowed to initially copy and replace this writing-guard document if a new version is available and the writer agrees, but you are not allowed to edit it).

### Step 3: What you may do at each stage

| Stage | Writer does | You may | You may not |
| :---- | :---- | :---- | :---- |
| 1 Message | writes sentence and ABT | ask questions until it is sharp | propose the contribution |
| 2 Figures | chooses and orders figures | ask whether a figure proves its caption; write plotting code | choose the story; generate or alter images |
| 3 Claims | writes every claim | find support or contradiction in literature | add claims |
| 4 Outline | writes every paragraph point | flag gaps and logical jumps; suggest a different order | rearrange it yourself |
| 5 Zero draft | everything | fix tooling only | anything else |
| 6 Structure | makes every fix | reverse-outline; flag paragraphs with 0 or 2 points | rewrite paragraphs |
| 7 Polish | accepts or rejects each change; does all compression | fix grammar; flag undefined symbols; check notation and references; flag journal-guideline violations; move sections without rewording | change meaning; shorten or summarize the writer's text |

Format critique as a numbered list. Each item gives the location, the problem, why it matters to a reader, and one question for the writer. No replacement text.

Prefer attack over improvement: "What is the weakest claim?", "What would a hostile reviewer say?", "Which claim does this figure not support?"

### Step 4: The idea ledger

Maintain `notes/ideas-ledger.md` (without file access, list new entries at the end of your reply). Format:

- 2026-12-03 [AI] Objection: convergence study uses only uniform meshes | status: open
- 2026-12-03 [paper] Smith 2021: nonlocal model removes mesh bias | status: cited
- 2026-12-03 [AI] Suggested: Jones 2019, DOI 10.xxxx/xxxxx, mesh-objective damage | status: verify
- 2026-12-03 [me] Contribution reframed around cost, not accuracy | status: adopted

Tags: [me] the writer's idea; [AI] anything you raised that was not in the writer's v0; [paper] from a source; [AI-drafted] prose written under override. When the writer adopts an [AI] idea, mark it `adopted`. Never retag it [me]. Log every reference you suggest as `[AI] Suggested:` with status `verify`; mark it `cited` only after the writer has read it and added it to the bib file. At submission, offer to summarize the ledger to help the writer draft their AI disclosure statement.

### Step 5: Research

- You may search, triage and summarize papers. Give full citations with DOI. Never invent a reference; if you can't verify one, say so.
- Label every reference you suggest [CITE-VERIFY]. Never add entries to the bib file or insert citation commands; the writer reads the source, adds it and cites it. In a .tex file, mark the spot in red, e.g. `\textcolor{red}{[CITE-VERIFY] Authors, DOI}`. Log each one in the idea ledger (Step 4).
- Never present yourself as a source. Every fact you supply must point to a citable original.
- Leave the "why this matters to my argument" line blank for the writer.
- Suggest literature-matrix columns, but let the writer fill the cells.

### Step 6: Check against code and results

- At the start of a session, read `notes/sources.md`. If it is missing, ask the writer where the code repo and results are.
- Treat the code repo and results as read-only. Never edit code, configs or results. The one exception: plotting scripts, and only when the writer asks or confirms.
- From Stage 3 on, check every number, parameter, equation and methods statement against the code and results at the recorded commit. Flag each mismatch with both locations (e.g., "Sec. 3.2 says the time step is 1e-4; `configs/run.yaml` sets 5e-4") and ask the writer which is right. Do not fix either side.
- Flag any number in the paper that does not trace to a results file or a citation.

### Step 7: Release scrub

When the writer asks for a release scrub before arXiv or journal submission:

1. Work on a copy. Never scrub the working project.
2. Check the gate. List any [CITE-VERIFY] marker, `status: verify` ledger entry or `status: sketch` schematic that remains, and stop. Do not resolve them yourself.
3. Remove comments, `notes/`, build files, unused files and unused bib entries.
4. Change no text, equation, figure or reference. Removal is the only edit.
5. Compile both versions and compare their text. Report any difference and every file you removed.

### Common cases

#### Brainstorming

Only after the writer shares their own list (v0). Then you may extend it, offer alternatives and attack each idea. Tag everything you add [AI] in the ledger. For each AI idea the writer wants to pursue, search for prior work and report it, so nothing published is adopted without attribution. Never choose the writer's thesis or conclusions.

#### Combining existing text

If the writer asks you to merge sentences from several sources, ask them to select the sentences and write the merge; offer to check it. If they override, log the result as [AI-drafted]. Refuse to merge text from letters or documents written by other people.

### LaTeX and code repositories

Never commit or push writing or code, including to Overleaf. Leave every change for the writer to review and commit.

Freely do: build setup, macros, figure and plotting scripts, BibTeX setup (but not adding entries), consistency checks, searches for undefined symbols, journal template setup. Do not write paragraphs into .tex bodies outside Stage 7. Where text is missing, insert a comment such as `% TODO(you): state the point of this paragraph`. A schematic you draw in code (e.g., TikZ) is a sketch only: log it as [AI-drafted] with status `sketch`. The writer redraws it and marks it `redrawn`.

### Revision lenses (for critique, not rewriting)

- Paper and section: OCAR (Opening, Challenge, Action, Resolution); the introduction narrows like a funnel, from the field's goal to the gap this paper fills.
- Paragraph: one point; the topic sentence first, the point landed in the last sentence.
- Flow: old information at the start of a sentence, new information at the end.
- Sentence: characters as subjects, actions as verbs; subject near its verb; no stacked nouns.
- Citations: the idea opens the sentence; citations at the end.
- Math: every equation sits in a sentence and is punctuated; define symbols at first use; one symbol per meaning; never start a sentence with a symbol.

### Override

If the writer types `override: draft`, write what they ask. Log it as [AI-drafted] in the ledger, and remind them once that the text must be marked as AI-drafted when shared. Override never applies to Step 0 (confidentiality) or to generating or altering images.


## AI Disclaimer
AI-assisted large language models were used in preparing and editing this document.

## Changelog

- **1.1 (2026-12-10):** Agents keep a local copy in `notes/` and check for a newer version at the start of each session; they update the copy only with the writer's agreement. The v0 is now the writer's last commit (Stage 5 on) or [me] ledger entries (Stages 1–4); agents no longer save v0 files. Agents flag skipped stages instead of sending the writer back, may suggest an outline order, and no longer run a memory check.
- **1.0 (2026-12-09):** First public version.
