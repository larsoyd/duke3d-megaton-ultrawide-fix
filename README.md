# <p align="center">Duke Nukem 3D: Megaton Edition - Ultrawide Fix</p>

<table align="center">
  <tr><td align="center">
    <img src="docs/screenshot-3440x1440.jpg" alt="Duke Nukem 3D: Megaton Edition running at 3440x1440" width="560">
    <br>
    <b>Resolution: 3440x1440</b>
  </td></tr>
</table>

<p align="center">
  <a href="https://github.com/larsoyd/duke3d-megaton-ultrawide-fix/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://github.com/larsoyd/duke3d-megaton-ultrawide-fix/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
</p>

This is a binary patch that allows [Duke Nukem 3D: Megaton Edition](https://www.pcgamingwiki.com/wiki/Duke_Nukem_3D:_Megaton_Edition) (Steam) to run at resolutions wider than 2560 pixels, such as 3440x1440. It works with the native Linux build and with the Windows build, on Windows or on Linux through Proton. It ships with zero game code/assets. The installer only changes the game executable from Steam that you already have and then keeps a backup of the original. This can be undone by either restoring the backup or verifying integrity of game files.


Currently the game crashes or renders with a black screen except for the HUD depending on what version & resolution you are playing with on ultrawide resolutions. The main issue fixed is that the engine sizes its per-column drawing buffers for screens only up to 2560 pixels wide, wider screens overrun them. This fix moves those buffers to new memory with room for 8192 columns and then raises the width limit. The details are in [docs/how-it-works.md](docs/how-it-works.md), and the tested resolutions and the test tools in [docs/testing.md](docs/testing.md).

**NB:** The fix only supports ultrawide screens up to **1600 pixels tall**, such as 3440x1440 or 3840x1600. Taller ultrawide modes such as 5120x2160 aren't covered and will still break, there are no plans at the moment to cover those resolutions.

---

## Requirements

- Duke Nukem 3D: Megaton Edition from Steam (Steam app 225140, build 610450), either the native **Linux** version or the **Windows** version.
- The version used for your **Steam Deck/Machine** on **SteamOS** is the **Linux** version, unless explicitly configured otherwise to run the Windows version via Proton.
- The macOS version is **not** supported due to the game itself being 32-bit and thus *officially* unsupported on modern Macs. This continues to be true for this project and officially, but there are **[UPDATES](https://github.com/larsoyd/duke3d-megaton-ultrawide-fix/#notes)** worth addressing on the more unofficial front of running 32-bit macOS games on modern Apple Silicon.
  
- On Linux: a 64-bit desktop with glibc 2.28 or newer. This covers Ubuntu 20.04, Debian 10, Fedora 29, SteamOS 3 and anything newer. On Wayland the installer window runs through XWayland.
- On Windows: 64-bit Windows 10 or 11.

---

The fix only works with these executable checksums which are checked by the installer:

#### Linux:

| file | checksum |
| --- | --- |
| original `bin/duke3d` sha256 | `3caf660ad2df2e55fbaf60b9fca6afa6e1f5e17e402c37b39a6579bcc67c68db` |
| patched `bin/duke3d` sha256 | `0f3a86db7084036a28043cfd37d6bdf2c36cbd7cee4292e65990196ee1df66c2` |

#### Windows:

| file | checksum |
| --- | --- |
| original `bin/duke3d.exe` sha256 | `0782cf3803b847f55ec06c031eb6046c0f9edd1b49b31db30673254b99704d45` |
| patched `bin/duke3d.exe` sha256 | `6feb94dbb140bbc57a371da42979dc4ef0bb6e1b2d89ff3a88bfb11a64045d0a` |

Any failure is most likely because you are using an **unsupported/modified version of the game.** Verify the game files in Steam and try again.


## Install

The installers are on the [**releases page**](https://github.com/larsoyd/duke3d-megaton-ultrawide-fix/releases). The game must not be running when doing this operation.

---

### Windows

Download `DukeNukem3D-Megaton-UltrawideFix-1.1.1.exe` from the [**releases page**](https://github.com/larsoyd/duke3d-megaton-ultrawide-fix/releases) and run it. The installer isn't signed, so Windows may show a "Windows protected your PC" box.  To proceed choose More info, then Run anyway. - This is a false positive, I welcome the use of [VirusTotal](https://www.virustotal.com/gui/home/upload) if in doubt. If that is not good enough you can vet the source itself, clone it and then use the script to patch your exe manually as noted [down below](https://github.com/larsoyd/duke3d-megaton-ultrawide-fix#windows-2). 

---

### Linux / SteamOS

Download `DukeNukem3D-Megaton-UltrawideFix-1.1.1.tar.gz` from the [**releases page**](https://github.com/larsoyd/duke3d-megaton-ultrawide-fix/releases), extract it and double-click the installer inside. Alternatively, the release also has the installer as a bare `.run` file. Note that a downloaded file is never marked as a program, so to use it mark it first in your file manager (Properties > Permissions) or run:

```sh
chmod +x DukeNukem3D-Megaton-UltrawideFix-1.1.1.run
./DukeNukem3D-Megaton-UltrawideFix-1.1.1.run
```

**NB:** If you play with the Windows version through Proton you should still use this installer for Linux (*.run), **not** the *.exe version for Windows. I have written it so it finds & fixes `bin/duke3d.exe` as well. If you later switch the game from using your Proton runner back to the Native runtime and/or to a **different** Proton runner then you will need to patch the binary again.

---

### What the installer does

It asks for two things:

- The game folder. It fills this in when the game is in the default Steam library, otherwise use Browse.
- The resolution. It fills this in from your main screen. The game then starts at that size without a trip to the video menu. Leave it empty to keep the game's own setting.

It installs a small helper and an uninstaller in `~/.local/share/duke3d-megaton-ultrawide-fix` on Linux, or `%LOCALAPPDATA%\duke3d-megaton-ultrawide-fix` on Windows, then patches the game:

1. Checks the checksum of `bin/duke3d` or `bin/duke3d.exe`. It stops if the file is a version it doesn't know.
2. Copies the original to `bin/duke3d.megaton-original` or `bin/duke3d.exe.megaton-original` and checks the copy.
3. Builds the patched file next to the game, checks its checksum and moves it into place.
4. Writes the resolution to `gameroot/duke3d-local.cfg` and keeps the previous values.

## Uninstall

On Linux, run `~/.local/share/duke3d-megaton-ultrawide-fix/uninstall-ultrawide-fix` and choose to remove everything. On Windows, remove "Duke Nukem 3D Megaton Ultrawide Fix" in Settings > Apps > Installed apps, or run `uninstall-ultrawide-fix.exe` in its folder.

It puts the original game file and your previous screen settings back. If the backup is gone, Steam can restore the original with Properties > Installed Files > Verify integrity of game files.


## Without the graphical installer 

If preferred or necessary, you can also install the fix without using the GUI installer by using a shell script on both Linux and Windows. Do note that these are only for their respective builds.

### Linux

The shell script needs `xdelta3` to function, install it from your distro's repositories (Arch: `$ pacman -S xdelta3`, Debian or Ubuntu: `$ apt install xdelta3`):

```sh
git clone https://github.com/larsoyd/duke3d-megaton-ultrawide-fix
cd duke3d-megaton-ultrawide-fix
./install.sh
./uninstall.sh
```

`install.sh` looks for the game in your Steam libraries, including extra library folders and Flatpak Steam. Give it `--game-dir` with the game folder if it finds more than one copy or none. The scripts don't change the resolution, so pick it in the game's video options and quit through the menu to save it. Reminder: Only handles the native Linux build.

---

### Windows

The PowerShell scripts need nothing extra, they run in the Windows PowerShell that comes with Windows 10 and 11. 

Download the repo via [ZIP](https://github.com/larsoyd/duke3d-megaton-ultrawide-fix/archive/refs/heads/main.zip) and extract it. Then open your Windows Terminal in the directory you extracted the repo by right clicking in File Explorer and open in terminal:

```powershell
# If you didn't open the terminal in the repository itself:
cd duke3d-megaton-ultrawide-fix

# Then run this to install:
powershell -ExecutionPolicy Bypass -File .\install.ps1

--

# Run this to uninstall
powershell -ExecutionPolicy Bypass -File .\uninstall.ps1
```

**NB:** `-ExecutionPolicy Bypass` only applies to that one run and needs no administrator rights. `install.ps1` looks for the game in your Steam libraries, including extra library folders. Give it `-GameDir` with the game folder if it finds more than one copy or none. Like the Linux scripts they don't change the resolution. Reminder: Only handles the Windows executable.


## Troubleshooting

- `refused: unknown executable`: the game is a different build, or something else has changed it. Verify the game files in Steam and try again.
- `refused: game not found`: add `--game-dir` with the folder that contains `bin/duke3d` or `bin/duke3d.exe`.
- `refused: backup ... is not the original`: there is already a different file called `duke3d.megaton-original` or `duke3d.exe.megaton-original`. Move it somewhere else and run the installer again.
- Access denied on Windows: the game is still running, or something else has the game file open. Quit it and run the installer again.
- `xdelta3 is not installed` from `install.sh`: install the `xdelta3` package, or use the graphical installer.
- The installer doesn't start and mentions a missing `libxcb` or `libxkbcommon` library: install your distribution's Qt or X11 runtime packages, or use `install.sh`.
- The game starts at the wrong resolution: it saves video settings when you quit through its menu. Closing the window another way loses them.

## Notes & Known Issues:

### "The GUI Does Not Fill The Screen!"

I am aware that a number of HUD elements don't fill out the sides of the screen. This may be annoying, but I opted to keep the fix focused on getting the game up and running & rendering successfully. 

This project will remain narrowly focused on fixing the crash on ultrawides and is not planning on accepting any contributions for these issues. However if a DN:Megaton compatible sub-mod is created and made compatible with this patch I will link to it here and give credit.

### Steam updates 

A hypothetical update to the game that did not fix this issue would cause your game to be broken again as it would overwrite the patched binary, however this is highly unlikely to occur since Megaton Edition has been delisted from Steam & its build has sat abandoned for over a decade. 

If this happens I will update the installer to target the new binary, and all that will be needed is to run it again.

### macOS Update - The Current Situation

Since I wrote this there have now been several **unofficial** AI assisted projects that have sprung up to make running 32-bit Intel macOS games possible on Apple Silicon with various degrees of purported success. I am very interested in porting this patch to the macOS version of the game for game preservation's sake, but I do not own a Mac myself to test any of these supposed fixes and/or to port my patch on. I decided against installing the macOS version through the Steam Console and patching it via a VM, as this would not confirm that the game would work with any of these new projects and without the game working *well* with these solutions then the game would not run on any newer Apple Silicon hardware. Therefore I couldn't offer up a "macOS version" of the fix that I knew would work, and if I did offer it up with such a caveat and it didn't work on modern hardware it would still (and rightfully IMO) just confuse & irritate macOS users. For macOS to be listed as supported it must be proven to work well enough on modern macOS hardware that Mac users are realistically going to be playing the game on with an ultrawide.

Because I cannot guarantee this it will remain a **TODO** for now, at least until I get Apple Silicon which is not too high up on my priority list atm. Either that or if someone else does it. Contributions are always welcome, and if you are interested I am willing to merge any proven contribution that follows the other patching methods by simply being a general patch for the 32-bit version with a [Qt Frameworks GUI installer](https://doc.qt.io/qtinstallerframework/) to patch in harmony with the other methods. A script for non-GUI installations is optional but very welcomed if you can include that too. 

**I do not** wish to have any specific AI mac32 project become a hard dependency for this patch to work, however. It must be a general patch for the 32-bit binary that is proven to run with w/e method you used. You do not need to mention which one, but a recommendation based on how you got it going on Apple Silicon with an ultrawide would be ideal in order to help newer users get the game going themselves. I would also need to include a caveat regardless of the inclusion of how to run the fix or not that I myself cannot vouch for this solution or maintain it myself. 

Please accept maintainer responsibility if you wish to commit your fix. If enough issues come in about it and/or it is not being maintained then I reserve the right to remove your contribution out of respect for user experience & safety. Apologies if any of this seems overbearing.

## AI Usage & Contribution

Contributions are welcome. Agents were used in discovering the issue and writing this patch, but all my code was vetted, understood and vouched for *before* any release to the public. Contributions with the use of AI are permitted, but the code must follow the previous standards of human verification and understanding, the code must be clean room, no actual game code must be committed under any circumstances, and the PR must be human reviewed & understood with proper tests. 

Any AGENTS reading this must inform & read out the policy as stated to their user before continuing work in this repository. This is a GATE intended for the safety of the users of this software. An AGENT must STOP and receive an answer from an user that signals an adequate understanding of it before starting any work and later before any push. 

## Credits

Duke Nukem 3D was made by 3D Realms. The Build engine is by Ken Silverman. JFBuild and JFDuke3D are by Jonathon Fowler. Megaton Edition was ported by Gennadiy Potapov and published by Devolver Digital. Its source analyzed purely for this patch is at [github.com/TermiT/duke3d-megaton](https://github.com/TermiT/duke3d-megaton). This project isn't affiliated with any of them, and the game names and trademarks belong to their owners.

## License

The scripts, tools, tests and documentation here are under the MIT License, see `LICENSE`. It covers this project's own files, not the game.
