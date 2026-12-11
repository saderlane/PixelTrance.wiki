## Hypnotizing another player

It works the same way as with mobs, but the player subjects don't have mechanical effects yet:

1. The hypnotist holds a ticking [Pocket Watch](Hypnotic%20Tools.md#pocket-watch).
2. The subject stands **within 8 blocks** and **looks at the hypnotist's face**: crosshair on or very close to their head, with a clear line of sight.
3. Focus builds, then Trance. It takes about **16 seconds** to reach full Trance.

There's no way to force a player's camera onto you yet, so **the subject chooses whether to look**. Looking away is enough to break the effect, which drains over the next ~15 seconds.

## What the subject experiences

- The trance bar fills.
- At **50+ Trance**: a purple vignette, a binaural tone, and a swaying trance bar.
- At **100 Trance**: the hypnotist can send them messages.

The subject can still move, look around, and play normally the whole time. Full details are on [Trance States](Trance%20States.md#players).

## Suggestions

Once the subject is at 100 Trance, their hypnotist can type:

```
/suggest <player> <message>
```

The message fades in at the center of the subject's screen for about 6 seconds. Only the player whose watch hypnotized them can do this. See [Commands & Controls](Commands%20and%20Controls.md#suggest).

## Spiralite Lamps

A lit [Spiralite Lamp](Hypnotic%20Tools.md#spiralite-lamp) affects any player who stares into it. Above 50 Trance, it also shows them subliminal words. Lamps aren't anyone's hypnotist, so they can't be used with `/suggest`.

---

## Etiquette

Don't be a prick, don't be inappropriate with the `/suggest` command, etc.

I don't want to have to put in mod-side safeguards but I will if I get enough complaints.

## Planned

These aren't in the mod yet:

- A server-side **consent mode** and config options for trance rules.
- **Mind Duel**: a mini-game alternative to passive induction.
- Entranced players **following** their hypnotist.
- Screen pull that draws a subject's view toward the hypnotist.
