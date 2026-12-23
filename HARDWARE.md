# Two devices from a drawer

[Back to the project](README.md)

The best part of the build was deciding what each device could do well. A phone has enough room for numbers and charts. A pair of buttons is easier to find by touch. Two LEDs are enough to notice an unusual load out of the corner of your eye.

| Device | Role on the desk | With the PC off |
| --- | --- | --- |
| Huawei P20 Lite on Android 9 | Pocket Nexus display, touch controls and thermal safeguards | Clock, desk mode and local phone status |
| TI MSP-EXP430F5529LP | Two buttons and two single-color LEDs driven by H10 | Local button and light behavior when powered |
| Windows PC | Collects telemetry and links both USB connections | No PC readings or media actions |

## N16.2.1 · Starting without the computer

![The original P20 Lite and LaunchPad in their cardboard stand](media/desk-build.png)

*An earlier version of the dashboard, photographed on the actual desk.*

I used the box I already had to bring the phone and board together under the monitor. The bigger challenge was getting the display back after a reboot. Android used to return to the Huawei home screen. I kept the original launcher available for recovery and selected NexusOS as the default Home on this dedicated phone.

With USB disconnected, I restarted the phone and saw the dashboard without touching the screen. The swipe screen is off on this unit. Anyone with physical access can reach the owner profile. Keep a personal phone protected.

Windows uses a separate kiosk profile for authenticated USB communication. The first handoff left the display asleep. Waking it and reconnecting brought both devices online. The updated helper now wakes a sleeping display before checking the kiosk. That automatic sequence has been tested in simulation.

## Nexus Guardian

The phone listens for Android battery updates. It keeps hourly highs for the last day and a record temperature. Tap the battery to see the history. The Windows panel showed **100%, 27 °C, Full** during the reconnect check.

| Battery temperature | Response on the prototype |
| --- | --- |
| 35 °C | Warm indicator, lower brightness and less animation |
| 40 °C | Windows notification while connected, even with the panel hidden |
| 45 °C | Urgent request to disconnect power |

I tested the thresholds with synthetic readings. Guardian runs locally while Pocket is active. It cannot stop charging or impose an 80% charge limit. These features belong to the private hardware build.

## N16.0 Stable

The private hardware setup now includes a guide that reflects the current button assignments. I can check the lights from the Vitals panel without running a stress test. Two short red pulses flag performance pressure. Critical warnings take priority.

In Gaming, supported engine integrations provide frame times. There is no universal FPS capture. The System view shows network traffic and disk reads and writes. The public Desktop edition uses local CPU and RAM readings and virtual lights.

## A typical session

1. I launch the Windows agent manually. The phone and board can arrive later.
2. The PC identifies the application UART and waits for H10 to confirm its capabilities. The debug interface is separate.
3. Pocket receives readings over an authenticated USB link. The phone adjusts to ambient light and switches to a larger GPU view during gaming.
4. With Smart selected, S1 opens Network at the desk and toggles Peaks in Gaming. Both buttons together toggle Discreet. When audio controls are enabled, S2 plays or pauses and double clicks adjust volume.
5. The phone shows per-app volume and track information. Holding S1 toggles the microphone. Solid red signals mute. Critical alerts take priority.
6. Holding S2 changes the Windows playback default. One green pulse means headphones, two mean speakers and three indicate failure. The call default stays separate. A player with its own output preference may keep using that device.

The standalone Windows edition uses two virtual lights for CPU and RAM. The physical audio controls belong to the private prototype.

## What was verified

| Check | Evidence |
| --- | --- |
| Standalone board gestures and lights | Physical observation with the H10 firmware |
| Pocket display, S1 and touch input | A physical phone and board exchanged commands through Windows |
| Play, pause and volume | Physical button presses with session permission |
| Reconnection | Separate USB unplug and reconnect tests for each device |
| English Pocket build | Installed in the dedicated profile and verified back in kiosk mode |
| Physical LED effects | Steady Live, slow Breathe and rapid Peaks observed on the board |
| Desk and Gaming | Full-screen game and return to Desk confirmed on the phone and board |
| Playback routing | Listening test confirmed headphones → speakers → headphones with matching LED pulses |
| Response time | Open mixer refresh measured at 500 ms on local loopback. Physical press-to-sound delay was not measured |
| Performance alerts and navigation | The two-pulse LED preview and phone swipes were observed on hardware. Alert thresholds and the later manual Gaming light update were checked in software |
| Direct phone-to-board operation | Unverified. The integrated prototype uses the PC |

The demonstration is specific to this build. No flashing tool, firmware file, Android installer, device backup, pairing credential or system image is distributed here.
