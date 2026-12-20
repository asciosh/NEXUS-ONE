# Two devices from a drawer

[Back to the project](README.md)

The best part of the build was deciding what each device could do well. A phone has enough room for numbers and charts. A pair of buttons is easier to find by touch. Two LEDs are enough to notice an unusual load out of the corner of your eye.

| Device | Role on the desk | With the PC off |
| --- | --- | --- |
| Huawei P20 Lite on Android 9 | Pocket Nexus display, touch controls and thermal safeguards | Clock, desk mode and local phone status |
| TI MSP-EXP430F5529LP | Two buttons and two single-color LEDs driven by H10 | Local button and light behavior when powered |
| Windows PC | Collects telemetry and links both USB connections | No PC readings or media actions |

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
