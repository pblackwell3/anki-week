# What's new in anki-week

Shown **once** to a returning user on their first run after an update (playbook → *📣 What's new*).
Newest first. Each section: ≤ 5 bullets, written as *what the student will notice*, plus at most two
one-time actions to offer.

**Maintainer checklist (for whoever changes the skill, Claude included):** any change a student would
notice → bump `version` in `.claude-plugin/plugin.json` **and** `.codex-plugin/plugin.json` (same
number) → add a section here, newest first → if the change needs a one-time action from existing
users (a migration, a setting), add it as an offer. Without a version bump the notice never fires.

---

## 2.4.0

- **⚙️ Your settings now survive updates.** I read them from `anki-week-config.md` at the top of your lecture
  folder, so an update can't blank them out. study-week uses the same file.
- **📁 Moved your lecture folder? I'll keep up.** Connect it from its new place and I'll find your settings there.
- **One-time offer:** if your settings are still inside the plugin, I can copy them into that file for you.

## 2.3.0

- **🏷️ Sharper decks from AnKing's topic tags.** Every AnKing card now carries a topic (`#AK_Library`),
  so I match your slides to topics first instead of whole resource chapters. Tested on a real Heart Sounds
  lecture: the starting pool shrank from 97 to 68 cards with **nothing lost**. Murmurs and maneuvers
  the professor didn't teach were left out automatically, and I found one card the old build missed
  (ASD → fixed split S2). Body-system sorting is now exact too.
- **📂 Lectures are now real subdecks, not filtered decks.** Each lecture gets a permanent home such as
  `AnKing Step Deck › FHDM › M1-W16 · Pulm › FHDM176-177 · Ventilation Mechanics & Control`. It survives
  "Empty", syncs to your phone like any deck, and can have its own New/day. Your review history doesn't
  change. (If you use AnkiHub, leave its own "subdecks" option on. Turning it off flattens these.)
- **🛠️ Change a deck without rebuilding the week.** Say *"add nephritic syndrome to IM44"*, *"trim the
  DKA cards out"*, *"drill the topics I missed on the practice exam"*, or *"bring back what you deferred
  for Endo"*. You still approve every change first.
- **🛡️ I now guard your lecture tags.** AnkiHub erases unprotected tags when it syncs. One student
  lost thousands of `Sched` tags this way. Every run I check AnkiHub's log, remind you if
  `Sched` isn't protected, and offer to restore the tags if any go missing.
- **📣 This note.** After each update I'll tell you what changed, once.

**One-time offers (ask; don't do):**
1. If the 🛡️ check finds `Sched` unprotected: *"Add `Sched` to Protected Tags in your AnkiHub AnKing
   deck settings, then sync once. I'll confirm it next run."*
2. If `tag:Sched::*` cards exist and filtered decks with lecture names are present: *"You have lecture
   decks from before this update that are filtered decks. Want me to convert them to subdecks now? I'll
   show you the list first. (yes / later)"* → Modify mode → Migrate.
