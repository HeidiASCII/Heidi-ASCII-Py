# FIRESIDE MAGIC

Christmas Eve · ASCII Code Art by heidi.ascii, 2026

![FIRESIDE MAGIC](images/preview.gif)

## Artist's Note

A dark room on Christmas Eve, lit only by the moon. A magic spark flies in through the window,
and everything it passes wakes up: the fire catches, the stockings drop onto their hooks, the wreath spins in,
the tree grows and lights up, presents bounce down, and "Merry Christmas" jumps in letter by letter.
The cat on the rug sleeps through all of it.

| the spark | the tree | merry christmas |
|---|---|---|
| ![](images/01_spark.png) | ![](images/02_tree.png) | ![](images/03_merry_christmas.png) |

## Technology

Python · NumPy · Pillow · pygame-ce

## Creative Process

1. Painting: the room and every object are painted as flat 2D shapes in code, each object on its own layer.
2. Light: the moon, the fire, the candles and the spark each light the room, and the light changes the characters.
3. Magic: each object forms out of scrambling glowing symbols, swept on by the spark's path.
4. Motion: objects rise, drop and swing, spin in, grow and wobble, or fall and bounce.
5. ASCII rendering: every layer becomes a grid of characters, from dim  .  to bright  @ , in its own colours.

## Technical Concepts

Layered 2D painting · per-cell light maps · brightness-to-character ramps · catmull-rom flight path
Easing with overshoot · damped swings and bounces · procedural fire from value noise · additive glow

## Source Code

The full Python source is free and included in this folder.

```
pip install -r requirements.txt
python fireside_magic.py
```

Space pause, R restart, S screenshot, Esc quit.

Rules for using this code:
- Run it and read it for your own personal, non-commercial enjoyment.
- Credit "by heidi.ascii" with a link to [instagram.com/heidi.ascii](https://www.instagram.com/heidi.ascii) whenever you show or share it.
- Don't sell it or use it commercially, and don't re-upload it as your own.
- No AI use: don't train models on it, and don't paste it into AI tools to copy, rewrite or imitate it.

Full terms: [LICENSE.txt](LICENSE.txt)

---

Artist: heidi.ascii · Instagram [@heidi.ascii](https://www.instagram.com/heidi.ascii)
© 2026 heidi.ascii. All rights reserved. Images and video in this repository may not be reused without permission.
