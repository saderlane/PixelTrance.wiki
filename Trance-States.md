# Trance States

It wouldn't be a hypnosis mod if hypnosis didn't do anything.

---

## Mobs

| State | When | What the mob does |
|---|---|---|
| **Normal** | Focus 0 | Normal mob behavior. |
| **Focus Locked** | Focus above 0 | Stops moving and **stares at the source**. |
| **Entranced** | Trance 100 | **Follows the source** slowly. |

Focus Lock is all-or-nothing for mobs: even a little Focus holds their attention.

Once the source stops, the mob keeps staring until its Focus drains (about 5 seconds), then stops following as soon as its Trance drops below 100.

### Immune mobs

These mobs can't be hypnotized:

- Iron Golem
- Snow Golem
- Enderman
- Warden
- Bosses (Ender Dragon, Wither, and modded bosses that are tagged as bosses)

---

## Players

| Trance | Effects |
|---|---|
| **0–49** | The trance bar fills. No other effects. |
| **50+** | A **purple vignette** fades in at the edges of the screen and gently pulses. A **binaural tone** starts to play quietly. The trance bar starts to **sway**. Looking into a lit [Spiralite Lamp](Hypnotic%20Tools.md#spiralite-lamp) shows **subliminal words**. |
| **80+** | The vignette and binaural tone are at **full strength**. |
| **100** | **Fully entranced.** Your hypnotist can send you messages with [`/suggest`](Commands%20and%20Controls.md#suggest). |

Currently nothing keeps the player from looking away but I plan to fix that.

---

## The Hypnotized effect

**Hypnotized** is also status effect:

```
/effect give <target> pixeltrance:hypnotized <seconds>
```

While it lasts, the target:

- gains about **3 Trance per second**, without needing Focus,
- has its Focus and Trance **frozen** (no decay),
- moves **25% slower**.

It works on both mobs and players.

---

## Planned

These are on the Roadmap but **not in the mod yet**:

- **30–50% Trance:** blurred screen edges, delayed tooltips.
- **70%+ Trance:** no jumping or sprinting.
- **100% Trance:** a trance prompt in the center of the screen, and players following their hypnotist.
- **Screen pull:** your camera gets drawn toward whatever is holding your Focus.
- **Escaping:** shaking the mouse to struggle and/or a pattern mini-game.
