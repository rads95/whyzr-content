# whyzr content

`world-editions.json` is the online feed for **What in the World**. The app downloads it on launch, so a new edition goes live without an app update.

Each entry is one edition: `{id, published: "YYYY-MM-DD", title, games: [5 games]}`, the same shape as `dist/world-editions.js` in the app repo. An entry with the same `published` date as a built-in edition replaces it (use that for corrections).

`logic-lab.json` holds the **Logic lab** written rounds: `sink` (Sink the Claim), `alarm` (Alarm Bells) and `stories` (Fair Test: The hidden change). The app keeps a built-in copy and swaps in this file when it is valid and at least as long. Banks are **append-only**: the app remembers which rounds a player has seen by position, so add new rounds at the end, fix rounds in place, and never delete or reorder. It is written by `tools/make_content.py` in the Games research lab folder.
