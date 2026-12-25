# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Updated to CAS BACnet Stack 6.x `1cafa459` (6.4.0, 2026-12-25); no example code
  changed. The PICS Firmware Revision is now 6.4.0.0.
- **VeriBACnet project** refreshed on stack 6.4.0: 52 tests selected, was 43. The run on 2026-12-25 (VeriBACnet 0.22.0, unattended): 35 PASS, 17 SKIP, 0 FAIL.
  `tests/veribacnet/RESULTS.md` still describes an earlier run.

## [1.5.0] - 2026-12-09

### Added

- **DeviceCommunicationControl (DM-DCC-B), an extra B-SS does not require.**
  `main.cpp` section 4 checks the optional password with common/'s
  `PasswordMatches` and accepts enable and disable-initiation; the README, PICS
  and VeriBACnet project files mark it "not required by B-SS".
- **`--dcc-password <string>`** sets that password at start-up (default empty:
  no password required). `--help` lists it.
- **`tests/dcc_test.py`**: a wrong or missing password is refused with
  `password-failure`, the deprecated `disable` with `service-request-denied`;
  disable-initiation and enable with the right password are accepted and the
  sensor keeps answering. Run by `run_wire_tests.py`.

### Changed

- Updated to CAS BACnet Stack 6.x `343774c8` (6.3.0, 2026-12-09). The PICS
  Firmware Revision is now 6.3.0.0, and the VeriBACnet project (device snapshot,
  EPICS and IUT description) is re-captured from the 6.3.0 build.
- `common/` updated to 3.7.0 (shared password check, `--help` hook).
- **Links to the stack documentation on bacnetstack.com:** the profile and BIBB
  pages, building the examples and presets, troubleshooting and debug logging,
  the new-device checklist, serving property values, the property callbacks,
  the Network Port and the `BACnetStack_Tick()` lifecycle. The README's
  "What is BACnet?" now points to the BACnet primer.
- **The profile example table** links each profile to its bacnetstack.com page,
  and names the stack issues blocked examples wait on without linking them.
- **Shorter comments in `main.cpp`:** the property callback section explains the
  `errorCode` argument and the stack's fallback in a few lines and links the
  tutorial; the section headers say what each section does. History notes and
  references to internal stack files are gone.
- **Plain words instead of undefined terms** ("Simulation", "BACnet Surface",
  "Failure Mode", "Peer", "Profile Function"); the README defines the Wire Tests.
- **TUTORIAL.md** lists what the Network Port and `Reliability` need you to
  serve.
- **`tests/discovery_test.py`** describes its three named Network Port reads
  instead of citing issue numbers, in its comments and check messages.
- **TODO.md** no longer has a section about an internal test tool, and names a
  stack issue without a link the reader cannot open.
- `common/` 3.7.0 also keeps the device clock it hands the stack
  (`SetClockOffsetSeconds`, `GetDeviceTime`), for the examples that execute
  TimeSynchronization; this example does not, so nothing changes here.
- CI: the checkout no longer leaves the access token in `.git/config`
  (`persist-credentials: false`). The Wire Tests step is named "Wire Tests": it
  runs every script in `tests/`, not only discovery.
- docs/PICS.md gives Firmware Revision 6.1.2.0, the stack this example is built
  on.

### Fixed

- `GetPropertyUnsignedInteger` no longer has a branch for the Network Port's
  `APDU_Length`: the stack answers it for a BACnet/IP port and never asks.
- TUTORIAL.md "Add a second analog input": a forgotten `Units` branch reads back
  as `no-units`, without an error, as the table above it says.
- **The VeriBACnet project matches this build again**, so its 7.1.1 and 7.1.3
  pass (they failed). The device snapshot is re-captured; the EPICS and IUT
  description give Firmware_Revision 6.1.2.0 (they had 6.0.23.0), and the EPICS
  lists the Network Port's BBMD_Accept_FD_Registrations,
  BBMD_Broadcast_Distribution_Table and BBMD_Foreign_Device_Table, which stack
  6.1.2 lists on every BACnet/IP port it can make a BBMD (Table 12-71.3,
  footnote 4).

## [1.4.1] - 2026-11-02

Built on CAS BACnet Stack 6.x (`1e7dffe2b`).

### Changed

- **Updated to CAS BACnet Stack 6.x `1e7dffe2b`.** The README and PICS name the
  new version. In this stack a router's BACnet/IP port no longer acts on its own
  broadcast looped back by the host (cas-bacnet-stack#4604); this sensor is not a
  router, and still hears its own start-up I-Am, which is harmless.
- **A BACnet client on the same computer still hears the device's I-Am and
  I-Have** (vendored `common/` 3.6.1). This stack version leaves the address of a
  broadcast it chooses itself, such as the I-Am that answers a Who-Is, to the
  application, and the example sends it to the local subnet broadcast address.
  That reaches only the device's own UDP port, so the example also sends the same
  frame as a unicast to the last client that wrote to it from another UDP port.
  Only a frame the stack addresses itself is copied (a network layer message, or
  an unconfirmed I-Am or I-Have, in an Original-Unicast-NPDU or
  Original-Broadcast-NPDU); an event notification or a BBMD Forwarded-NPDU is not.
- **README:** the profile example table is the same in every example. The five
  blocked examples (B-ACC, B-AACC, B-AS, B-ACCR, B-DAP) name the stack issue they
  wait on, and B-LSC is no longer marked in progress.

## [1.4.0] - 2026-10-27

Built on CAS BACnet Stack 6.x (`69b6249f`).

### Added

- **`--deviceName <text>`** sets the Device's Object_Name at start-up, like
  `--deviceID` sets its instance (ASHRAE 135-2024 cl. 12.1.1.3, 12.1.1.4).
  Object_Name must be unique on the internetwork, so two units could not share
  the compile-time name. The default is unchanged (`Chipkin Example B-SS`). A name
  must be 1..255 bytes with no control characters, otherwise the example warns and
  keeps the default. The name is not writable over the network. Documented in the
  README, PICS and TUTORIAL.
- **Wire Test** `tests/configuration_test.py` checks `--deviceID` and `--deviceName`
  over Who-Is, ReadProperty and Who-Has.

### Changed

- **Wire Tests default to this example's own port, 47820.** Runs that pass `--port`
  are unchanged.
- **Updated to CAS BACnet Stack 6.x `69b6249f`.** No code change was needed.
- **Comments in `main.cpp` and `TUTORIAL.md` follow the current stack:** an object the
  application does not name reads back as `"Object <type>,<instance>"`, not
  `"undefined"`, and a BACnet/IP Network Port's `APDU_Length` is generated by the
  stack, not refused.
- **PICS** now cites the CAS BACnet Stack's property profiles for the
  objects-and-properties tables.

### Fixed

- **Requests no longer go unanswered on Windows** (vendored `common/` 3.4.1). A
  request that arrived just as the 10 ms receive timeout expired was discarded.
  The example now waits with `select()` and receives only when data is ready.
- **`--help` no longer lists options the example ignored.** `--dcc-password` is gone
  (a B-SS has no DeviceCommunicationControl) and `--xml` now works, printing each
  frame as XML.
- **PICS: Database_Revision is 5**, not 0. The stack adds one per object created at
  start-up (cl. 12.11): the Device and its four objects.

## [1.3.0] - 2026-10-16

The sensor now performs the B-SS Profile Function (ANSI/ASHRAE 135-2024 Annex L.4.5,
"Ability to provide values for any of its BACnet objects upon request") with live
readings and a failure mode. The BACnet surface is unchanged (DS-RP-B, DM-DDB-B,
DM-DOB-B; the same five objects).

Built on CAS BACnet Stack 6.x (`64b2cfac`, 6.0.23).

### Added

- **Sensor simulation.** Once a second Analog Input 1 moves 0.5 C between 18.0 and
  26.0, Binary Input 1 toggles every 3 s and Multi-State Input 1 steps 1, 2, 3
  every 4 s. The up/down keys nudge Analog Input 1.
- **Analog Input 1 `Reliability`** reads `no-fault-detected`, or `open-loop` while
  a simulated sensor wire is broken, and the FAULT bit of `Status_Flags` follows
  (cl. 12.2.7, 12.2.9). The TUTORIAL explains how to report a sensor fault from
  real hardware.
- **Wire Tests** under `tests/` run with `tests/run_wire_tests.py`: discovery
  (Who-Is, `Object_List`, every `Property_List` entry read), sensing, and failure
  modes (Error responses per cl. 15.5.1.3.1, WriteProperty rejected per cl. 18.9).
- **TUTORIAL.md** and **docs/PICS.md** (a Protocol Implementation Conformance
  Statement in the Annex A shape). The README is shorter and links to prebuilt
  binaries.

### Changed

- **Protocol_Revision 24 to 30.**
- **Segmentation is now supported** (`segmented-both`, `Max_Segments_Accepted` 16,
  `APDU_Segment_Timeout` 5000 ms).
- **The Device is named "Chipkin Example B-SS"** (was "Rainbow") so examples on the
  same network can be told apart.
- **The build is `cmake -B build -S .` on every platform.** The stack's sources are
  compiled into the executable; no separate library is built first.
- The Device object is now included in the PICS object tables.

### Fixed

- **Network Port 1 properties a client could not read.** `IP_DNS_Server`,
  `FD_BBMD_Address` and `FD_Subscription_Lifetime` returned an Abort or Error when
  a client such as BACnet Explorer read every property in `Property_List`; they now
  return values. Fixed by the stack update.
- **`Application_Software_Version` and `Firmware_Revision` were stale.** The first
  now follows the example's version, the second is built from the running stack's
  version.
- **PICS generation** no longer drops the `Property_List` row.

## [1.2.0] - 2026-09-15

Built on CAS BACnet Stack 6.x (`abd4cee1`, 6.0.21).

### Changed

- **Updated to the current CAS BACnet Stack interface.** `GetProperty*` callbacks
  take a trailing `errorCode`, so `State_Text` with an out-of-range index now
  answers Error `invalid-array-index`. `BACnetStack_AddNetworkPortObjectWithNetworkNumber()`
  is merged into `BACnetStack_AddNetworkPortObject()`. Links are identified by
  Network Port instance. `GetSystemTime` returns `CASBACnetTime`.
- **`common/` 2.0.0** (breaking; see `common/CHANGELOG.md`). Re-copy it if you
  reuse it in your own project.
- **Links the stack through the `CASBACnetStack::Adapter` CMake target.** The
  `CAS_BACNET_STACK_LINK` option selects the link mode; call `LoadBACnetFunctions()`
  once at the top of `main()`.
- **Release binaries** are published with size and start-up metrics.
- README gained generated objects-and-properties and footprint sections, and the
  stale version references were corrected.

### Fixed

- **`APP_VERSION`** now matches the release tag.
- Documentation corrections: version banner and sample output, troubleshooting
  entries, and parallel-build guidance for the first compile.

## [1.0.2] - 2026-06-16

### Fixed

- **Windows subnet-mask parsing.** A mask string that failed to parse could be
  read uninitialized; it now falls back to the limited broadcast.

## [1.0.1] - 2026-06-16

### Added

- `State_Text` ("On", "Off", "Auto") on Multi-State Input 1.
- README footprint section and a note that the CAS BACnet Stack is a licensed
  product. Source comments on changing the Vendor Identifier and feeding live
  sensor readings into the callbacks.

### Changed

- Build warnings (`-Wall -Wextra` / `/W4`) on the example's own sources.

### Fixed

- Required object properties are no longer enabled by hand; the stack enables
  them. Only optional properties need `SetPropertyEnabled`.
- Uses `inet_pton` instead of the deprecated `inet_addr` (MSVC C4996).

## [1.0.0] - 2026-06-16

### Added

- Initial **B-SS (BACnet Smart Sensor)** profile example for the CAS BACnet Stack
  in C++.
- **Device** object (default instance `389001`, vendor `389`) and read-only
  **Analog Input 1**, **Binary Input 1**, **Multi-State Input 1** and
  **Network Port 1** with full BACnet/IP addressing.
- **DS-RP-B** (ReadProperty) and Who-Is / I-Am discovery; an I-Am is broadcast at
  start-up.
- All required properties for Protocol_Revision 24.
- Command-line options `--port <n>` and `--deviceID <n>`; interactive keys `h`,
  `q` and up/down (nudge Analog Input 1).
- Cross-platform CMake build, with the CAS BACnet Stack as a git submodule
  (clone with `--recursive`) and Windows and Linux release binaries.

[Unreleased]: https://github.com/chipkin/BACnetProfileExample-B-SS-CPP/compare/v1.5.0...HEAD
[1.5.0]: https://github.com/chipkin/BACnetProfileExample-B-SS-CPP/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/chipkin/BACnetProfileExample-B-SS-CPP/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/chipkin/BACnetProfileExample-B-SS-CPP/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/chipkin/BACnetProfileExample-B-SS-CPP/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/chipkin/BACnetProfileExample-B-SS-CPP/compare/v1.0.2...v1.2.0
[1.0.2]: https://github.com/chipkin/BACnetProfileExample-B-SS-CPP/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/chipkin/BACnetProfileExample-B-SS-CPP/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/chipkin/BACnetProfileExample-B-SS-CPP/releases/tag/v1.0.0
