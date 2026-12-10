# AGENTS.md

Guidance for AI coding agents working in this repository. See
<https://agents.md/> for the format. Human contributors should read
[README.md](README.md) first, then [TUTORIAL.md](TUTORIAL.md).

## What this project is

A **tutorial** C++ example that implements the BACnet **B-SS (Smart Sensor)**
device profile using the CAS BACnet Stack. It is one of a series - one git repo
per BACnet profile. The top priority is that the code reads like a tutorial a
customer can learn from and copy-paste. Favour clarity over cleverness.

## Layout

This repository is self-contained:

- `main.cpp` - the example device.
- `common/` - the shared helper (vendored).
- `README.md` - what this example is. Keep it short and about THIS example only.
- `TUTORIAL.md` - how to extend and review the example. Long-form material that
  would bloat the README belongs here.
- `docs/PICS.md` - the Protocol Implementation Conformance Statement. Its
  objects-and-properties section is GENERATED from `docs/objects.json`; do not
  hand-edit between the `OBJECTS-PROPERTIES` markers.
- `docs/objects.json` - the input to that generator. Update it in the same change
  as any `main.cpp` change that adds an object or a `GetProperty*` branch.
- `submodules/cas-bacnet-stack/` - the **CAS BACnet Stack** as a git submodule
  (private; compiled from source). After cloning, run
  `git submodule update --init --recursive`.

The `PROFILE-TABLE` block in README.md is also generated, from the example-series
repository's `docs/profile-table.md`. Edit it there, not here.

## Build

Plain CMake, identical on every platform, in the adapter's default SOURCE mode
(the stack's sources are compiled into the executable - no prebuilt library, no
DLL, no per-platform pre-step):

```bash
git submodule update --init --recursive   # once, if not cloned with --recursive
cmake -B build -S .
cmake --build build --config Release
```

The first build compiles the whole stack (~600 files) and takes a few minutes;
rebuilds after that are incremental and fast. Use `-D CAS_STACK_DIR=...` only if
your stack lives outside the bundled submodule. Do not reintroduce a link-mode
flag or a series-root build script into the documented build: a customer
downloads this repository on its own and must be able to build it with the two
commands above.

## Run

```bash
./build/BACnetExampleBSS [--port 47808] [--deviceID 389001] [--deviceName "Chipkin Example B-SS"] [--dcc-password <string>] [--xml]   # Linux/macOS
.\build\Release\BACnetExampleBSS.exe [--port 47808] [--deviceID 389001] [--deviceName "Chipkin Example B-SS"] [--dcc-password <string>] [--xml]   # Windows
```

Interactive keys while running: `h` help, `q` quit, up/down nudge the simulated Analog Input 1 reading.

## Conventions

- Device is named "Chipkin Example B-SS"; objects use the series' colour names; vendor id 389.
- Implement **only** the services and objects the B-SS profile requires - but
  expose **every required property** of each object for Protocol_Revision 30.
  The one exception is DM-DCC-B (DeviceCommunicationControl, `main.cpp`
  section 4), an extra every example in the series carries; README and PICS
  mark it "not required by B-SS".
- The sensor readings come from the **simulation** in `main.cpp` section 2
  (`SensorSimulationTick()`); it is not BACnet code, and the README says so. Its broken-wire hook is test-only (`CAS_EXAMPLE_TEST_SENSOR_FAULT_FILE`,
  an environment variable) - never a command-line option or a menu key.
- This repository is the series template: keep it small and clean.
- Match the surrounding code style: `const`-correct parameters, check every stack
  return value, keep `main.cpp` linear and well-commented.
- **Never edit `common/` in this repo alone** - it is a vendored copy shared by
  every example in the series, with its own version (`COMMON_VERSION`) and
  changelog (`common/CHANGELOG.md`). To change it: edit, bump the version, add
  a changelog entry, then re-copy `common/` into every example repository.

## How to verify a change

The Wire Tests in `tests/` automate this (README "Wire Tests"): discovery, the
readings following the simulation, the failure modes, and DeviceCommunicationControl -
`python3 tests/run_wire_tests.py --exe build/BACnetExampleBSS`. Run them after any
change. A new check must fail with its feature removed (tests/README.md has the
mutation table). Beyond them, verification is behavioural:

1. Build, then run one instance on a clear UDP port.
2. With a BACnet client (e.g. the CAS BACnet Explorer), send **Who-Is** and
   confirm **I-Am** from the device instance.
3. **ReadProperty** every required property of every object and confirm the
   values; confirm `Protocol_Revision` is 30 and `Object_List` lists all objects.
4. Confirm services that are not enabled (e.g. WriteProperty) are rejected.
5. If you changed the objects or their properties, regenerate `docs/PICS.md`
   (`python tools/gen-objects-properties.py BACnetProfileExample-B-SS-CPP` from
   the series root) and confirm no row comes out flagged with ⚠.

## Releasing

Bump `APP_VERSION` in `main.cpp` and add an entry to [CHANGELOG.md](CHANGELOG.md),
then tag `vX.Y.Z`. The GitHub Actions workflow builds and publishes the release.

## License

See [LICENSE](LICENSE). The CAS BACnet Stack is a separate, commercially
licensed product and is not covered by it.
