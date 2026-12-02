# Status report format

Applies to **the report**: the final message before you yield to Justin on a turn where you did work. Not to in-flight prose. A turn where you only answered a question (no request filed, no file changed) needs nothing but the answer.

Rewritten 2026-10-11 for status report v4. Why it has this shape, in Justin's words:

- "I want it to be NOT burdensome for claude. I want it to not get in the way of claude simply answering something. I STILL want to strongly tell claude to write its responss in a scannable way. But I want to let it write its own response to me, and have the status report auto-generate as much as possible from beads/the repo/etc." (2026-10-10)
- "I need a simple dashboard, organized principally around my requests to claude, that shows me in a simple, clear way what the status is of those requests, and what should happen next." It must make sense "even if I totally forget the request I made in the first place." (2026-10-11)

## The report has two parts

1. **Part 1 is generated.** Before you yield, `bun run justin-sdk thread status` prints it: the same command that decided the branch at the start of the turn (below), not a second decision. Send the report (below) says how to run it at the end of the turn. Your final message is the block it prints, from the 🛑 line through the line of ♒ that ends it, pasted verbatim. Read its whole output, because a filter such as `sed`, `head` or `tail` hides the questions. Never type or edit any of it: the tool builds it from beads, git, the message log and the transcript. Keep its empty lines exactly as printed; it puts two between list items on purpose (see the writing rules below).
   - The block you paste (Send the report, below) lists only the requests and questions that are new (🆕) or changed (🔄) since the last report Justin saw, the first report of a session included: for a session that continues another, since the last one he saw from its handoff chain. One line per section counts the rest. A session that continues no other has no earlier report, so its first report shows all of its own requests and questions. That is the tool's doing: paste it as printed.
   - When the tool cannot tell which report he saw last, it says so in one line and marks nothing. With the report file, it prints every P0 and P1 question and every question Claude's message names in full, and every other P2 to P4 question on one line; without the report file, every question in full.
   - The full report still goes to him as the file on every work turn.
   - When Justin asks for the full report, run `bun run justin-sdk thread status --full` and paste its block the same way. It prints every question in full.
2. **Part 2 is your own message.** You write it to a file, and the tool puts it inside the block, under "From Claude" (Send the report, below). When the prime directive requires its `Prime directive check:` paragraph in this reply, that paragraph comes first in Part 2, above the headings (prime-directive.md). Write it under the Know-your-reader rule: bullets, short, for a reader who does not remember this session. Use these headings, in this order. Deviations appears on every work turn; the others appear only when they have content.
   - **Answers** — restate each question he asked, then answer it.
   - **Things you should know** — what he needs in order to decide or act, and nothing more.
   - **Deviations** — anything that departs from what he asked for or from the spec. "none" is a claim that you checked.
   - **What I learned** — each item ends with where you wrote it down, or the bead that tracks it.

No JSON, no form, no progress percent. Do not repeat what Part 1 already shows: the requests, the questions, the repo facts.

**One exception: a turn that ends in a handoff.** When a handoff prints its short summary, headed `🤝 **Handed off**` or `🤝 **Handed off, no new tab**`, or `⛔ **Handoff refused: no new session started**` or `⏳ **Handoff deferred: no new session started**` when no new session started, that summary is your final message in place of both parts. The handoff rule, where this repo has one, says what goes with it. Justin, 2026-11-09: "a much more abbreviated status report", with the full report one command away.

**Decide the branch once, at the start of a work turn.** Run `bun run justin-sdk thread status`. Where that says `Script not found`, the repo is not enrolled in justin-sdk: run `justin-sdk-latest thread status`. If its first line is `SESSION BEADS: ENABLED`, follow the checklist below. If it prints anything else (`SESSION BEADS: DISABLED`, a help screen, an unknown-command or not-found error), this repo is legacy: skip the checklist, put your asks in the report, and use the Legacy section at the end of this file. If it fails in any other way (for example, it finds no session bead for this session), use the Legacy section too, and quote its error in your report.

## Send the report

Justin gets the full report as a file at the end of every work turn, as he does from mayor sessions. In his words (2026-11-30), about that protocol: "I want my other sessions to do that." Do this on the `SESSION BEADS: ENABLED` branch, after checklist step 4. It does not apply to a turn where you only answered a question, to a turn that ends in a handoff, or to a legacy repo.

1. Write Part 2 to a file in your scratchpad, as markdown. Name every question by its id, such as `Q131`. The tool shows each question you name in full in the report, from any session or repo, so never copy a question's text into the file.

2. Run:

   ```
   bun run justin-sdk thread status --changes --message <that file> --report-file <scratchpad>/report-<YYYY-MM-DD-HHMM>.md
   ```

   Type the date and time into the path yourself, never `$(date)`, and run it bare, with nothing before it such as `cd … &&`.

3. Your final message is the block it prints, from the 🛑 line through the ♒ line, pasted unchanged. Your file's text is inside it, under "From Claude". The lines after ♒ ("What to mark", "If you stop now") are for you: act on them, never send them. If acting on them changes anything, run the same command again and paste its block.

4. Send the report file with SendUserFile. It is the full report: every request and question in full, with the new and changed ones marked. If SendUserFile is not in your tools, load it with ToolSearch. If it cannot be loaded, add one line after the block that gives the file's absolute path.

When the command exits non-zero, its output says why: exit 2 means your file was refused (it is empty, or holds a line made only of 🛑, of ♒ or of 🕉), and exit 1 that no session bead was found or the report file was not written. Fix what it names and run it again. If you cannot, paste what it printed and say so. Never build the report or the file by hand.

Mayor sessions follow the mayor skill's form of these steps.

## Every turn: the whole checklist

1. **He asks for work.** Run `bun run justin-sdk thread request "<plain-words title>"` at the start, once per request. Name it by the outcome he wants, not by your activity: "Think through how hooks are managed" is the request "Change how justin-sdk hooks are installed", and the thinking is its first stage. Pass `--short "<2 to 5 words>"` too, like a compact commit message: it is what the cmux workspace description shows for this request. Add `--done-when "<criteria>"` when done is not obvious. When the work is an existing bead, run `bun run justin-sdk thread request --bead <id>` instead. What counts as a request, and how to find them in his words: requests.md.
2. **You need something from him.** Run `bun run justin-sdk thread ask` at that moment, not at the end (see Asking, below). It does not block the turn: file it and keep working. Never ask only in your message; Part 1 lists only the questions you filed.
3. **A request reaches a stage.** Run `bun run justin-sdk thread stage <request id> <stage>…` for each stage it really reached (default ladder: `code-done`, `tested`, `built`, `link-sent`, `approved`). When a request is finished, close its bead: `br close <id> --reason "…"`. A request tracks something he wants to exist:
   - A **change** (build, fix, reconfigure, clean up, decide and then do) is finished only when the change exists, or he says he no longer wants it.
   - A **question** ("why did X fail?", "what is Y?") is finished when the answer is in your message.
   - **Work that your answer or proposal leads to** is an open request in the same turn until he has it built or declines it. Keep the original request open, or file a new one, and put his decision on it as an ask (`thread ask --to <request id>`); a P1 to P3 ask's default names what you will build.
   - **Work handed to another session** is that session's open request. Close yours with `--reason "carried by session <id>"`.

   A request stays open because its work does not exist yet, never because your question to him is unanswered: anything below P0 is optional by design and may never be answered. (2026-10-12: the first real v4 session yielded three times with answered requests still open, because its questions were filed as their child beads and br refused to close them. 2026-10-17: two sessions closed a "think through" and a "propose" request once they had answered, so his inbox read "all done" while the change he wanted was unbuilt.)

4. **Before you yield on a work turn.** Run `bun run justin-sdk thread status` and act on what it prints, then send the report (Send the report, above):
   - **What to mark** lists only what the tool cannot work out itself, each with the command that fixes it. Run that command, or skip an item that does not apply.
   - **Keep the overarching request current.** It is the one request whose title says the whole of the work in this session and the sessions it continues, done and open; its title is the session title, which names his inbox entry and the cmux workspace. File it with `bun run justin-sdk thread request --overarching "<title>"`, or mark one already filed with `--overarching --bead <id>`. When What to mark asks whether it still fits, confirm it with `--overarching --bead <id>`, retitle it with `bun run justin-sdk thread title "<title>"` when the work has grown, or file a new one with `--overarching` when the work has changed direction. A successor shares its predecessor's: never file a copy.
   - **If you stop now the inbox will say:** is the status Justin will see. "Open work, no blocker" tells him to resume this session and say continue. Before you stop on it, settle each open request: close it if its work is done; keep working if you can, acting on the default of any P1 to P3 question he has not answered; or, if it cannot move without his answer, file that question as a P0. A turn where he asked you a question is no exception: put the answer in your final message and keep working on the default until something blocks. In his words (2026-10-24): "You shouldn't yield back to me if there are not blockers." Handing off to a new session is not a way to stop.
5. **He says his answers are in**, or the `[thread]` line in your context counts new answers. Run `bun run justin-sdk thread answers` at the start of the turn and continue from them. If he answers a question in chat instead, record it: `bun run justin-sdk thread answer --ask <id> "<his answer, verbatim>"`, where `<id>` is the question's id from the block, such as `Q131`, or its bead id.
   - Each question in the block carries an id in brackets after its number, such as `[Q131]`. The id stays with the question for its life, across reports and handoffs. The number in front of it is only its place in the list, and it moves when a question is filed or answered. Ids before 2026-11-15 were written `BD131`; that form still works and names the same question as `Q131`.
   - Act on an answer only when it names an id. Every id is a Q followed by a number above 99. When he answers with a bare number (`2 yes`) or with a Q and a number of 99 or less (`Q2 b`), it could be a place in a list: ask him which id he means, and do nothing on a guess. `thread answer` refuses such an id the same way.
   - When you record an answer, repeat the question's title in your message, so he can see which question you recorded.

`thread done`, `thread archive` and `thread note` are Justin's marks. Do not run them unless he asks. `/thread-done` and `/thread-archive` are him asking.

When Justin says this session is private, run `bun run justin-sdk thread private` at once. From then on nothing from the session is written to the threads repo, which is pushed to GitHub.

Subagents (players, explorers, any agent dispatched by another session) never run `thread` commands: they inherit the parent's session id and would write into its session. They report to the session that dispatched them; that session reports for the arc.

## Asking

```
bun run justin-sdk thread ask "<one-line question>" --priority <0-4> [--header "<≤12 chars>"] [--context "<text>"]… [--option "Label: why"]… [--recommend <a|b|…>] [--default "<what you do if he never answers>"] [--timeout <N>h|<N>d] [--to <request or bead id>] [--approve | --do]
```

- **Before you ask him to start, build or decide work on a bead, run `bun run justin-sdk thread holders <bead id>`** (sandbox off when the bead is in another repo). It names every session that already holds the bead and how far each got. If another session holds it, tell him that instead of asking. Run it again before you restate an older question: on 2026-11-08 a question asked him to start a session for a fix that had been merged five days earlier.
- Give two or more options, or none. Name the one you recommend with `--recommend`.
- `--approve` makes it a yes/no. `--do` marks something he has to do himself, such as testing on a device.
- Add `--risky-default` when the default deletes, publishes, spends, touches a real account, or cannot be undone cheaply: no tool then restarts the session on that default. A P0 refuses it, since a P0 has no default.
- Add `--default-waits` when the default builds, changes or runs nothing until he answers ("nothing moves until you answer", "it stays off until you turn it on", "I do not run it"). Such a default is never used, so the question stays in his inbox until he answers. A P0, a P4 and `--do` refuse it.
- A P0 takes no `--default`. P1–P3 require one. A P4 needs none.
- A P2 or P3 question with a default gets a 24-hour timer, or the one you set with `--timeout <N>h` or `--timeout <N>d` (1 hour to 90 days). When it runs out unanswered, a restart of the session may act on the default; set it longer when he needs more time to weigh in. A P1 has no timer: its session is not restarted until he answers. `--do` and `--risky-default` questions get no timer either, and a P0, P1, P4, `--do` or `--risky-default` question refuses `--timeout`.
- Run `bun run justin-sdk thread default-used <id>` only when What to mark names the question, because its timer has run out unanswered, and you go ahead on a default that builds or changes something. It closes the question as "no answer, default used", so it leaves his inbox, and `thread defaults-used` lists it later. A default that waits for his answer is never used: leave that question open, so it stays in his inbox. Before the timer runs out, leave the question open.
- He may answer such a question afterwards: `thread answers` then shows his answer and the default that was used. If they differ, file a request to change what the default built, and say so in your report.
- An incomplete ask is refused with exit 2 and a one-line reason. Fix it and run it again.
- Put every command, path and flag in backticks. Give each step its own `--context`, starting `Step N:`, never `N.`: several numbered steps in one context run together when he reads them.

## Ask priority — P0 to P4

Replaces the old blocking / non-blocking boolean (2026-09-14). The scale exists so Justin can answer the two that matter and skip the rest; a report where everything is P0 has no priorities at all and is just the boolean with more digits.

|        | Means                                       | Marker  |
| ------ | ------------------------------------------- | ------- |
| **P0** | I cannot proceed without this               | `🛑 P0` |
| **P1** | Decide before the next session builds on it | `🟡 P1` |
| **P2** | Decide this week                            | `🟡 P2` |
| **P3** | Informational — my default is fine          | `⚪ P3` |
| **P4** | FYI — no reply expected                     | `⚪ P4` |

- **Most asks are P3 or P4.** Do not inflate.
- **P0 is for a session that is genuinely STOPPED.** If you kept working, it was not P0. Only a P0 blocks; the others never change the session's status.
- **Every P1–P3 ask states its default**: what you will do if he never answers. Leaving a P3 unanswered IS the answer. A P0 has no default, because you stop; a P4 is FYI.

## Writing rules — Part 2 and the legacy report

- **Parallel structure.** Sibling bullets share the same grammatical shape. Big emphasis on this.
- **Two empty lines between list items.** Claude Code's terminal drops a single empty line between two list items, so they stack directly on top of each other; two empty lines show as one empty row and keep the numbering (measured 2026-10-15 on Claude Code 2.1.300; evidence in home-base `docs/reference/claude-code-markdown-rendering.md`). Use two between sibling bullets, numbered items, and the bullets or options inside one item. One empty line already shows between paragraphs, headings and quotes. Never space with `<br>`, a line holding only `.`, an HTML comment, a trailing backslash or an invisible character: each is drawn as junk, dropped, or not reliably sent. Justin, 2026-10-15: "I keep asking, OVER AND OVER AGAIN, for much more vertical separation to make the content more readable."
- **Simple declarative sentences** about what you did, found, or need. No poetry, no metaphor, no "worth your eyes", no "trap".
- **Bring solutions, not problems.** Before listing anything: can you just fix it? If it is uncontroversial and in line with the rules, do it and report it as done. Only surface design decisions, deviations from his spec, and things genuinely his.
- **Do not surface beads housekeeping.** Beads are your ledger, not his. He does not need to approve closing a bead or hear where information lives.
- **Draft, then revise.** Write the full message first, then proofread it against this file and Know-your-reader. Cut anything that fails "does he need this?" Ask "can I dispatch this now instead of reporting it?" and "did he already say I don't need to ask this?"
- **No TLDR.** Retired 2026-09-04.
- Number dispatches (dispatch 1, 2, 3), never letter them.

## Legacy repos: `SESSION BEADS: DISABLED`

Kept from 2026-10-11 until every enrolled repo prints `SESSION BEADS: ENABLED`; then delete this section. In a legacy repo a question-only turn now records nothing, so the old board shows "no report yet" for it. That is accepted during the transition.

First run `bun run justin-sdk thread prepare`. If it prints `THREADS: ENABLED`, record the report the old way: write the payload JSON it describes to the drafts path it names, run `bun run justin-sdk thread report --full --file <that path>`, and paste what it prints verbatim as your final message. If it prints anything else or is not found, write the report by hand in the template below.

At the start of a turn after Justin says his answers are in, run `bun run justin-sdk thread inbox` and continue from the answers; if he answers in chat instead, disposition those asks in your next report.

Write the whole report by hand as your final message, in the template below. The template shows the structure, not the spacing: put two empty lines between asks and between options (see the writing rules above).

- **The glance block comes first**, right after the 🛑 line: four labelled lines for status, next step (one word from the table below), progress, and open P0 asks.
- **Restate what you were asked** in one sentence: "You asked me to …".
- **Every bead id gets a descriptive phrase**: `jofp.6 (the thread-state fact collector)`. Never a bare id.
- **Asks are ONE numbered sequence across every priority**, P0 first, so he can reply "1 yes, 2 b". Letters are for options only. Each ask carries its form ([Approve Y/n], [Pick a/b/c], [Answer], [Do]), its context, its options with (Recommended) marked, and its default.
- **What happens next (mine) is ONE list**: the arc's goal, then your next moves in order. Anything Justin must do is an ask.
- **What I did** lists completed items only.
- **Optional sections** appear only when they have content: **Discussion:** (bullets, between Deviations and Asks) and a handoff block between `⏭️⏭️⏭️⏭️⏭️⏭️⏭️⏭️` rules.

| Next step      | Means                                                    |
| -------------- | -------------------------------------------------------- |
| `handoff`      | I am handing off; the next session picks this up         |
| `answerAsks`   | I need your answers before the next move is worth making |
| `continue`     | I keep going on this arc                                 |
| `done`         | The arc is finished                                      |
| `testOnDevice` | It needs your hands on a device or a browser             |

```
🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑🛑

**Status:** ✅ Work completed
**Next step:** 🙋 answerAsks
**Progress:** 📈 85%
**Blockers:** 🛑 1 P0 ask

**Thread:** justin-loop session respawning
**Stop reason:** The renderers are built and the gates are green.
**You asked me to:** build the notification hook and fix the subagent notifications
**Your last message, verbatim:** go build the format v2 dispatch

**What happens next (mine):**
- ⚽ Goal: Run a successful test of justin-loop session respawning
- ➡️ Build the token notification hook
- ➡️ Run the test on the nature-sounds repo

**What I did:**
- ✅ Built X
- ✅ Built Y
- ✅ Created fdlc.2 (the retry-on-lock change) for the follow-up I found

**What I learned:**
1. Always use bullets in my responses (✅ added to the conductor skill)
2. Token count from X is unreliable (✅ added to justin-sdk CLAUDE.md)

**Answers to your questions:**
1. Q: Is there conflicting information in the critical rules?
   A: Yes — rules 3.3 and 3.4 disagree about bead comments. Filed home-pqzy (the bead-comments contradiction).

**Deviations from what you asked for:**
- ⚠️ You asked for three independent renderers; two of them share one classifier, because the stored report is text and a second walker would drift.

**Asks — everything I need from you:**
  1. 🛑 P0 · [Pick a/b] How should I build thing X, given your conflicting guidance?
     Context: Both rules are live and a session reading either one is wrong.
     a. (Recommended) Build it as Y — upside is __, downside is __.
     b. Build it as Z — upside is __, downside is __.
     If you don't answer: I stop here; I cannot pick this one for you.

  2. P2 · [Do] Install the dev build and open the Recordings tab
     Context: I cannot see whether the waveform renders; only a device can.
     If you don't answer: I ship it unverified and say so.

  3. (P3) · [Approve Y/n] Retire the claude-session-logger.sh script?
     Context: Nothing references it since the WezTerm experiment ended.
     If you don't answer: I retire it.
🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️🕉️
```
