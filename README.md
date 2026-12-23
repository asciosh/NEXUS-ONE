# NEXUS ONE

**An old phone, two buttons, and a second life on my desk.**

I had a Huawei P20 Lite and an MSP430 LaunchPad sitting in a drawer. I wanted to see the load on my PC without switching away from a game or an editor. The phone already had a screen. The LaunchPad had two buttons and two LEDs. I built the rest in software.

**I spent nothing on hardware.** The original setup uses a Windows PC, two USB cables and the devices I already owned.

[Windows download guide](DOWNLOAD.md) · [Hardware story](HARDWARE.md) · [Privacy](SECURITY.md) · [Personal use terms](LICENSE.txt)

<img src="media/desk-build.png" alt="The P20 Lite showing PC readings, with the red LaunchPad and its green LED in a reused cardboard box below the monitor" width="370">

*The original build on my desk, photographed before the latest dashboard update. The cardboard box holds the screen at an angle and leaves the buttons within reach.*

## Try it on your PC

[**Download Desktop for Windows x64**](https://github.com/asciosh/NEXUS-ONE/releases/latest) · [Verify the ZIP](DOWNLOAD.md)

**NEXUS ONE Desktop 1.3** is a free Windows x64 companion. Run it from an extracted folder, with no phone, board, account or installer. See the [download and verification steps](DOWNLOAD.md).

![NEXUS ONE Desktop in Simulation mode, showing two load charts, a virtual phone and an interactive LaunchPad illustration](media/desktop.png)

*Desktop running in Simulation mode. Select This PC to see live CPU and memory readings.*

| Try this | What you will see |
| --- | --- |
| **This PC** | CPU load and physical memory use sampled on your computer |
| **Pin** or **T** | Keep the charts visible above other windows while a build or export runs |
| **Help** or **F1** | An offline guide that leaves the charts visible |
| **Amber footer** | CPU at 95% or RAM at 90% or higher for three consecutive samples |
| **Pause** or **P** | Freeze a load spike, compare it with the session highs, then resume |
| **Peaks** | Session highs next to the current readings |
| **Simulation** | A repeatable set of example readings, kept separate from PC data |
| **Dynamic** | Steady load indicators in Live and quick pulses in Peaks |
| **Breathe** | A slow green pulse on the virtual board |

## What the real hardware does

The private hardware build has reached **N16.2.1**. The Windows download follows its own version numbers. Desktop 1.3.0 works with your PC alone. The following features describe the original build on my desk.

I unplugged the USB cable and restarted the phone. It opened straight into the dashboard without a swipe. When I reconnect Windows, I get live PC readings again. [Nexus Guardian](HARDWARE.md) tracks battery temperature even when the computer is off.

**Pocket Nexus** turns the phone into a glanceable display. **H10** runs on the LaunchPad. The PC connects them over USB.

While I’m playing, I can see GPU load on the phone without covering the game. A tap on S1 brings up the network view. Pressing both buttons hides the ordinary lights. When the computer is off, the phone still works as a desk clock.

A swipe on the phone brings up network and disk activity. When a supported game engine supplies frame timings, the display can show FPS and frame-time statistics. Otherwise I see GPU load, temperature, video memory and power where available.

I enable audio controls for a session when I need them. Holding S1 mutes or restores the mic. Holding S2 switches between headphones and speakers. One green pulse means headphones, two mean speakers. On the phone I can adjust an individual app, see the current track or choose an output directly.

<details>
<summary>See the private prototype's audio panel</summary>

![Simulated audio panel showing headphones selected and the LED guide](media/prototype-panel.png)

*Rendered preview with simulated audio activity. The physical checks are listed in the [build notes](HARDWARE.md).*

</details>

The public download is the standalone desktop edition. Its device illustrations are interactive simulations. The physical prototype uses separate firmware, a dedicated Android profile and a private pairing setup. Those components stay on the original devices.

## Project boundaries

This repository hosts the story, documentation and previews. The executable is distributed separately through GitHub Releases. The software is free for personal, non-commercial use under the [included terms](LICENSE.txt). Source code stays private. Please share the project page instead of rehosting the software.

[Release notes](CHANGELOG.md) · [Support and safe reporting](SECURITY.md) · [Acknowledgments](NOTICES.md)
