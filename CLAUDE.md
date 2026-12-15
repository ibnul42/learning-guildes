# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A collection of book-length technical learning guides written in Markdown. **There is no code to
build, no dependencies to install, and no test runner.** The deliverable is prose and runnable
example snippets. Every change is an edit to a `.md` file.

| Folder | State | Shape | Targets |
|---|---|---|---|
| `javascript/` | complete | 33 chapters + 7 appendices | Node 22+ / modern browsers |
| `nestjs/` | complete | 36 chapters + 7 appendices | NestJS 11 on Node 20+ |
| `system-design/` | complete | 48 chapters + 7 appendices | Node 22+ ESM, PostgreSQL 16+ |
| `_template/` | scaffold | starting point for a new topic | — |

All three books are complete. While a book is in progress, its live status is the table in its
`CONTINUE-HERE.md` §1, not the README, and its `**Next:**` chain and README rows are incomplete
by design until it is finished.

Root files:

- [README.md](README.md) is the topic index. Adding a topic means adding a row to its table
  and a "Suggested entry points" paragraph, once the book is finished.
- [ROADMAP.md](ROADMAP.md) is a career roadmap that links into chapters across **all** books and
  has a "Coverage in This Repository" gap table. If you rename, add or finish a chapter or book,
  check its links and gap table.

## Where the Conventions Actually Live

Each book's `CONTINUE-HERE.md` is the real spec for that book: inventory, chapter contract,
book-specific conventions, **Known Deviations**, verification commands, and the procedure for adding
material. Read it before editing that book. Section numbers differ between books:

| Book | Known Deviations | Verification | Adding material |
|---|---|---|---|
| [javascript/CONTINUE-HERE.md](javascript/CONTINUE-HERE.md) | §3 | §4 | §5 |
| [nestjs/CONTINUE-HERE.md](nestjs/CONTINUE-HERE.md) | §4 | §5 | §6 |
| [system-design/CONTINUE-HERE.md](system-design/CONTINUE-HERE.md) | §4 | §5 | §6 |

Shared sources:

- [_template/chapters/00-chapter-template.md](_template/chapters/00-chapter-template.md) is the
  section-order contract for a chapter. Its inline HTML comments explain each section's intent and
  target length. Copy it to start a chapter.
- [_template/README.md](_template/README.md) is the shape of a topic README.

There is no `CONTRIBUTING.md`. This file, `_template/` and the per-book `CONTINUE-HERE.md` files
are the source of truth.

## Verification (this repo's substitute for tests)

Run these against any chapter or appendix you touch, from inside its book folder:

```bash
F=chapters/09-closures.md

# <details> tags balance (a stray one silently swallows the rest of the file on GitHub)
echo "open=$(grep -c '<details>' $F) close=$(grep -c '</details>' $F)"

# Every question is numbered continuously AND carries a type label — these two must be equal
grep -c '^\*\*[0-9]\+\.\*\*' $F
grep -c '^\*\*[0-9]\+\.\*\* \(MCQ\|Short\|Output\|Debug\|Code\|Scenario\) —' $F
grep -o '^\*\*[0-9]\+\.\*\*' $F | grep -o '[0-9]\+' | tr '\n' ' '   # eyeball for gaps

# Section numbers match the file's chapter number, with no gaps
grep -o '^## [0-9]\+\.[0-9]\+' $F

# Code fences balance (even count)
grep -c '^```' $F
```

Run every `js` block that claims output and check that the trailing comments match. Blocks are
written to run standalone. `system-design/CONTINUE-HERE.md` §5 has an `extract.mjs` script that
writes each block of a chapter to its own `.mjs` file, and it works on any book.

Before committing, check the whole book:

- Every internal link resolves, including each file's `**Next:**` footer. The footers form one
  chain per book: ch01 → … → last chapter (33 / 36 / 48) → Appendix A → … → Appendix G. G has no
  footer because it ends the book.
- Cross-references in prose (`→ Ch 27`, `Chapter 31`, `§14.3`) name a chapter or section that
  exists and actually covers that topic.
- No `*(pending)*` rows remain in a finished book's README, and every row links to a real file.

> ⚠️ `javascript/appendices/B-coding-challenges.md` contains two **literal NUL bytes**, and they
> are intentional: a `\0` join separator inside a `memoize` example around line 1017. Because of
> them, `grep` and ripgrep treat the file as binary and print `Binary file … matches` instead of the
> matching lines, so it silently drops out of repo-wide sweeps. Pass `grep -a` when searching it,
> and don't "clean up" the bytes. It is the only file in the repo that has them.

### Reading times

The `*Reading time: …*` line under each chapter title and the Time column in each book's README are
generated, so don't edit them by hand. After changing a chapter's length or its question count, save
this as `reading-time.mjs` outside the repo and run it from the repo root. It is safe to re-run. A new
book has to be added to its list.

```js
// reading-time.mjs — run from the repo root: node reading-time.mjs
import fs from 'node:fs';

for (const book of ['javascript', 'nestjs', 'system-design']) {
  let readme = fs.readFileSync(`${book}/README.md`, 'utf8');
  for (const name of fs.readdirSync(`${book}/chapters`)) {
    const file = `${book}/chapters/${name}`;
    const text = fs.readFileSync(file, 'utf8').replace(/^(# .*\n\n)\*Reading time: .*\*\n\n/, '$1');
    let words = 0, code = 0, questions = 0, inCode = false, inQuestions = false;
    for (const line of text.split('\n')) {
      if (/^\s*```/.test(line)) { inCode = !inCode; continue; }
      if (!inCode && line.startsWith('## ')) inQuestions = /^## \d+\.\d+ Questions/.test(line);
      if (inQuestions) { if (!inCode && /^\*\*\d+\.\*\*/.test(line)) questions++; continue; }
      if (inCode) code += line.trim() ? 1 : 0;
      else words += line.split(/\s+/).filter((w) => /[\p{L}\p{N}]/u.test(w)).length;
    }
    // 150 words or 10 lines of code a minute, to the nearest 5 minutes
    const min = Math.max(5, Math.round((words / 150 + code / 10) / 5) * 5);
    const note = `*Reading time: ~${min} min, plus ${questions} questions*`;
    fs.writeFileSync(file, text.replace(/^(# .*\n\n)/, (h) => `${h}${note}\n\n`));
    readme = readme.split('\n').map((row) => (row.includes(`](chapters/${name}) |`)
      ? `${row.replace(/ ~\d+ min \|$/, '')} ~${min} min |` : row)).join('\n');
  }
  fs.writeFileSync(`${book}/README.md`, readme);
}
```

## Editing Rules That Are Easy to Get Wrong

**Never renumber chapters.** Hundreds of cross-references and every `**Next:**` footer are keyed to
chapter numbers. A new chapter goes at the end, never in the middle. In a finished book, a new
topic usually belongs in an appendix rather than in the numbered progression at all.

**Known Deviations are deliberate.** Each book records places where it breaks the template on
purpose, so nobody normalizes them. Examples: JavaScript Ch 33 has no Real-World Example and twelve
JS chapters have no Mini Project, while every NestJS chapter has both. NestJS chapters run longer
than JavaScript ones. System Design has 48 chapters, not 33. Check the book's deviations list
before "fixing" an inconsistency.

**Don't pad to hit a number.** The template's counts (6 summary bullets, 20–28 questions, 5–7
mistakes) are targets, not quotas. Seven genuine takeaways are better than one trimmed to hit six.

**Practice Exercises have no solutions, on purpose.** Don't add them.

**Size each book to its subject.** A new topic's chapter count is chosen to fit the material, not
copied from the JavaScript book's 33.

## Content Formatting Contract

```js
const doubled = [1, 2, 3].map(n => n * 2);
console.log(doubled); // [2, 4, 6]   ← output is always a trailing comment
```

- Wrong and right examples are marked `// ❌ Wrong — why` and `// ✅ Right — why`.
- There are only two callout types: `> ⚠️ **Gotcha** — <concrete trap, naming the exact input and result>`
  and `> 💼 **Interview** — <how it's actually asked>`.
- Questions use a compact inline format with a collapsed answer, all on adjacent lines:

  ```markdown
  **1.** MCQ — Which is falsy? a) `'0'` b) `[]` c) `0` d) `{}`
  <details><summary>Answer</summary>**c)** brief reason.</details>
  ```

- Use comparison tables wherever two things are contrasted.
- Code comments explain **why**, not what.
- Tone: direct, opinionated where justified, honest about trade-offs, zero filler.
- JavaScript examples prefer modern syntax (ESM, `#private`, `??=`, `Object.groupBy`,
  `Array.prototype.at`). Browser-only and Node-only APIs are labeled.

System Design adds its own rules (full list in its `CONTINUE-HERE.md` §3):

- Diagrams are ```` ```text ```` blocks drawn with box-drawing characters. **No Mermaid.**
- Every capacity claim shows its arithmetic.
- Every trade-off names the condition under which the other choice wins.
- Each concept is explained in one owning chapter (for example, quorums in Ch 13 and retries in
  Ch 28). Other chapters link to it instead of re-explaining it.

## Repository Layout

```text
<topic>/
├── README.md          TOC, who it's for, conventions, environment note
├── CONTINUE-HERE.md   maintainer notes: inventory, deviations, checks
├── chapters/          NN-slug.md, read in order
└── appendices/        X-slug.md, A–G: interview Qs, challenges, projects, roadmap,
                       best practices, cheat sheet, glossary
```

`.gitignore` excludes `.claude/`, so local permission settings are not tracked.
