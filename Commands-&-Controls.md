## Keybinds

You can rebind these under **Options → Controls → Key Binds → Pixel Trance**.

| Key | Name | What it does |
|---|---|---|
| **K** | Hypnosis Status | Shows your current Trance in chat. |
| **L** | Focus Status | Shows your current Focus in chat. |

---

## Commands

### `/suggest`

```
/suggest <player> <message>
```

Shows `<message>` in the center of the target's screen for a few seconds.

It only works if:

- You're the target's **hypnotist**, meaning your [Pocket Watch](Hypnotic%20Tools.md#pocket-watch) was the last thing to hypnotize them.
- The target is at **100 Trance**.

Otherwise you'll get *"heard nothing: Subject not hypnotized"* (you're not their hypnotist) or *"heard nothing: Trance not completed"* (they aren't at 100 yet).

Anyone can use this command.

---

### `/trance` and `/focus` *(operators only)*

Admin and testing commands that change a player's meters directly.

```
/trance set <0-100> [players]
/trance add <0-100> [players]
/trance sub <0-100> [players]

/focus  set <0-100> [players]
/focus  add <0-100> [players]
/focus  sub <0-100> [players]
```

- Leave out `[players]` to target yourself.
- Values stay between 0 and 100.
- These commands only affect **players**.

---

### Hypnotized effect

```
/effect give <target> pixeltrance:hypnotized <seconds>
/effect clear <target> pixeltrance:hypnotized
```

Steadily raises Trance, freezes decay, and slows movement. Works on mobs and players. See [Trance States](Trance%20States.md#the-hypnotized-effect).
