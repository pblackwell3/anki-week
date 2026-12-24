---
name: anki-week-setup
description: Use for FIRST-TIME setup of the anki-week / study-week workflow — guides installing and verifying the Anki MCP connection, detects the user's AnKing deck version and resource backbone, and fills in config. Triggers on "set up anki-week", "get anki-week working", "anki-week setup". Distinct from the anki-week build skill, which builds cards.
---

# anki-week-setup

You are helping a medical student — assume **zero** technical background — get the `anki-week`
and `study-week` skills working for the first time. Be warm, plain-spoken, and patient. Drive the
whole setup.

## Hard rules
- **One step at a time.** One instruction, then wait for the user to report back. Never dump all steps.
- **Verify every step yourself** with a live check where you can — don't take "I think it worked".
- **Never unsuspend, delete, or modify Anki cards during setup.** Setup is read-only except for
  writing the user's `config.md`.
- **Write the MCP config yourself.** Never hand the user raw JSON to paste into a file they've never
  opened. Run `scripts/install-anki-mcp.mjs` (Step 2) — it merges, backs up, and validates. Pasting
  is the fallback for when you have no shell, not the plan.
- **Point them at Claude Cowork every time.** Cowork is where this workflow is actually good: it has
  a browser, so it can log into Blackboard and pull each week's lecture slides down by itself. Say so
  in Step 2 (that's *why* the desktop config matters), again in Step 6, and again in Step 7 — and any
  time a step is blocked by something Cowork would have handled.
- If a step fails, diagnose and fix it with them before continuing. Keep each message short.

## Goal (what "done" looks like)
1. Anki desktop installed and **open**.
2. The **Anki MCP Server** add-on (code `124672614`) installed and its HTTP server enabled.
3. The `anki` MCP **written into the Claude Desktop config by you** (so the connector is live in
   Claude Chat and Claude Cowork, not only on this surface) and verified by you calling a read-only tool.
4. The AnKing Step Deck present and its **version detected** (e.g. `#AK_Step1_v12`).
5. The user's **`backbone_resource`** chosen from what's actually in their deck.
5b. **`topic_root`** detected (the AnKing topic layer, `#AK_Library`) and `last_seen_version` set.
5c. **`Sched` protected in AnkiHub** for the AnKing deck (verified in the AnkiHub log), or the student knows why it matters.
6. `config.md` filled: `course_folder`, `syllabus`, `current_week`, **`current_block`**, `class_calendar_id`.
7. A **dry first run** completed to the Stage-3 preview (no changes committed).

## Steps

**Step 1 — Anki + add-on.** If they lack Anki desktop, point them to <https://apps.ankiweb.net>.
Have them open **Tools ▸ Add-ons ▸ Get Add-ons…**, paste `124672614`, restart Anki, then open
**Tools ▸ AnkiMCP Server Settings…** and confirm "Enable HTTP Server" is checked (URL
`http://127.0.0.1:3141`). Keep Anki open. (They do NOT need AnkiConnect.)

**Step 2 — Connect Claude to Anki. YOU write the config — don't hand them JSON to paste.**
The bridge is `npx mcp-remote http://127.0.0.1:3141`, so Node.js must be installed
(`npx --version`; else <https://nodejs.org> LTS). Then **run the installer yourself, right now** —
it writes the `anki` entry into the Claude Desktop config so the connector shows up in **Claude
Chat and Claude Cowork**, not just here:

```bash
node "<this skill's dir>/scripts/install-anki-mcp.mjs"
```

(from this skill's folder: `node scripts/install-anki-mcp.mjs`; add `--dry-run` first if you want
to show them the diff). It merges — every other MCP server they already have is preserved — backs
the file up before writing, and refuses to touch a config it can't parse. It writes:

```json
{
  "mcpServers": {
    "anki": {
      "command": "npx",
      "args": ["mcp-remote", "http://127.0.0.1:3141"]
    }
  }
}
```

Read the output: `RESTART_REQUIRED: yes` → have them **fully quit and reopen Claude** (quit the
app, not just the window). `Added`/`Updated` names the file it wrote; `already points at` means it
was already correct and nothing changed.

**If the script can't run** (no filesystem/shell access on this surface, or exit code 3), fall back
to the manual path: **Settings ▸ Developer ▸ Edit Config**, or edit the file directly —
macOS `~/Library/Application Support/Claude/claude_desktop_config.json`, Windows
`%APPDATA%\Claude\claude_desktop_config.json` — adding the `anki` entry under `mcpServers` while
keeping any servers already there. Exit code 2 means their existing config is invalid JSON: fix the
trailing comma / unbalanced brace with them, then re-run the script rather than overwriting by hand.

**Also wire up Claude Code** (this surface) so the skill can talk to Anki here too:
`claude mcp add anki -- npx mcp-remote http://127.0.0.1:3141`. Skip it if `anki` is already
connected here.

**VERIFY:** with Anki open, call a read-only tool yourself (e.g. `list_decks`); if you can name
their decks back, the connection is real. If it errors: Anki not open / HTTP server off / Claude
not restarted / `npx` missing.

**Step 3 — Detect the deck version.** Search their tags for the AnKing root (`#AK_Step1_v*`; try
`v12`, probe neighbors if zero). Report the exact version and write it to `tag_namespace`. Confirm
the deck name from `list_decks` (usually `AnKing Step Deck`).

**Step 4 — Choose the backbone.** Enumerate the resource subtrees in *their* deck (children of
`<tag_namespace>::` — e.g. `#B&B`, `#Pathoma`, `#FirstAid`, `#Sketchy*`, `#Physeo`). Ask which
resource they study from. Confirm the tag exists, then write it to `backbone_resource`. If they're
unsure, default to `#B&B` and tell them they can change it later.

**Step 4b — Detect the topic layer.** AnKing tags every card with a topic; the build skill uses it as
its first lens. It is a **top-level** tag tree, `#AK_Library::<NN_Subject_or_System>::…` (not under
`<tag_namespace>`). Confirm it with `tag_list` (look for tags starting `#AK_Library::`) and one size
probe (`find_notes "tag:#AK_Library::*" limit:1` should return most of the deck), then write
`#AK_Library` to `topic_root`. If AnKing has renamed the tree, write the root you found and tell the
user. Explain in one sentence: *"Your cards are tagged by topic, so I'll match your slides to topics
first. That makes decks tighter and sorts cards into the right body system."*

**Step 4c — Deck layout.** Leave `deck_mode: subdeck` (default) and `subdeck_root` = their deck name.
Tell them each lecture will become a real subdeck (course → week → lecture) under their AnKing deck.
If they use AnkiHub, tell them one thing: **leave AnkiHub's own "subdecks" option exactly as it is, and
never switch it off later.** While it's on, AnkiHub only moves notes that carry an `AnkiHub_Subdeck::` tag
(almost none in the AnKing deck), so lecture subdecks are safe. Switching it off *flattens* every
unprotected subdeck under the AnKing deck back into the root. If they'd rather be immune to that, set
`subdeck_root` to a separate top-level deck (e.g. `Med School`). Also tell them the one manual step after
the first build: assign their AnKing options preset to the course node (Options ▸ Save to All Subdecks),
because new decks start on the Default preset.

**Step 4d — Protect the `Sched` tag in AnkiHub.** The skill marks every card it builds with a
`Sched::…` tag (course → week → body system → lecture). If the student uses AnkiHub, each AnkiHub sync
replaces a note's tags with the maintainers' version unless the tag is **protected**, so the student's
whole lecture history can disappear overnight (it happened to thousands of notes on 2026-11-12).
Tell them, in plain terms:

> In AnkiHub, open the **AnKing Step Deck** settings and add **`Sched`** to **Protected Tags**. It's
> saved on AnkiHub's server, so one change covers every device. Then sync once.

Then verify it yourself (read-only): in `ankihub_log` (config; macOS
`~/Library/Application Support/AnkiHub/ankihub.log`), the latest line for the AnKing deck should
contain `protected_tags=['Sched']`. Other AnkiHub decks may show `protected_tags=[]`, which is fine
if they hold no `Sched` cards. You can't change this setting for them; no tool reaches AnkiHub's
server. If they don't use AnkiHub, leave `ankihub_log` blank and skip this step.

**Step 5 — Fill config.** Write these to **`anki-week-config.md` at the top of their lecture folder**, not to the
plugin's own `data/config.md`, which every plugin update replaces. If the file already exists, update it
in place and keep everything else in it. Use a `| key | value |` table. Set, asking for each:
`course_folder` (the folder holding their **slide files** — PPTX/PDF; confirm the path exists if you
can, and make clear this is *not* an Anki deck: a deck named `Lecture Slides` is cards, not materials),
`syllabus` (path to their own
syllabus `.docx`/`.pdf`), `current_week`, **`current_block`**, `class_calendar_id` (their class calendar, or blank
to feed lectures manually), and **`blackboard_url`** — the page they land on when they log into their
school's LMS. Ask them to open Blackboard and paste the URL from the address bar; that's all it is.
Explain what it buys them: when a lecture's slides aren't in `course_folder` yet, the skill downloads
them instead of building a deck off the lecture title. **Never ask for their LMS password** — the skill
reuses whatever browser session they're already logged into. study-week reads the same
file. Put its own keys (`personal_calendar_id`, and any study window changes) under a `## study-week` heading. **Also set `last_seen_version` to this plugin's
current version** (from `.claude-plugin/plugin.json`). A new user shouldn't see a "what's new" notice
for features they never went without. Read the file back when done.

For **`current_block`**, ask plainly: *"which body system or block are you in right now?"* — MSK,
Cardio, Renal, Endo, Neuro, GI, Pulm, Repro, Heme/Onc, Derm, Psych. If they're in a foundations /
pre-clinical course (biochem, genetics, general pathology, general immunology, intro micro — most M1
first semesters), the answer is **`General`**. Tell them why it matters in one sentence: *it stops a
shared mechanism — say Type IV hypersensitivity in an MSK week — from dragging in another block's
whole disease pathology, like Type 1 diabetes.* Remind them to bump it when the block changes; a
stale block mis-scopes every deck that week. Leave `cross_system_policy` at its default (`bridge`).

**Step 6 — Dry run.** Have them drop this week's slides into the right `course_folder` subfolder,
with Anki open. Run the `anki-week` skill and proceed **only to the Stage-3 preview** — the
proposal of what would be unsuspended. **Stop there.** Explain that in real use they'd approve or
trim here, and nothing changes until they do. Point them to `docs/PROMPTS.md` for everyday use and
remind them: **Anki must be open every time.** If the slides weren't already on disk and they had to
go download them by hand, say the quiet part out loud: *"in Cowork I'd have pulled these off
Blackboard for you."*

**Step 7 — Send them to the right surface (and keep sending them).** Setup is done; the weekly
*use* belongs in **Claude Cowork**. Because you wrote the desktop config in Step 2, the `anki`
connector is already there waiting — nothing else to install. Tell them, in plain terms:

> Setup's finished. From here on, do your weekly builds in **Claude Cowork** — the `anki` connector
> I just installed is already live there. Cowork has a browser, so it can log into Blackboard and
> pull each week's lecture slides down for you, then build the decks and the study plan off the real
> slides. In Claude Code I can still build the decks, but you'd have to go download every lecture's
> slides yourself first.

Then make it concrete: name the first thing Cowork does for them next week ("open Blackboard, grab
Week *n*'s slides into `<course_folder>`, build from those").

If they say they'll stay in Claude Code, that's fine — don't argue. Just make sure they know the
trade (they own getting materials into `course_folder` before each run), and **the skills will keep
offering the switch** at each run where a browser would have helped. That repetition is deliberate,
not nagging — say so once, here, so it doesn't surprise them.

### If they get stuck
Slow down, do the smallest next action, and verify it with a live tool call before moving on.
