# NEXUS ONE Desktop for Windows

[Project overview](README.md) · [Personal use terms](LICENSE.txt)

## Download

1. Open [Releases](https://github.com/asciosh/NEXUS-ONE/releases/latest) on the repository home page and select **Desktop 1.3.0**.
2. Under **Assets**, download `NEXUS-ONE-Desktop-1.3.0-win-x64.zip` and the matching `.zip.sha256` file. The automatically generated source archives contain only the showcase documents and images.
3. Compare the ZIP checksum before extracting. In PowerShell, from the download folder, run

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath .\NEXUS-ONE-Desktop-1.3.0-win-x64.zip
   ```

   Compare the full result with the published digest. A checksum detects differences. It does not authenticate the publisher.
4. Extract to a new folder. Read `LICENSE.txt` and open `NexusOneDesktop.exe`. No administrator rights are needed.

The executable is unsigned. Windows may display a warning. Keep security protections enabled. If the origin or checksum is uncertain, do not run the file.

## Requirements

A Windows x64 PC with .NET Framework 4.8 and Windows Presentation Foundation. A separate SDK, Visual Studio, Python, an Android phone and USB drivers are unnecessary. This release was tested on one Windows PC.

## Controls

**Pin** keeps the window above other normal desktop windows. Choose **Unpin** to release it. With the window focused, **T** toggles the same setting. Pinning resets when you close the app.

**Help** or **F1** opens the offline guide. The charts continue updating unless paused. Press **Escape** or select **Close** to return to the virtual desk.

**This PC** uses Windows system counters. The first CPU reading requires two samples. A dash means the reading is unavailable. CPU load measures busy processor time and may differ from Task Manager. The charts hold up to 60 one-second samples. Minimizing pauses sampling.

**Simulation** starts with a generated history. Switching the data source clears the previous session. **Peaks** shows the largest values seen since the last reset. **Live** returns to the current sample. **Reset** starts a fresh history for the selected source.

**Pause** or **P** freezes the charts and lights. Switch between Live and Peaks to inspect a spike. Press **P** again to resume. A gap marks the interruption. Reset and source changes also resume sampling.

**Sustained load** appears in amber when CPU stays at or above 95% or RAM stays at or above 90% for three consecutive samples. The indicator follows the selected source and uses current values even in Peaks. A missing value breaks that counter’s streak. Check which apps are active before drawing conclusions. A busy PC can be working normally.

**Dynamic** shows CPU in red and RAM in green. Live uses steady lights and Peaks pulses quickly. **Breathe** gives a slow green pulse. **Off** turns both virtual lights off. Windows animation preferences can make the lights appear steady. The app never tries to pair with a phone, open a serial port or send media keys.

To upgrade, close the previous version and extract the new ZIP to a fresh folder. Keep the older folder until you are satisfied. Close the window to end the session. Delete the extracted folder to remove the app.
