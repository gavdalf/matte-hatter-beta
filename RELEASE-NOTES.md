# Matte Hatter release notes

## 0.4.4 beta (3 December 2026): first public beta

- **Free for everyone.** Matte Hatter no longer needs a licence. Download it, install it and use it on any project.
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
