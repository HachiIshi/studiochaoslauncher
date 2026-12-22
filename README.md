# Studio:CHAOS games

The Studio:CHAOS Launcher reads this repo. Edit a file here and every launcher picks it up.

## Change a listing

Open the game's page, press the pencil, edit, and commit:

- [Core Chaos](games/core-chaos.md)
- [Project ARK](games/project-ark.md)
- [Project Guinness](games/project-guinness.md)
- [Project Reloaded](games/project-reloaded.md)

| Line | What it does |
| --- | --- |
| `title` | The big name |
| `tagline` | The line under it |
| `status` | Shown in Details |
| `art` | A picture in this repo, or an https link. The launcher takes its colours from it |
| `focus` | Which part of the picture stays in view: across, then down |
| `roblox` | The game's Roblox link or place ID. Blank shows "Not out yet". Remove the line if there's no Roblox version |

Text below the second `---` is the about text. Release notes go under it, newest first:

    ## 0.1.0 (2026-12-22)
    - First playable build

To swap a picture, upload a new one to `art/` with the same name.

Changes show up when a launcher starts, checks for updates, or is reopened after a few minutes. GitHub itself can take about five minutes to pass an edit along.

## Add a game

Add a page to `games/`, then add it to the list in `catalog.json`:

    { "id": "new-game", "listing": "games/new-game.md", "builds": {} }

The order in that list is the order in the launcher. `builds` is filled in by the release tool, so leave it alone.
