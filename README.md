# Omelette Quest

A 2D caveman platformer. Outrun the velociraptors and pterodactyls across 10 levels, climb the volcano, and beat the T-Rex Queen to win her egg. Then cross the toxic swamp and face the Venomous Flytrap.

**Play:** https://nugehs.github.io/omelette-quest/

## Controls

| Key | Action |
| --- | --- |
| ← → / A D | Move |
| Space / W / ↑ | Jump |
| ↓ | Drop through a platform |
| J / X | Swing your club |
| P | Pause |

## Rules

- You have 10 hearts. Raptors, pterodactyls and flower minions each take one when they hit you.
- Your club does 2 damage; raptors and pterodactyls have 10 hearts each, flower minions have 6.
- Berries appear now and then and restore 2 hearts.
- Each boss guards a relic. There are five to collect.
- Level 11, T-Rex Queen: dodge her charge (2 hearts) on the platforms so she crashes into the wall, then club her while she is dazed. Her stomp summons pterodactyls.
- Level 22, Venomous Flytrap: it lunges and chomps, whips with its roots (3 hearts each), and spits flower minions. Only its roots can be hurt, and only while they glow.

## Adding the next boss

The `BOSSES` table in `index.html` has a row for each planned boss. Give a row its `name`, `got`, `sub`, `hint`, `make`, `update`, `strike` and `draw`, then raise `LAST_LEVEL`. Levels 23 and up also need their own theme next to `isSwamp`.

To play-test, open `index.html?unlock` for every level, or `index.html?level=22` to jump to one.

The whole game is one file, `index.html`, with no build step.
