# Trance Meter

Every player and mob in PixelTrance has two values:

| Meter | What it means |
|---|---|
| **Focus** | How strongly the subject's attention is caught. This is a backend system not shown to the players. |
| **Trance** | How deeply hypnotized the subject is. This is the represented by the trance bar. |

---

## Building Focus and Trance

A hypnotic source (a ticking [Pocket Watch](Hypnotic%20Tools.md#pocket-watch) or a lit [Spiralite Lamp](Hypnotic%20Tools.md#spiralite-lamp)) sends out a pulse several times per second. Each pulse that lands on a subject:

1. Adds **Focus** until Focus reaches 100
2. Adds **Trance** once Focus is full

A "pulse" only lands if the subject:

- is within **8 blocks** of the source
- is **looking straight at it** (the further away, the more precisely they have to look)
- has a **clear line of sight** (solid blocks block the view, but clear glass and glass panes don't)

Each source affects **one subject per pulse**: the one with the highest Focus, or the closest one if Focus is tied.

---

## Decay

As soon as the pulses stop landing, the meters start to drain:

- There's a short **grace period of half a second** after the last pulse.
- Then, **every half second**:
  - if Focus is above 0, it drops by **10**
  - if Focus is at 0, Trance drops by **5**

The [Hypnotized](Trance%20States.md#the-hypnotized-effect) status effect stops all decay while it lasts.

---

## The HUD bar

Players see their Trance as a row of **9 purple spiral icons** above the hunger bar.

- From **50 Trance**, the icons start to **sway in a wave**, and the wave grows as Trance rises.
- Focus has no bar. Press **L** to check it (see [Commands & Controls](Commands%20and%20Controls.md)).

---

## Things that reset your meters

- **Dying** resets your Focus and Trance to 0.
- **Logging out** resets your Focus and Trance to 0.
