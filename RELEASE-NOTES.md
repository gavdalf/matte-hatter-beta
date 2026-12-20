# Matte Hatter release notes

## 0.4.10 beta (20 December 2026): steadier Pause and Start, People enhancement removed

- Pausing while a frame is being replaced, then pressing **Start**, now always rebuilds that frame. Before, a late
  Pause could bring back the wrong matte.
- Pressing **Start** refreshes the Viewer, so the recovered matte appears without scrubbing the timeline.
- Going back to a shot that is already tracked no longer tracks the same frames twice (about 30% faster to return).
- Fixes a Nuke 17 crash when reopening some saved scripts, and repeated Viewer progress errors while Nuke is idle.
- **People enhancement (MatAnyone 2) is removed.** Updating deletes its files (about 200 MB). Scripts saved with it
  open normally and use the ordinary matte; add a **Keep area** correction where you relied on it.
- Mattes, models, LTX Detail and settings are otherwise unchanged. **More → Restore** in the installer goes back to
  your previous version.

## 0.4.6 beta (10 December 2026): beta tester fixes

- Outside its processing range a node's matte is now empty (black) in every Preview mode, so several Matte Hatter
  nodes combine cleanly. It used to pass the plate's own alpha through, which is usually white.
  ([#1](https://github.com/gavdalf/matte-hatter-beta/issues/1))
- **Cache location** sets where working results go, with a folder button. Left empty, it follows Nuke's disk cache
  folder when that is on another drive. ([#3](https://github.com/gavdalf/matte-hatter-beta/issues/3))
- **Bake folder** has a folder button and now defaults to Documents → Matte Hatter → Bakes.
  ([#2](https://github.com/gavdalf/matte-hatter-beta/issues/2))
- **Bake range** reads **Cancel Bake** while a bake runs. Process range, People and LTX Detail already had Cancel.
  ([#4](https://github.com/gavdalf/matte-hatter-beta/issues/4))
- Mattes inside the processing range are bit-identical to 0.4.5.

## 0.4.5 beta (9 December 2026)

- New beta terms: free for personal use and testing; commercial use is by agreement during the beta (see the Terms
  in the README, or "Terms of use.txt" in the installer).
- Updating from 0.4.4 keeps your settings and models. Restore takes you back to 0.4.4.
- Nothing else changes: mattes, People and bakes are bit-identical to 0.4.4.

## 0.4.4 beta (3 December 2026): first public beta

- **No licence file needed.** Download it and install it.
- The node's Licence line and the **Add licence…** menu item are gone.
- Updating from 0.4.0 to 0.4.3 works as before. A licence file from an earlier version is ignored; you can leave it
  or delete it.
- Nothing else changes: mattes are bit-identical to 0.4.3.

## Earlier private betas

- **0.4.3:** fixed Nuke quitting, with no message, when it opened a saved script containing a Matte Hatter node.
  Scripts saved on one Mac or user account open cleanly on another.
- **0.4.2:** signed with Apple Developer ID and notarised by Apple, so macOS opens the installer normally.
- **0.3.12:** LTX Detail about 25% faster (five model steps instead of eight).
- **0.3.11:** faster Process range and forward tracking: the next frame is prepared while Nuke finishes the current
  one (about 0.3 s less per 4K frame).
- **0.3.10:** edge finishing moved to native code (about 0.3 s less per 4K frame); the SAM3 model is prepared once per
  Mac and reused.
- **0.3.9:** 4K frames render in about 2.3 s instead of 5.1 s with the default settings.
- **0.3.8:** a new installer window that checks the Mac first, with one main button, Restore and Remove everything.
- **0.3.5:** jumping to an untracked frame pauses tracking and says where to start, instead of rebuilding the
  tracking up to it.
- **0.3.4 and 0.3.3:** LTX Detail works on the main subject only, and only on its region: up to 3x faster.
- **0.3.0:** cleaner edges for new nodes, optional LTX Detail, and people enhancement.

The 0.3.9 to 0.3.11 speed-ups kept every matte bit-identical to the version before.
