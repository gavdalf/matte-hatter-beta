# Matte Hatter · Public beta

<img src="images/matte-hatter.png" alt="Matte Hatter" width="160" align="right">

**AI mattes of people and objects inside Nuke, running on your own Mac.**
Made by **Gavin Whittaker**.

[![Watch the Matte Hatter showcase on YouTube](https://img.youtube.com/vi/ZyVktStNWTA/maxresdefault.jpg)](https://youtu.be/ZyVktStNWTA)

**[Watch the 1-minute showcase on YouTube](https://youtu.be/ZyVktStNWTA)**: every matte in it is a real Matte Hatter render.

**[Watch the step-by-step tutorial on YouTube](https://youtu.be/4Y_ofDvxjc4)** (5½ minutes, with chapters): installing it, selecting and tracking, correcting a frame, the inputs, matte types, LTX Detail and baking.

> **Beta.** Matte Hatter is free for personal use and testing. Commercial use is by agreement during the beta
> (see [Terms](#terms)). Expect rough edges, and please
> [report anything odd](../../issues).

---

## What it does

- **Select and track.** Draw a box or click a point on the subject, press **Start tracking** and play. Matte Hatter
  follows the subject through the shot with SAM3, a video segmentation model, and gives you a matte with soft,
  refined edges for hair and motion blur.
- **Several subjects.** Add more boxes or points for more objects, each with its own matte. Group them, solo one, or
  leave one out of the final matte.
- **Correct it on the frame.** **Keep area** and **Remove area** points fix a frame where the tracking slips, and the
  fix carries on through the shot.
- **People enhancement (optional).** For a selected person, **Process people** runs MatAnyone 2 over the range for
  steadier, more detailed hair and body edges. Turn it on and off to compare.
- **LTX Detail (optional).** High-detail hair refinement with the LTX-2.5 video model, for Macs with 64 GB of memory.
  See [LTX Detail](#ltx-detail-optional) below.
- **Apple Vision modes.** Quick foreground, people and interactive mattes using Apple's own frameworks.
- **Bake and keep.** **Bake range** writes the matte to PNG or 32-bit EXR files, and **Create Read node** brings them
  back into your script. Saved scripts reopen with their mattes.

Everything runs locally on your Mac. Nothing is uploaded anywhere.

## Requirements

| | |
|---|---|
| Mac | Apple Silicon (M1 or later), macOS 15 or later |
| Nuke | Nuke 17 |
| Disk | About 5.2 GB for the install, and at least 20 GB free for your first shot (caches and baked frames) |
| LTX Detail (optional) | 64 GB of memory and about 45 GB more disk space |

The installer checks your Mac, macOS, Nuke and free space before it installs anything. Matte Hatter has been tested
on an M4 Max with 64 GB, macOS 27 and Nuke 17.0v4. Other Macs and older macOS versions are what this beta is for.

## Download

**[⬇ Download Matte Hatter 0.4.6 beta for Mac (Apple Silicon, 4.5 GB)](https://huggingface.co/Kyloe18/matte-hatter-beta/resolve/main/Matte-Hatter-0.4.6-beta-AppleSilicon.dmg)**

SHA-256: `951abf89c6e509eec4e7bb1fa36ae2dec743a66bb1d722cae5d55fbf839ba57a`

The download is large because it includes the AI models and a private copy of Python. What changed in each version
is in the [release notes](RELEASE-NOTES.md).

## Install

1. **Save your work and quit Nuke.**
2. Open the downloaded `.dmg`, then open **Matte Hatter Installer**. It is signed and notarised by Apple, so macOS
   opens it normally (the first time, macOS checks it for a minute or two).
3. Optional: tick **Also install LTX Detail**. You can add it later instead.
4. Click **Install 0.4.6** and wait for the confirmation. **Open Nuke** then opens Nuke for you.
5. In Nuke, choose **Matte Hatter → Matte Hatter** from the Nodes menu (or press Tab and type *Matte Hatter*), and
   connect a Read node.

It installs for your user only, into `~/Library/Application Support/MatteLab`, and adds one marked block to
`~/.nuke/init.py`. The rest of that file is left alone. No administrator password, Python or Homebrew needed.

To **update**, open a newer installer and click **Update**. **More → Restore** goes back to the version you had.

## Quick start

1. Set the node's processing range (**Set range from → Input**, or type From and To).
2. With **Add box** selected, drag a box around the subject in the Viewer (or click a point with **Add point**).
3. Press **Start tracking** and play. **Pause** stops further work; frames already done stay.
4. Where the matte slips, pick **Keep area** or **Remove area** and click on that frame.
5. Press **Bake range**, then **Create Read node**, to keep the frames.

The full step-by-step guide is in **[docs/USER-GUIDE.md](docs/USER-GUIDE.md)**.

## LTX Detail (optional)

LTX Detail downloads about 45 GB of model files from Lightricks' pages on Hugging Face. They are free, but Lightricks
asks everyone to accept their terms first, so you need:

1. a free [Hugging Face account](https://huggingface.co/join);
2. to accept access on both model pages (approval is instant):
   [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) and
   [Lightricks/LTX-2.5-22b-IC-LoRA-Alpha-Gen](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Alpha-Gen);
3. a **Read** token from [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens).

The installer shows these steps with links and keeps your token in the macOS Keychain. The download can be paused
and picks up where it stopped. Already have the files? **Use files I already have…** installs from a folder instead.

## Uninstall

Quit Nuke and open the installer. **More → Remove everything…** removes Matte Hatter, its models, LTX Detail and its
caches. Your saved scripts, bakes and renders are never touched.

## Feedback

This is a beta, and your reports shape it. Please [open an issue](../../issues) with:

- your Mac model and memory;
- your macOS and Nuke versions;
- what you did, the frame, and what the node's Status line said;
- a screenshot, if you can. (The installer's **View log** shows installer errors.)

## Terms

Free for personal projects, learning and testing. Using it for paid or client work, or in a studio, needs a quick
agreement with me first; during the beta that's usually free. Get in touch at [mail@gavinwhittaker.info](mailto:mail@gavinwhittaker.info). After the beta, commercial use
will need a paid licence. It isn't open source. See [LICENSE.md](LICENSE.md).

---

Matte Hatter is built on [SAM 3](https://github.com/facebookresearch/sam3) from Meta AI,
[MatAnyone 2](https://github.com/pq-yang/MatAnyone2) from S-Lab, Nanyang Technological University,
[ViTMatte](https://github.com/hustvl/ViTMatte), [MEMatte](https://github.com/linyiheng123/MEMatte) and [LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) from
Lightricks. Nuke is a trademark of The Foundry, and Matte Hatter isn't affiliated with The Foundry.

© 2026 Gavin Whittaker
