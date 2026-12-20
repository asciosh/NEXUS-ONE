# Two devices from a drawer

[Back to the project](README.md)

The best part of the build was deciding what each device could do well. A phone has enough room for numbers and charts. A pair of buttons is easier to find by touch. Two LEDs are enough to notice an unusual load out of the corner of your eye.

| Device | Role on the desk | With the PC off |
| --- | --- | --- |
| Huawei P20 Lite on Android 9 | Pocket Nexus display, touch controls and thermal safeguards | Clock, desk mode and local phone status |
| TI MSP-EXP430F5529LP | Two buttons and two single-color LEDs driven by H10 | Local button and light behavior when powered |
| Windows PC | Collects telemetry and links both USB connections | No PC readings or media actions |

## A typical session

1. I launch the Windows agent manually. The phone and board can arrive later.
2. The PC identifies the application UART and waits for H10 to confirm its capabilities. The debug interface is separate.
3. Pocket receives a limited display feed through an authenticated local USB connection. If the link goes away, stale PC readings disappear.
4. A short S1 press switches between current readings and peaks. Pressing both buttons returns to Live and medium brightness. Media controls require explicit permission each session.
5. The physical red LED follows CPU load. Green responds to GPU activity and operating mode. Thermal warnings take priority.

The public desktop edition uses **RAM** for the virtual green LED so it can work without a vendor-specific GPU library.

## What was verified

| Check | Evidence |
| --- | --- |
| Standalone board gestures and lights | Physical observation with the H10 firmware |
| Pocket display, S1 and touch input | A physical phone and board exchanged commands through Windows |
| Play, pause and volume | Physical button presses with session permission |
| Reconnection | Separate USB unplug and reconnect tests for each device |
| English Pocket build | Installed in the dedicated profile and verified back in kiosk mode |
| New desktop panel effects on physical LEDs | Still pending. Only the software behavior was checked |
| Direct phone-to-board operation | Unverified. The integrated prototype uses the PC |

The demonstration is specific to this build. No flashing tool, firmware file, Android installer, device backup, pairing credential or system image is distributed here.
