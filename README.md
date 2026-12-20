# Tracker

Change a row in `tasks.json`, commit, and push. The site updates from the main branch.

Every item is a row, in dependency order. A row with `due` inside the window is a bar up to that date. A row with no `due`, or a `due` after the window, is a full-width block.

`status` is one of: Confirmed, Agreed, Interested, Proposed, Awaiting response, Blocked, Past due, Not started, In progress, Done. Confirmed means the person accepted. Proposed means someone nominated them.

Every row records `nextAction`, `owner`, `deadline`, `lastResponse`, and `source`. Use "Not recorded" when a value is missing. Do not guess.

`waitingOn` is a list of task ids.

Do not add files from outside this folder.
