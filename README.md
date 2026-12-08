# Classical Dance Shot Planner

A second agent skill, built with the Vibe Coding Assistant skill:
plan continuation shots for a classical dance short film without
breaking continuity.

Locked across every shot: same dancer, same plain classical dance
costume, same ancient building, 2.35:1, about 10 seconds per shot,
warm light on the dancer and cool tones in the shadows.

## Layout

```text
classical-dance-shot-planner/
  SKILL.md                              # the skill instructions
  skill.yaml                            # skill metadata
  README.md                             # this file
  examples/
    opening-continuation.md             # worked example: three ~10s shots
```

## Worked example

`examples/opening-continuation.md` plans the three continuation shots
for the film's opening, generated 2026-12-05:

1. Sleeve and raised-wrist close-up — slow push in.
2. Wide low-angle rotating shot under the eaves.
3. Dusk closing wide shot — slow pull back.

## Status

Draft, built 2026-12-07 with `vibe-coding-assistant/scripts/new_skill.py`.
Not yet uploaded to GitHub — uploading it would make it a second
public repo alongside
[lux67941-ai/vibe-coding-assistant](https://github.com/lux67941-ai/vibe-coding-assistant).
