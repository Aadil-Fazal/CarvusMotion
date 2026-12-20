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
  <a href="https://github.com/Aadil-Fazal/CarvusMotion/releases/tag/v0.7.6">Release and checksum</a>
</p>

<p align="center">
  <img src="readme-media/opening.gif" alt="Animated introduction to CarvusMotion" width="960">
</p>

## Overview

CarvusMotion brings together visual layers, sound, and 3D elements in a single Mac workspace. Use the media browser to find assets, the timeline to lay out clips, and the viewer to check how the layers look together. The gallery below includes both the Animated Setup window and examples from the editor.

- [Download and install](#download-and-install)
- [Explore the editing tools](#editing-tools)
- [Try a first project](#try-a-first-project)
- [Browse the gallery](#gallery)
- [Troubleshoot installation](#troubleshooting)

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

## Editing tools

### Timeline and media browser

Use the media browser to find the assets you want in a composition. Arrange your clips on the multitrack timeline, then use the viewer to check how the layers line up. You can build a sequence by laying out the main visuals first and then placing titles and audio where you need them.

### Title styling and animation

Style a title to fit your composition and choose a motion treatment for it. The supplied sample project demonstrates **Slide Left** and **Drop Out**. Preview those titles on the timeline to see how the motion reads alongside other layers.

### 3D viewport and assets

Browse 3D assets and inspect the scene in the 3D viewport. The gallery shows a foliage model in the asset browser and a lit cube in the scene editor. The installer also includes a Blender helper.

### Audio and fades

Use the dedicated audio track to arrange sound alongside the visuals. Adjust a clip's volume to balance it with the rest of the sequence, then use fades to soften the start or end of the clip.

## Try a first project

1. Start with the supplied sample project and identify the media browser, timeline, and viewer.
2. Play through the sequence once to see how the visuals and sound line up.
3. Find the title clips that use **Slide Left** and **Drop Out**. Preview each title to see how the two treatments differ.
4. Open the 3D viewport and compare the scene with what appears in the main viewer.
5. Select an audio clip and try changing its volume or fade. Replay that part of the timeline to hear the effect.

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

## Credits

![Made by Aadil Fazal](readme-media/creator-slate.webp)
