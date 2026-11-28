# Football AI Skills

Five free Claude skills for grassroots football coaches. Each skill is one `SKILL.md` file that tells Claude how to do one coaching job well.

**[Join AI Football Skool (free)](https://www.skool.com/aifootball)** for the lesson that walks you through adding them, and to share the skills you write yourself.

## The skills

| Skill | What it does |
|---|---|
| [`plan-session`](skills/plan-session/SKILL.md) | Plans one training session from the age group, the number of players, the time and the space |
| [`match-reflection`](skills/match-reflection/SKILL.md) | Asks five short questions after a match and gives you one focus for the next session |
| [`player-feedback`](skills/player-feedback/SKILL.md) | Turns what you have seen into a short, fair note for a player, a parent or your records |
| [`parent-message`](skills/parent-message/SKILL.md) | Drafts a clear message for the parents' group chat or one parent. You send it |
| [`training-register`](skills/training-register/SKILL.md) | Keeps attendance in a CSV file and shows who has missed sessions |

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

[360tft/football-coach-os](https://github.com/360tft/football-coach-os) has these five skills set up in a ready folder with a team file, a `CLAUDE.md` that makes Claude your coaching assistant, and the steps to connect FootballGPT.

## Children's details

Every skill keeps players to first names or initials and never stores dates of birth, addresses, phone numbers or medical details. Follow your club's and your football association's safeguarding policy at all times.

## Write your own

Copy a skill folder, rename it, and change the `name`, the `description` and the steps. The `description` tells Claude when to use the skill, so write the words a coach would say. Share what you build in [AI Football Skool](https://www.skool.com/aifootball).

## Who made them

Kevin Middleton, 360TFT. UEFA Licensed, coached since 2010, coached over 1,000 players, worked at every level of the game.

## Licence

MIT. See [`LICENSE`](LICENSE).
