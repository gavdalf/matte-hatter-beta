# Matte Hatter 0.4.6 beta: user guide

AI mattes of people and objects inside Nuke, running on your Mac. Nothing is sent over the internet (the optional
LTX Detail download is the only time Matte Hatter goes online).

## Requirements
- A Mac with Apple Silicon (M1 or later), macOS 15 or later
- Nuke 17
- About 5.2 GB of disk space for the install, plus room for caches and baked frames. Keep at least 20 GB free for
  your first shot.
- LTX Detail only: 64 GB of memory and about 45 GB more disk space

## Install, update and remove
1. Save your work and quit Nuke. (The installer waits while Nuke is open and carries on by itself when it quits.)
2. Open the `.dmg`, then **Matte Hatter Installer**. It is signed and notarised by Apple. The first time, macOS checks
   it for a minute or two; some macOS versions also ask whether to open an app from the internet: click **Open**.
3. The installer checks your Mac, macOS, Nuke 17 and free space, then shows one main button: **Install**,
   **Update to 0.4.6**, **Repair** or **Open Nuke**, depending on what is already there.
4. Optional: tick **Also install LTX Detail** first (see below), or add it later.

Everything goes into your own Library folder, `~/Library/Application Support/MatteLab`, with one marked block in
`~/.nuke/init.py`. Keep the disk image somewhere you can find it: you need it for Repair and Remove, but it does not
need to stay open while you work.

**More** in the installer has:
- **Restore <version>**: go back to the version you had before an update.
- **Remove everything…**: removes Matte Hatter, its models, LTX Detail and caches. Saved scripts, bakes and renders
  are never touched.
- **View log**: what went wrong if an install fails (logs are in `~/Library/Logs/MatteLab`).

## Your first matte
1. In Nuke, choose **Matte Hatter → Matte Hatter** from the Nodes menu, or press Tab and type *Matte Hatter*.
   Connect a Read node and view the Matte Hatter node.
2. **Processing range:** **Set range from** copies the Input, Project or Viewer In/Out range into From and To, or type
   them. Tracking, People and Bake all use this range. Start with a short section of your shot.
3. **Select the subject:** the **Viewer tool** is **Add box** on a new node. Drag a box around the subject in the
   Viewer. **Add point** clicks a point instead; **Point selects** sets how much a point takes (the whole object, a
   large part, a part, or a tiny detail).
4. Press **Start tracking** and play forwards or backwards. Matte Hatter tracks each frame as playback reaches it.
   The button now reads **Pause**; press it to stop. Frames already done stay, and reopened scripts always start
   paused.
5. **Preview** chooses what the Viewer shows: source + alpha, the matte, a cutout, a selection overlay and more.
   Baking always uses its own output format.

Jumping to a frame that hasn't been tracked yet doesn't track all the frames up to it. Tracking pauses and the
Viewer tells you which frame to go to: go there, press **Start tracking** and play.

**Process range** tracks the whole range in one go instead of during playback.

## More than one subject
- Draw another box (or point) for each extra object. Tick **Keep adding selections** to draw several in a row.
- **Selected object** picks which one the object controls apply to: **Include in matte**, **Solo this object**,
  **Delete object**, and **Group all objects** to treat them as one.
- **Find objects** (under Text options) selects objects from a typed description.

## Correcting a frame
- Pick **Keep area** and click on a part that is missing, or **Remove area** and click on a part that shouldn't be
  there. It corrects the selected object on that frame, and tracking carries the fix on from there.
- **Select / move** lets you drag or delete existing boxes and points. **Remove this correction key** undoes the
  corrections on the current frame.
- Nuke's own Undo works too.

## Matte quality
- **Matte type:** **Refined edges** (the default) estimates fine hair and partial transparency. **Soft selection**
  and **Hard selection** use the tracked shape directly.
- **Clean selection** and **Finish edges** hold the settings for filling holes, steadying moving edges and following
  image detail. New nodes start with settings that suit most shots.

## People enhancement (optional)
For one selected person, press **Process people**. It runs MatAnyone 2 over the processing range. When it finishes,
turn on **Use people enhancement**; turn it off to compare with the base matte.

After heavy smoke or a full occlusion, people enhancement can lose some of the body. Compare with the base matte, and
add a **Keep area** correction where needed.

## LTX Detail (optional)
High-detail hair refinement for the main subject of the shot, using the LTX-2.5 video model. It needs 64 GB of
memory and about 20 GB of it free while it runs: close large apps first.

**Installing it:** tick **Also install LTX Detail** in the installer, use **More → Install LTX Detail…**, or press
**Install LTX Detail…** in the node's LTX Detail section. It asks one question:
- **Download (about 45 GB)** from Lightricks' pages on Hugging Face. You need a free Hugging Face account, to accept
  access on both [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) and
  [Lightricks/LTX-2.5-22b-IC-LoRA-Alpha-Gen](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Alpha-Gen)
  (approval is instant), and a **Read** token from
  [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens). The installer shows these steps with links
  and keeps the token in your Keychain. The download can be paused and resumes where it stopped.
- **Use files I already have…** installs from a folder that holds the model files. Nothing is downloaded.

**Using it:** press **Process LTX detail** (about 4.5 minutes for 9 frames at 1080p), then turn on **Use LTX Detail**
to compare. Only the main subject (the one that fills most of the frame over the shot) is refined; every other object
keeps its ordinary matte. **Remove LTX Detail** frees the disk space again.

## Keeping your mattes
- Working results last until Nuke quits, then the temporary folder is removed. To keep frames, **Bake range** or
  render a Write node.
- **Cache location** (in **Bake and playback**) chooses where working results go. Pick a fast drive with plenty of
  space. Left empty, Matte Hatter uses Nuke's disk cache folder (**Preferences → Performance → Caching**) if that is
  on another drive, otherwise your user Caches folder. Changing it starts a fresh cache, so track or process again.
  To use it for every new node, set it as a knob default.
- Outside its processing range a node's matte is empty (black), so several Matte Hatter nodes combine cleanly.
- **Bake range** writes the matte for the processing range to **Bake folder** (use its folder button; the default is
  Documents → Matte Hatter → Bakes). While it runs, the button reads **Cancel Bake**. **Bake format** chooses EXR (alpha, cutout, or source +
  alpha; half float unless you tick **32-bit float EXR**) or a 16-bit or 8-bit PNG mask.
  **Create Read node** adds a Read of the baked frames to your script.
- Bakes, Write renders and LTX Detail results stay until you delete them.

## If something goes wrong
- The node's **Status** line says what it is doing and why it stopped, for example "Only 13.8 GB memory available".
- Quit Nuke and open the installer: **Repair** checks and fixes Matte Hatter's own files.
- Please [open an issue](../../../issues) with your Mac model and memory, macOS and Nuke versions, what you did, the
  frame, and what the Status line said.
