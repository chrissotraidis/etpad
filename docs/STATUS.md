# ETPad status

## Release hold: TV/HDMI retest

TV and HDMI changes merged on `main` after `v0.1.1` are intentionally held from a public GitHub Release until verified by hand on a physical TV with a controller. TV display and audio behavior often needs iterative hardware fixes, so `v0.1.1` stays the latest public release until that check passes.

Merged PRs on `main` waiting on the next release:

- [#6](https://github.com/chrissotraidis/etpad/pull/6): Stop ETPad crashing when the TV disconnects, 0.1.1 (3).

## To do: week of 7 December 2026

1. **TV retest (Chris).** 0.1.1 (3) with [#6](https://github.com/chrissotraidis/etpad/pull/6) (a crash when the TV disconnects) is on Chris's iPad. 0.1.1 is published, so a pass is released as 0.1.2 with the player check before and after.
