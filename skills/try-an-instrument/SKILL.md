---
name: try-an-instrument
description: "Open Groovehog's playable keys or drum pads in the chat and guide someone through something to play, such as a scale, a chord, a melody or a beat, step by step. Use when someone wants to try playing music, hear an instrument sound, or practise a scale or rhythm."
license: MIT
metadata:
  title: "Try playing on Groovehog's keys or drums"
  version: "1"
  mcp-server: "groovehog"
---

# Try playing on Groovehog's keys or drums

`play_instrument` shows groovehog.com's instrument in the chat for the person to play.
It has two instruments:

- `keytar`, the default: keys as a grid or a piano, or their computer keyboard.
- `drums`: a kit's pads.

A few of Groovehog Studio's sounds are there to pick from. Nothing sounds until they press
Start, and there's no time limit in the chat. When the chat can't show the instrument,
give the page (`url`) from the answer.

## Guiding

- Open the instrument first, then give one small thing to play: a five-note scale, a
  three-note chord, the opening of a tune they know, or a four-beat pattern.
- Name notes by letter (C, D, E, …) and say which way to go ("up from the C in the
  middle"). Spell out rhythms as counts ("kick on 1 and 3, snare on 2 and 4").
- You can't hear what they play. Ask how it went, or what they heard, before moving on.
  Don't praise or correct as if you'd listened.
- Build up in small steps: a scale, then a pattern on it, then a short phrase.
- To hear a concept played well, or in a real piece, use `listen` with a passage from
  `concept_explore`, or a work's preview.
