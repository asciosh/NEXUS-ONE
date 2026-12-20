# NEXUS ONE

**An old phone, two buttons, and a second life on my desk.**

I had a Huawei P20 Lite and an MSP430 LaunchPad sitting in a drawer. I wanted to see the load on my PC without switching away from a game or an editor. The phone already had a screen. The LaunchPad had two buttons and two LEDs. I built the rest in software.

**New hardware purchased: none.** The original setup uses a Windows PC, two USB cables and the devices I already owned.

[Windows download guide](DOWNLOAD.md) · [Hardware story](HARDWARE.md) · [Privacy](SECURITY.md) · [Personal use terms](LICENSE.txt)

## Try it on your PC

**NEXUS ONE Desktop 1.0** is a free Windows x64 companion. Run it from an extracted folder, with no phone, board, account or installer. See the [download and verification steps](DOWNLOAD.md).

![NEXUS ONE Desktop in Simulation mode, showing two load charts, a virtual phone and an interactive LaunchPad illustration](media/desktop.png)

*Desktop running in Simulation mode. Select This PC to see live CPU and memory readings.*

| Try this | What you will see |
| --- | --- |
| **This PC** | CPU load and physical memory use sampled on your computer |
| **Peaks** | Session highs next to the current readings |
| **Simulation** | A repeatable set of example readings, kept separate from PC data |
| **Dynamic** | Virtual LEDs responding to CPU and RAM load |
| **Breathe** | A slow green pulse on the virtual board |

## What the real hardware does

The physical prototype lives on my desk. **Pocket Nexus** turns the phone into a glanceable display. **H10** runs on the LaunchPad. The PC connects them over USB.

During a game I can tap S1 to see peak readings on the phone and tap it again to return to live values. With media controls enabled for the session, S2 pauses a track and double presses change the volume. When the computer is off, the phone still works as a desk clock. The board can run local gestures as long as it has power.

<details>
<summary>See the private prototype's device panel</summary>

![Simulated Windows panel for Huawei P20 Lite and MSP430F5529, with media controls off](media/prototype-panel.png)

*Rendered preview with simulated connection indicators. The physical checks are listed in the [build notes](HARDWARE.md).*

</details>

The public download is the standalone desktop edition. Its device illustrations are interactive simulations. The physical prototype uses separate firmware, a dedicated Android profile and a private pairing setup. Those components stay on the original devices.

## Project boundaries

This repository hosts the story, documentation and previews. The executable is distributed separately through GitHub Releases. The software is free for personal, non-commercial use under the [included terms](LICENSE.txt). Source code stays private. Please share the project page instead of rehosting the software.

[Release notes](CHANGELOG.md) · [Support and safe reporting](SECURITY.md) · [Acknowledgments](NOTICES.md)
