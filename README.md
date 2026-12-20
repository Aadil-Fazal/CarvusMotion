# CarvusMotion

**Motion without limits.** Made by Aadil Fazal.

CarvusMotion is a motion design workspace for Mac with a multitrack timeline, animated titles, layered media, audio controls, and a 3D viewport.

![CarvusMotion opening animation](readme-media/opening.gif)

## Download and install

| Requirement | Details |
| --- | --- |
| Included version | 0.7.6 (build 84) |
| Mac | Apple Silicon |
| Minimum macOS version | 26.0 |
| Installer size | About 1.98 GB |

1. Open the [latest GitHub release](../../releases/latest).
2. Under **Assets**, download `CarvusMotion-Setup.dmg`.
3. On your Mac, open the disk image in Finder.
4. In the mounted disk image, open **Animated Setup** and follow the on-screen instructions.

### Verify the download (optional)

For the installer included with this repository, save [SHA256SUMS.txt](SHA256SUMS.txt) in the same folder as the DMG. If you downloaded a different release, use the checksum published for that release. In Terminal, go to the folder containing both files and run:

```sh
shasum -a 256 -c SHA256SUMS.txt
```

A matching download prints `CarvusMotion-Setup.dmg: OK`.

## Features

- Browse media, preview your composition, and arrange clips on a layered timeline.
- Style and animate titles. The sample project demonstrates Slide Left and Drop Out.
- Work with 3D assets in the viewport and asset browser. The installer includes a Blender helper.
- Adjust clip volume and add fades on a dedicated audio track.
