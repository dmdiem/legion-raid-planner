# Legion Raid Planner

A one-page cheat sheet for MapleStory's Legion Champion Raid with 5 champions. It's a single static file (`index.html`), so any static host can serve it.

## Using it

- **Cheat sheet:** one row per stage, one card per phase. The big number is the champ on the field; the list underneath is what to press, in order, with "then swap to" between champs. Press **Start** when the raid begins, then hover the mouse over the page and scroll: each wheel notch moves one stage. Arrow keys work too.
- **Your champs:** rank your champs 1 to 5 (in-game list order) from strongest to weakest, and the plan gives the hardest bosses to your strongest.
- **4 champs (70k tech):** the older 4-champion rotation, for comparison.

The ranking is saved in each visitor's own browser.

## Editing the plan

The plan is the `NEW` array near the top of the script in `index.html`. On every load the page checks it and prints the result to the browser console: each skill against its cooldown (Mini and Burst share a timer), Ascent kept out of Burst windows (it ignores damage multipliers), each champion's field time, and each champion's energy going into the bosses. Phase lengths for the checks are in `DEF`.

## The numbers behind it

Phase lengths, energy drain and refill, and the boss positions come from one recorded run that reached stage 6. Energy starts at 50%, drains about 1% a second on the field and refills about 0.25% a second on the bench. Each champion gets about 2:15 of real time, since the field clock pauses for a couple of seconds each phase.

## Hosting

The repository is private. To give it a public address:

- **Cloudflare Pages:** create a Pages project, connect this repository, leave the build command empty and set the output directory to `/`. Cloudflare can read private repositories.
- **GitHub Pages:** make the repository public, then turn on Pages from the `main` branch.
