# EGO Z6 ZT5200E-L control plan

19 December 2026 · Design review against [main at 102e22c](https://github.com/Spidy01/EGO-AutoMower/tree/102e22ce93751d446cd129c67948e1a2a6e10091) · Planning only

**Start with the mower’s own Bluetooth Low Energy (BLE) radio.** The first experiment is to record a connection from the EGO app on this mower, alongside a passive recording of the internal bus. The existing Windows tests got as far as subscribing. They never observed a working application exchange.

The end goal is supervised steering and travel through a supported control interface. The first useful deliverable is independently verified status. A dashboard setting, a diagnostic response and a continuous drive request are three different capabilities. No reviewed evidence establishes a remote steering interface. Keep the deck out of scope and preserve all factory interlocks.

| Decision | Evidence required | If the evidence is missing |
|---|---|---|
| Can we use native BLE for status? | Repeated sessions identify the correct mower and return a changing value that agrees with the machine. | Use the receive-only serial recorder for status while resolving the BLE profile. |
| Can we use BLE for a setting? | A supported, reversible, non-motion action from the official client changes the physical state and has an independent readback. | Keep BLE read-only. |
| Can we use BLE for steering? | A model-specific supported drive interface defines authority, acknowledgement, expiry, braking and local override. An isolated rig passes the fault tests below. | Close the BLE drive investigation for this revision and evaluate the wired route. Retain useful BLE status. |
| Can we use a wired adapter for steering? | The electrical layer is verified and a supported interface grants exclusive authority with independent stopping. | Keep the tap receive-only. Use a simulator for OpenMower development. |

Switching to the wired route is an engineering decision made while stopped. A Bluetooth disconnect must never trigger a switch to another control source.

## What the project already establishes

### Bluetooth and service diagnostics

- The 2 December field notes report two Windows connections to service `FFF0`. Reads returned zero-filled buffers on `FFF1`, `FFF2`, `FFF3` and `ABF4`. Subscriptions to `FFF1` and `FFF3` succeeded but produced no notifications. The second connection dropped around second 14. The cause is unknown. No application request was sent.
- The local C# bridge implements discovery, inspection, a limited identity exchange and a virtual serial adapter. Its two identity requests came from desktop service logs. The program accepts endpoint UUIDs as arguments. It has no verified mapping for this mower, and a valid reply envelope alone does not prove successful identification. Check the result field and model before reporting success.
- The desktop archive mixes models and protocol generations. The older service samples, newer status records and internal bus have different layouts. Even the two 14-byte examples put the length and message identifier in opposite orders. Keep separate parsers. The installed Modbus library provides no demonstrated mower register map.
- The local ZT5200E-L V0.3.4 package matches its archived comparison copy. The prior V1.7.1 comparison found a different LCD image and identical wheel images. Package labels do not establish the installed versions, radio generation or a drive API. Record the actual hardware and software revisions independently.

### Serial evidence checked against the recordings

I rescanned all 11 labelled binaries, checked their chunk indexes and counted the event rows. The earlier standalone capture is separate. These are offline regression targets for a future decoder.

| Measure | Result |
|---|---:|
| Labelled bytes / operator markers | 3,056,916 / 27 |
| Sum of last chunk times | 188.165 s |
| Valid 14-byte frames | 209,689 |
| Bytes covered by accepted frames | 96.03% |
| Header and length matches failing CRC | 7,580 |
| Lowest coverage, both wheels | 90.77% |
| Additional valid frames in earlier capture | 11,867 |

The recording setting was 470,588 baud, 8N1. The firmware requests 460,800. Measure the bit period before selecting hardware timing. The offline count requires the recorded `55 AA` header, length at offset 3 and a big-endian CRC-16/XMODEM over the first 12 bytes. Advance one byte after rejection and one frame after acceptance. The remaining bytes may include partial or other messages. A failed candidate does not count as a lost frame.

The left-only recording contained 80 distinct payloads in one lever-associated stream and one in its counterpart. The right-only recording produced one and 60 respectively. Both stayed constant during the marked speed-setting run while a dashboard field took four values. This makes the speed selector a poor proxy for steering. The wheel-associated readings have no verified scale or sign, and the nominally stopped side sometimes read above zero. Do not use them to certify standstill.

## 1. Prove native Bluetooth capability first

### Capture one known-good session

1. Record the exact model, displayed revisions, app name and version, phone OS and initial dashboard state. Keep the mower stationary under the manual’s parking conditions, with PTO disengaged. Use one official client at a time. Close the Windows bridge while the phone is connected.
2. On the owner’s Android phone, use [Android Bluetooth HCI logging](https://source.android.com/docs/core/connect/bluetooth/verifying_debugging) for a short official-app session if supported. Disable logging afterwards. Record the bus independently with the existing receive-only recorder. Keep raw logs, addresses, device IDs, account data and firmware private.
3. Capture an idle baseline, connection, product information, a status refresh, disconnect and reconnect. Log UTC start plus elapsed time on both devices. Mark a benign dashboard event such as a headlight change twice, separated in time. Use the markers to estimate clock offset and drift. If BLE never reports the event, record that result and choose a value actually displayed in both places.
4. If the official app offers a reversible non-motion setting, record the original state and an A → B → A sequence. Confirm the physical change and read it back after reconnect. Repeat without the action as a control. If the app has no such feature, leave this test unperformed.
5. Repeat over three fresh sessions, including one normal power cycle. Record any disconnect reason. If the app cannot establish a working session, resolve compatibility first. Do not guess characteristic roles, send undocumented writes or use firmware updates to explore capabilities.

### Turn the capture into a testable interface

Build a private timeline with elapsed time, source, app action, GATT operation and direction, characteristic, response status, observed state and confidence. Separate service discovery and notification setup from application traffic. Check whether the phone and desktop client use the same protocol before reusing the Windows bridge. A serial dongle transcript alone cannot establish what goes over the air.

Use the local C# reader as a starting point for **offline** tests. Add negative cases for wrong model, negative result, empty identity, wrong operation, fragments, duplicate replies, stale replies after reconnect and disconnect during discovery. Clear pending requests and mark data stale on session loss. Publish only synthetic fixtures.

**Completion test:** demonstrate a repeatable identity and one independently verified changing value in all three sessions. Record which functions remain unknown. If the app only displays data, classify this as monitoring. A local dashboard change followed by a phone update proves the mower-to-phone direction only.

### Decide whether steering belongs on BLE

Check the exact model’s official client and seek an EGO interface specification for external travel control. Require defined command units, limits, exclusive ownership, expiry at the receiver, override behaviour and a stopped-state indication independent of the command echo. A writable characteristic, speed preset, service function or firmware path cannot satisfy this test.

If there is no supported drive interface after the client review and model-specific enquiry, record **drive unsupported by available evidence** and proceed to section 2. If one exists, implement its contract against a simulator before considering hardware. The phone or ROS host must never be the sole means of stopping.

## 2. Evaluate the RS485 fallback

**A parallel adapter cannot guarantee exclusive control.** There are two separate failure modes. Two drivers can electrically contend on a shared pair. Even perfectly spaced messages can present contradictory requests if two sources both think they own steering. PC chunk timestamps cannot identify a safe transmission slot. The recordings do not establish who transmitted a frame, who accepted it or how long it remained valid.

| Stage | Work | Acceptance test |
|---|---|---|
| Passive electrical check | Confirm signalling standard, voltage range, isolation, existing termination and actual baud rate with suitable instrumentation. Use a high-impedance isolated receiver with transmit physically unavailable. Leave auxiliary lines untouched. | Connecting, resetting and removing the recorder has no observed effect on the factory controls or communication quality. |
| Offline decoding | Replay private files into a parser without a serial output. Track resynchronisations, rejected frames, per-stream age and unknown fields. Compare against the counts above. | Reproduce every run. Recover after a truncated frame, one extra byte and a corrupt checksum. Invalid or stale state is never healthy. |
| Establish ownership | Obtain the wiring topology and controller interface documentation. Distinguish sensor reports, controller requests, acknowledgements and feedback. Confirm direction on a disconnected bench fixture. | Identify the authorised command source and documented transfer of control. A single passive trace cannot pass this step. |
| Test arbitration on a simulator | Model local and external requests as separate inputs to one authority manager. Exercise simultaneous requests, a stuck input, restart, link loss and manual takeover. | At most one source is accepted. Conflict causes a latched stop. No old request survives a change of mode. |
| Wired feasibility decision | Evaluate a manufacturer-supported exclusive control input or gateway against the same stop and feedback requirements as BLE. | Without positive evidence of transfer and independent stopping, leave the adapter in monitor mode. |

Do not use faster transmissions, gaps between messages, a forced auxiliary line or suppression of factory sensor traffic to establish ownership. The physical connector alone does not establish the electrical function of its pins. See [TI’s RS-485 design guide, section 2](https://www.ti.com/lit/an/slla272d/slla272d.pdf).

## 3. Integrate with OpenMower without enabling hardware outputs

Keep acquisition separate from control. Both readers should produce timestamped observations with source, units, validity and age. A capability record should distinguish identity, status, settings and supervised travel. Default every unverified capability to unavailable. A simulator should be the only initial consumer of motion requests.

For supervised travel in simulation, give a single local controller exclusive responsibility for validating each request. Use a new session identifier on each arm, a monotonic sequence number and a local expiry timer. Check speed, acceleration and turn limits against a measured machine configuration. Reject stale, duplicate, out-of-order and out-of-range inputs. The simulator should report requested and measured left and right wheel speeds separately. Test straight travel, turns in both directions and stopping before evaluating a physical interface.

| Existing component | Finding and next change |
|---|---|
| [Root overview](../README.md), [firmware notes](../firmware/esp32/README.md) and [ESP32 source](../firmware/esp32/src/main.cpp) | The two guides disagree about translation and boot behaviour. The firmware forwards bytes and publishes fixed 14-byte chunks without alignment or CRC checks. It configures an auxiliary pin as an output even at startup. Do not use this build as a passive recorder. Create a receive-only build without control GPIOs or transmit subscriptions. |
| [PlatformIO](../firmware/esp32/platformio.ini) and [launcher](../ros/start_z6.sh) | The firmware uses micro-ROS while the host packages use ROS 1 catkin and rospy. The launcher starts an agent and a ROS 1 node without a ROS 1/2 bridge. Start with an offline ROS 1 adapter for the pinned stack. Choose one supported transport before adding hardware. |
| [Serial node](../ros/esp32_serial_bridge/scripts/esp32_serial_node.py) | This passes newline-delimited strings at 115,200 baud. It cannot consume binary micro-ROS traffic. A real 115,200-baud 8N1 link carries at most 11,520 bytes/s against the observed mean of about 16,246 bytes/s before overhead. Measure actual USB throughput and overruns separately. |
| [Z6 translation node](../ros/z6_mower_bridge/scripts/z6_mower_node.py) | The message IDs and geometry are guesses. None of the three guessed IDs occurred in the accepted labelled frames. The node initially assumes a healthy stop state, merely stores updates and reports service success without confirmation. Replace hardware publishing with a simulated sink, start in unknown state and distinguish requested, accepted and observed state. |
| [Pinned OpenMower communications](https://github.com/ClemensElflein/open_mower_ros/blob/62c4f97da3e92f67ab8936b679f3160813c628dd/src/mower_comms/src/mower_comms.cpp) | The upstream node consumes `cmd_vel`, publishes `mower/status` and uses custom `mower_service/*` services. The Z6 node uses `ll/cmd_vel` and `SetBool`. Test names and types against the pinned definitions. Launch only one communications provider. |

## 4. Acceptance tests before any physical drive proposal

The [Australian ZT5200E-L manual, pp. 30–31](https://egopowerplus.com.au/mpattachment/file/download/id/3064/#page=30) requires the safety interlocks to remain intact. The seat simulation and direct blade outputs in the prototype are excluded. The mower must retain its factory protections. Unoccupied operation is outside this plan.

Run the following tests first in simulation, then on an isolated rig with no traction or cutting power. Define a stopping-time budget from a machine-specific hazard assessment before evaluating any real drive system. A software status message alone cannot validate stopping distance.

| Event | Required outcome |
|---|---|
| Power-up, missing feedback, stale safety status or uncertain ownership | External commands inhibited. No assumption of a healthy state. |
| Link loss, host crash, stalled process, repeated old command or loss of acknowledgement | Independent local stop within the assessed limit. Record time to expiry and confirmation. No fallback takeover. |
| Operator input, conflicting sources, interlock trip or emergency stop | Local stop has priority. External authority revoked. A safety trip remains latched. |
| Reconnection, reboot or stop reset | Discard queued commands. Require confirmed standstill, neutral inputs and deliberate local re-authorisation before a new session. |

## Work order and evidence trail

1. **First change:** add an offline capture reader and synthetic tests covering the recorded frame counts, corruption and dropouts. Keep real recordings outside Git.
2. **First field session:** complete the BLE comparison in section 1 and publish a redacted capability table by hardware and app revision. Preserve negative results.
3. **Next change:** add read-only telemetry and a simulator for the pinned ROS interface. Demonstrate that neither backend can transmit drive or blade commands.
4. **Decision record:** choose native BLE, a documented wired interface or monitoring only. Include the evidence for authority and the results of each fault test. No live actuator work follows automatically from this plan.

Reviewed the 14 tracked files at the baseline and both submodule references. The external dependency review covered the pinned trees and relevant ROS interfaces. Local evidence included the diagnostic maps, firmware comparisons, bridge and recorder sources, chunk indexes, markers and raw recordings. The most useful private references are `diagnostic-map/live-bus-2026-12-02.md`, `diagnostic-map/recorded-data.md`, `analysis/service-tool/bus-comparison.md`, `analysis/comparisons/standard/README.md`, `mower-bridge/MowerBridge.cs` and `lap-bar-recorder/Recorder.cs`. The historical service results come from those reports. No live mower, firmware or actuator test was performed during this review.
