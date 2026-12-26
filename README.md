# Kingdom Builder randomizer

A one-page web app that deals a random setup for the board game Kingdom Builder, using any mix of the base game and its expansions.

## What it does

- Deals four boards, each turned at random, and draws them as a hex map to match against the real ones.
- Deals three scoring cards, plus a task card for each Crossroads board.
- Lists the other pieces to set out: nomad tiles, location tiles, mini expansion pieces and the start player.
- Lets you keep or swap any single board or card, undo, and copy the setup as text.
- Remembers your choices in your browser.

**Expansions:** Nomads, Crossroads, Marshlands, Harvest.

**Mini expansions (Queenies):** Capitol, Caves, Island, Emperor's Choice.

## Running it

Open `index.html` in a browser. There is nothing to install or build. The only thing it loads from elsewhere is its fonts, from Google Fonts, and it works without them.

To host it with GitHub Pages, go to Settings, then Pages, choose "Deploy from a branch", and pick `main` and `/ (root)`.

## Accuracy

The Tavern, Paddock, Oasis, Farm, Oracle and Tower boards and both sides of the Island have been compared with pictures in the official rules sheets. The other 18 boards have not. If one differs from your copy, please open an issue.

The rules text is a set of short reminders. The rulebook and cards have the final word.

## Credits

- Kingdom Builder was designed by Donald X. Vaccarino and is published by Queen Games. This is an unofficial fan project with no connection to either.
- Board layouts were taken from [torgoton/kbc](https://github.com/torgoton/kbc).
- Lists of boards and cards were checked against [mcdemarco/kingdom-builder-randomizer](https://github.com/mcdemarco/kingdom-builder-randomizer), which is in the public domain.
