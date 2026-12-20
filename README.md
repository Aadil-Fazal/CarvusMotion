<p align="center">
  <img src="CarvusMotion.png" alt="CarvusMotion logo" width="180">
</p>

<p align="center">
  <img src="Carvus.png" alt="CarvusMotion wordmark" width="150">
</p>

<h1 align="center">CarvusMotion</h1>

<p align="center"><strong>Motion without limits.</strong></p>

<p align="center">
  A motion design workspace for Mac with a multitrack timeline, animated titles, audio, and a 3D viewport.
</p>

<p align="center">
  <a href="https://github.com/Aadil-Fazal/CarvusMotion/releases/download/v0.7.6/CarvusMotion-Setup.dmg"><strong>Download for macOS</strong></a>
  ·
  <a href="https://github.com/Aadil-Fazal/CarvusMotion/releases/tag/v0.7.6">Release notes and checksum</a>
</p>

<p align="center">
  <img src="readme-media/motion-banner.gif" alt="Motion design on Mac. The preview slides between the CarvusMotion timeline and 3D scene editor." width="880">
</p>

<p align="center">
  <a href="#explore-the-workspace">Explore the workspace</a>
  ·
  <a href="#guided-walkthrough">Follow the walkthrough</a>
  ·
  <a href="#gallery">View the gallery</a>
</p>

## Overview

CarvusMotion brings together visual layers, sound, and 3D elements in a single Mac workspace. Use the media browser to find assets, the timeline to lay out clips, and the viewer to check how the layers look together. The gallery below includes both the Animated Setup window and examples from the editor.

- [Download and install](#download-and-install)
- [Explore the workspace](#explore-the-workspace)
- [Follow the guided walkthrough](#guided-walkthrough)
- [Try a project idea](#project-ideas)
- [Browse the gallery](#gallery)
- [Troubleshoot installation](#troubleshooting)
- [Read common questions](#common-questions)

### Watch the introduction

<p align="center">
  <img src="readme-media/opening.gif" alt="Animated introduction to CarvusMotion" width="720">
</p>

## Download and install

| Requirement | Details |
| --- | --- |
| Version | 0.7.6 (build 84) |
| Mac | Apple silicon |
| Minimum macOS | 26.0 |
| Download size | About 1.98 GB |

1. Download [CarvusMotion-Setup.dmg](https://github.com/Aadil-Fazal/CarvusMotion/releases/download/v0.7.6/CarvusMotion-Setup.dmg).
2. Open the downloaded disk image in Finder.
3. In the mounted disk image, open **Animated Setup** and follow the on-screen instructions.

### Verify the download

Save [SHA256SUMS.txt](https://github.com/Aadil-Fazal/CarvusMotion/releases/download/v0.7.6/SHA256SUMS.txt) in the same folder as the DMG. Open that folder in Terminal and run:

```sh
shasum -a 256 -c SHA256SUMS.txt
```

A matching download prints `CarvusMotion-Setup.dmg: OK`.

## Before you start

### Check your Mac

Open **Apple menu → About This Mac**. The system information shows both the chip and the installed macOS version.

- The **Chip** entry should identify an Apple silicon processor.
- The macOS version should be 26.0 or later.
- This guide covers CarvusMotion 0.7.6, build 84.
- If you're sharing the installer with someone, send them the release page so they can check these requirements too.

### Choose the right download

The release provides two files for the installation and verification workflow.

| Release asset | What it's for |
| --- | --- |
| `CarvusMotion-Setup.dmg` | The disk image that opens in Finder and contains Animated Setup |
| `SHA256SUMS.txt` | The published SHA-256 value for the DMG |

The release page may also list GitHub's source archives. Choose the asset with the `.dmg` extension when you're setting up CarvusMotion on your Mac.

### Follow the installer

1. Open your browser's downloads list and wait for the DMG to finish downloading.
2. In Finder, open the downloaded `CarvusMotion-Setup.dmg`.
3. Open **Animated Setup** from the mounted volume.
4. Follow the instructions in the setup window.
5. When setup finishes, follow the installer's directions to open CarvusMotion.

The setup preview below uses the supplied artwork.

<p align="center">
  <img src="readme-media/setup-preview.gif" alt="Looping preview of the CarvusMotion artwork and Animated Setup window" width="960">
</p>

### Verify the exact file you downloaded

If you want to check the disk image before opening it, download the checksum alongside it. The verification command reads the file name listed inside `SHA256SUMS.txt`, so keep the original installer name.

1. Put the DMG and checksum file in the same folder.
2. Open Terminal and change to that folder. For your standard Downloads folder, use the command below.
3. Run the verification command and check the printed file name and status.

```sh
cd ~/Downloads
shasum -a 256 -c SHA256SUMS.txt
```

Expected output:

```text
CarvusMotion-Setup.dmg: OK
```

If your browser added a numeric suffix after a repeat download, move the copy you want to keep into a clean folder and restore the original file name before checking it.

## Explore the workspace

<p align="center">
  <img src="readme-media/workspace-preview.gif" alt="Looping preview of the CarvusMotion editor and installer on Mac screens" width="960">
</p>

### Media browser

Use the media browser to find the visuals or other assets you want to work with. When opening an existing sample, compare the material in the browser with the clips already arranged in its timeline.

- Find the visual material you plan to use first.
- Keep track of which assets are already part of the sequence.
- Return to the browser when you need a different visual for a cut or title.

### Viewer

The viewer shows how the active composition reads as a whole. It gives you a place to check the relationship between foreground text, background visuals, and any 3D elements.

- Pause on an important frame and check whether the focal point is clear.
- Play a short section to see how the layers look in motion.
- Watch through the full section after making several small changes.

### Multitrack timeline

The timeline lets you work on visual and audio layers together. Use it to arrange the underlying sequence and see where titles, other clips, and sound line up.

| Timeline task | What to look for in playback |
| --- | --- |
| Arrange the main visual clips | The sequence reads clearly from the first clip to the last |
| Position a title | The text appears when the viewer needs the context |
| Add a supporting layer | The main subject stays visible and easy to follow |
| Adjust a sound clip | The audio starts and ends where it makes sense for the scene |

### Title treatments

The sample includes **Slide Left** and **Drop Out**. Play both examples and observe where the text is visible, how long you have to read it, and what else is moving in the same section of the timeline.

- Use a short title to see the motion clearly on the first pass.
- Pause partway through the animation to check the relationship between the title and background.
- Play the section at normal speed to judge whether the title has enough time to read.
- Repeat the check when you change the text or put it over a different shot.

### 3D viewport

The 3D viewport gives you a place to inspect a scene and see the objects you are composing with. The supplied gallery shows two examples, a foliage asset and a lit cube.

<p align="center">
  <img src="readme-media/scene-preview.gif" alt="Looping preview of the foliage model and lit cube in the CarvusMotion 3D workspace" width="960">
</p>

Go to the asset browser to choose an element, then inspect the scene in the viewport. When the scene is part of a larger sequence, preview that section in context to see how it reads with the rest of the project. The installer includes a Blender helper.

### Audio track

Use the dedicated audio track to arrange sound and adjust individual clips. Listen with the visual sequence playing so you can judge how the timing and loudness feel together.

| Audio control | Typical use |
| --- | --- |
| Clip volume | Balance one clip against the rest of the scene |
| Fade in | Introduce the sound gradually |
| Fade out | Let the sound taper at the end of the clip |

## Guided walkthrough

The supplied sample project gives you a starting point for each part of this walkthrough. Work through one short section of its timeline so you can compare your changes through playback.

### 1. Get oriented

- Locate the media browser, viewer, and timeline.
- Play through a short part of the sample without changing anything.
- Note where a visual begins, where a title appears, and where the audio starts.

### 2. Check layer timing

1. Pause before a title appears.
2. Look at which clips are present at that point on the timeline.
3. Resume playback and watch how the title sits over the other visuals.
4. Repeat the same check near the end of the title.

A short pass like this makes it easier to see whether the answer lies in the clip timing or in the visual design of the title.

### 3. Compare the title examples

1. Find the **Slide Left** example.
2. Play through the whole title from the frame before it appears.
3. Do the same for **Drop Out**.
4. Pick the treatment that suits the timing and tone of the section you're working on.

| Review question | Where to check |
| --- | --- |
| Is the title visible long enough to read? | Play the section at normal speed |
| Is the title clear over the background? | Pause when the title is most visible |
| Does the next visual compete with the title? | Watch through the transition into the next clip |

### 4. Inspect a 3D scene

1. Open the 3D viewport.
2. Identify the object you want to inspect.
3. Look at its silhouette and how clearly it's visible against the scene.
4. Return to the project viewer to check how the shot sits in the sequence.

Use screenshots 3 and 4 in the gallery to compare an asset-focused scene and a simpler object shot.

### 5. Review the audio

1. Select a clip on the audio track.
2. Preview the section with its current volume.
3. Adjust the clip volume and play the same part again.
4. Try a fade at the beginning or end of the clip and listen through the change.

For a fair comparison, review both versions with the same playback volume. Listen to the next cut as well, since the fade affects how that transition sounds.

### 6. Play it through

1. Start playback a little before the section you edited.
2. Watch the image and titles without pausing.
3. Play it again and listen to the sound.
4. Make one adjustment at a time if you find a timing problem.

## Project ideas

### Animated intro

Build a short introduction around a single visual and one title. Try one of the title treatments from the sample and time the text so viewers can finish reading it before the next visual.

- Keep the title copy short enough to read on a single playthrough.
- Check the title over both the brightest and darkest parts of the background.
- Listen to the end of the intro to hear how it leads into the following section.

### 3D asset showcase

Start with a single 3D element and choose a view that makes its shape easy to see. Use the scene editor screenshots as references for how the viewport and timeline work together.

- Focus the opening shot on the main object.
- Add a title that identifies the asset.
- Preview the sequence and check that the title leaves enough room for the object.
- Try a quieter audio bed or a fade to give the final shot room to settle.

### Short sequence with sound

Arrange a few visual clips, then use the audio track to shape how they feel as a sequence.

1. Pick a clear opening and closing visual.
2. Place the audio so it supports the opening.
3. Adjust the volume around the parts of the sequence that need attention.
4. Listen to the ending and decide where a fade feels natural.

## Review checklist

- [ ] The main subject is clear in the viewer.
- [ ] Each title stays visible long enough to read at normal speed.
- [ ] Important visuals remain visible under any overlapping title layer.
- [ ] The audio level feels consistent across clip boundaries.
- [ ] Audio fades land where they fit the pacing of the scene.
- [ ] The 3D objects you want to show are easy to recognize.
- [ ] The opening and closing moments work when you watch the sequence straight through.


## Gallery

### Motion, audio, and 3D

![CarvusMotion artwork featuring editing, audio, 3D scenes, textures, and animation](1.png)

### Animated Setup

![CarvusMotion Animated Setup shown on a MacBook](2.png)

### 3D assets

![CarvusMotion asset browser and viewport displaying a foliage model](3.png)

### Scene editing

![CarvusMotion 3D viewport showing a lit cube above the editing timeline](4.png)

### Editing workspace

![CarvusMotion editor with media browser, 3D preview, and layered timeline](5.png)

### Editor and installer

![CarvusMotion editor on a desktop Mac beside Animated Setup on a MacBook](6.png)

## Troubleshooting

| If you see this | What to check |
| --- | --- |
| The download is missing from Finder | In your browser's downloads list, look for `CarvusMotion-Setup.dmg` and wait for the download to finish. Use the macOS installer listed under **Assets** on the release page. |
| You can't find Animated Setup | Open the DMG in Finder, then look for **Animated Setup** in the mounted volume. |
| The installer requires a newer system | Open **Apple menu → About This Mac** to check your chip and macOS version against the requirements above. |
| The checksum command can't find a file | Put `SHA256SUMS.txt` and `CarvusMotion-Setup.dmg` in the same folder, then run the command from that folder in Terminal. |
| The checksum reports a mismatch | Download the DMG and checksum again from the same release and verify them before opening the installer. |

## Common questions

### Which file do I need to install the app?

Use `CarvusMotion-Setup.dmg` from the release's **Assets** list. Open the DMG in Finder and start **Animated Setup** from the mounted volume.

### Where can I find the system requirements?

See the [requirements table](#download-and-install). Check the chip and installed macOS version in **About This Mac** before downloading the disk image.

### Why is a checksum provided separately?

The checksum lets you compare the downloaded disk image with the file published for this version. Use the checksum and the DMG from the same release, since different builds have different contents.

### How can I explore a specific feature?

Choose an example from the gallery and use the supplied sample project to try it in the editor.

| I want to explore | Start here |
| --- | --- |
| The installer layout | [Animated Setup screenshot](#animated-setup) |
| The editor panels | [Editing workspace screenshot](#editing-workspace) |
| Title animation | [Compare the title examples](#3-compare-the-title-examples) |
| 3D objects and lighting | [Scene editing screenshot](#scene-editing) |
| Sound and fades | [Review the audio](#5-review-the-audio) |

### Where did the animations on this page come from?

The motion banner slides between two views of the editor. The opening GIF is the supplied CarvusMotion introduction. The setup, workspace, and scene previews crossfade between pairs of gallery images. Open the stills in the gallery to inspect them at full resolution.

### Where should I report an issue?

Use the [CarvusMotion issue tracker](https://github.com/Aadil-Fazal/CarvusMotion/issues). Include enough detail for someone to follow the same steps on a Mac.

- CarvusMotion version and build.
- macOS version and Mac model.
- Which part of the workflow you were using.
- The steps that lead to the issue.
- What you expected to see and what appeared instead.
- Any error text or a screenshot of the affected panel, with private project details removed.

### What should I include for an installer issue?

Mention whether the download completed, whether the checksum matched, and whether Finder opened the DMG. If Animated Setup opened, include the exact step where the issue occurred and any message shown by the installer.

## Repository files

| File | Contents |
| --- | --- |
| `CarvusMotion.png` | App icon at the top of this page |
| `Carvus.png` | CarvusMotion wordmark below the icon |
| `1.png`–`6.png` | Full-size gallery images |
| `readme-media/motion-banner.gif` | Animated banner with two views of the editor |
| `readme-media/opening.gif` | Animated introduction |
| `readme-media/setup-preview.gif` | Artwork and installer preview |
| `readme-media/workspace-preview.gif` | Editing workspace preview |
| `readme-media/scene-preview.gif` | 3D viewport preview |
| `readme-media/creator-slate.webp` | Creator credit artwork |
| `SHA256SUMS.txt` | Checksum for the documented DMG |

The release page hosts the disk image and its matching checksum as downloadable assets. The README gallery and animations are stored alongside this guide.


## Credits

![Made by Aadil Fazal](readme-media/creator-slate.webp)
