# Relic Quest

A 2D caveman platformer. Outrun the velociraptors and pterodactyls across 10 levels, climb the volcano, and beat the T-Rex Queen to win her egg. Then cross the toxic swamp and face the Venomous Flytrap, and follow the coral coast to Emperor Sharktooth's flooded hall.

**Play:** https://nugehs.github.io/relic-quest/

## Controls

| Key | Action |
| --- | --- |
| ← → / A D | Move |
| Space / W / ↑ | Jump |
| ↓ | Drop through a platform |
| J / X | Swing your club |
| B (hold) | Block with your club |
| P | Pause |

On a phone or tablet, buttons appear on screen for all of these. It works upright, but sideways gives a bigger picture.

## Rules

- You have 10 hearts. Raptors, pterodactyls, flower minions, crabs and fish each take one when they hit you.
- Your club does 2 damage; raptors and pterodactyls have 10 hearts each, flower minions and crabs have 6, fish have 2.
- A block stops all the damage from the side you are facing. Hold B for as long as you like, but you move slowly and cannot swing while blocking. Blocking a boss knocks it back.
- Berries appear now and then and restore 2 hearts.
- Each boss guards a relic. There are five to collect.
- Level 11, T-Rex Queen: dodge her charge (2 hearts) on the platforms so she crashes into the wall, then club her while she is dazed. Her stomp summons pterodactyls.
- Level 22, Venomous Flytrap: it lunges and chomps, whips with its roots (3 hearts each), and spits flower minions. It has 100 health and only its roots can be hurt.
- Level 33, Emperor Sharktooth: he bites and charges (3 hearts) and spits bubbles (1 heart each). Your club cannot hurt him. Swing at a bubble to send it back (a block only pops it): each one that lands takes 5 of his 100 health.

## Adding the next boss

The `BOSSES` table in `index.html` has a row for each planned boss. Give a row its `name`, `got`, `sub`, `hint`, `make`, `update`, `strike` and `draw`, then raise `LAST_LEVEL`. Levels 34 and up also need their own theme next to `isCoast`.

To play-test, open `index.html?unlock` for every level, or `index.html?level=22` to jump to one.

The whole game is one file, `index.html`, with no build step.
