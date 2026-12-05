# Football AI Skills

Eight free Claude skills for grassroots football coaches. Each skill is one `SKILL.md` file that tells Claude how to do one coaching job well.

**[Join AI Football Skool (free)](https://www.skool.com/aifootball)** for the lesson that walks you through adding them, and to share the skills you write yourself.

## The skills

| Skill | What it does |
|---|---|
| [`plan-session`](skills/plan-session/SKILL.md) | Plans one training session from the age group, the number of players, the time and the space |
| [`match-reflection`](skills/match-reflection/SKILL.md) | Asks five short questions after a match and gives you one focus for the next session |
| [`player-feedback`](skills/player-feedback/SKILL.md) | Turns what you have seen into a short, fair note for a player, a parent or your records |
| [`parent-message`](skills/parent-message/SKILL.md) | Drafts a clear message for the parents' group chat or one parent. You send it |
| [`training-register`](skills/training-register/SKILL.md) | Keeps attendance in a CSV file and shows who has missed sessions |
| [`equal-game-time`](skills/equal-game-time/SKILL.md) | Plans substitutions so every player gets a fair share of minutes |
| [`match-day-plan`](skills/match-day-plan/SKILL.md) | Writes a one-page plan for the next match: shape, roles, team talk |
| [`small-sided-game`](skills/small-sided-game/SKILL.md) | Designs a small-sided game with one rule linked to the skill you choose |

## Your first win in 10 minutes

1. Download the repo and zip the `plan-session` folder (steps below).
2. Upload it to Claude under **Settings**, then **Capabilities**, then **Skills**.
3. Ask: `Plan a 60 minute session for 12 U10s on passing, half a pitch, 12 balls and 30 cones`.

You get an arrival game, a practice, a game and a kit list, with a change for 2 more or 2 fewer players. Check it, change what you do not like, and run it.

This is the shape of the answer (made-up team):

```
Session: Passing and receiving, U10, 12 players, 60 minutes
Focus: Pass, then move to a new space.

1. Arrival game (10): 4 grids of 10 x 10 metres, 3 players per grid, 1 ball. Pass to a
   team mate, then move to a new space.
2. Practice (20): 30 x 20 metres, 3 teams of 4. Two teams keep the ball, one defends.
3. Game (20): 5v5 plus 2 on the sides. A goal only counts after 4 passes.
4. Finish (10): 2 questions to ask the players.

Kit list: 12 balls, 30 cones, 2 sets of bibs
```

More sample answers are in [`examples/`](examples/). Changes are in [`CHANGELOG.md`](CHANGELOG.md).

## Add them to Claude on the web or the desktop app

1. Download this repo: select **Code**, then **Download ZIP**, and unzip it.
2. Zip one skill folder on its own, for example `skills/plan-session`, so the zip holds the `plan-session` folder with `SKILL.md` inside.
3. In Claude, open **Settings**, then **Capabilities**, and check that Skills are switched on.
4. Upload the zip under **Skills**.
5. Start a new chat and ask: `Plan a 60 minute session for 12 U10s on passing`.

Repeat steps 2 and 4 for each skill you want. The names of the menus can change as Claude updates. If they look different, search the Claude help pages for "skills".

## Add them to Claude Code

Copy the folders into your project's `.claude/skills/` folder, or into `~/.claude/skills/` to use them in every project:

```
git clone https://github.com/360tft/football-ai-skills.git
mkdir -p ~/.claude/skills
cp -r football-ai-skills/skills/* ~/.claude/skills/
```

Start `claude` and ask for a session plan.

## Want the full kit?

[360tft/football-coach-os](https://github.com/360tft/football-coach-os) has these eight skills, plus two more that read your team file, set up in a ready folder with a team file, a `CLAUDE.md` that makes Claude your coaching assistant, and the steps to connect FootballGPT.

## Children's details

Every skill keeps players to first names or initials and never stores dates of birth, addresses, phone numbers or medical details. Follow your club's and your football association's safeguarding policy at all times.

## Write your own

Copy a skill folder, rename it, and change the `name`, the `description` and the steps. The `description` tells Claude when to use the skill, so write the words a coach would say. Share what you build in [AI Football Skool](https://www.skool.com/aifootball).

## Who made them

Kevin Middleton, 360TFT. UEFA Licensed, coached since 2010, coached over 1,000 players, worked at every level of the game.

## Licence

MIT. See [`LICENSE`](LICENSE).
