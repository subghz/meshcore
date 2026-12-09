# SubGhz.MeshCore — Library Spec

Dec 7, 2026 · @Ben Ahrens

## Purpose and scope

SubGhz.MeshCore (repo `subghz/meshcore`, in the `subghz` GitHub organization) is a .NET 10 client library for the MeshCore **companion protocol**: the binary protocol an app uses to drive a companion radio over USB serial, TCP or Bluetooth. It uses `meshcore_py` as its main reference for behavior, and stays in sync with it through an automated upstream check.

**Reference, not template.** `meshcore_py`, the firmware and the other MIT clients show *what* to send, how each frame is parsed, and how replies and timeouts behave. They don't decide the shape of this library. Its structure, names and API are designed for .NET and for its two consumers: async streams, records, cancellation, and a client that makes the request-then-push pattern easy to use. Compatibility is judged on behavior (the same frames in give the same data out; see Testing), not on matching classes or modules. `PORTING.md` records where each behavior came from and why the design departs from upstream where it does.

**Consumers**

- **meshmon collector:** the NEO Mesh Health Monitor's poller (see its own spec). Needs login, status, telemetry, trace, contacts and advert events.
- **MeshCore TUI client:** a terminal app built on MiniTui. Adds messaging, channels and device settings.
- **SubGhz.MeshCore.Cli:** a small diagnostic CLI in this repo, for testing against real hardware.

**v1 scope:** the serial and TCP transports, framing, the parser and event stream, and the commands the collector needs (listed under v1 API surface).

**Not in v1**

- Bluetooth transport (Windows BLE from .NET is a project of its own)
- Repeater serial CLI (the text console), KISS modem mode, and firmware flashing
- Signing, factory reset and private-key export
- Decoding raw over-the-air packets beyond what `RX_LOG_DATA` exposes

## References and licensing

**Order of authority when sources disagree:** the firmware source (`examples/companion_radio`), then `meshcore_py`, then the [official companion protocol doc](https://docs.meshcore.io/companion_protocol/), then everything else. The official doc is the only written spec from the MeshCore project, but it is incomplete and marked as still in development, so it is a cross-check rather than a source of truth. Where it disagrees with the firmware, note it in `PORTING.md`, and consider sending the fix upstream as a docs PR. The unofficial [swaits/meshcore-spec](https://swaits.github.io/meshcore-spec/latest/) is a map for finding things in the firmware, never a citation.

| Source | Version pinned | Role | License |
| --- | --- | --- | --- |
| [meshcore-dev/meshcore\_py](https://github.com/meshcore-dev/meshcore_py) (formerly under fdlamotte) | 2.3.22 | **Primary reference.** How each command is built, parsed and timed. About 5,700 lines; read for behavior, not structure | MIT |
| [meshcore-dev/MeshCore](https://github.com/meshcore-dev/MeshCore), `examples/companion_radio` | companion-v1.19.0 | **Ground truth** for frame layouts and command codes | MIT |
| [RickardPettersson/meshcore-computer-client](https://github.com/RickardPettersson/meshcore-computer-client), `docs/PROTOCOL.md` | main | Written protocol summary; .NET 10 patterns for serial and TCP | MIT |
| [DiMoonElec/MeshCoreMessenger](https://github.com/DiMoonElec/MeshCoreMessenger) (`MeshCoreSharp`) | — | Look-only until its license and coverage are checked | Unverified |
| Official companion protocol doc (docs.meshcore.io; source docs/companion\_protocol.md in the firmware repo) | Dated 2026-03-08; firmware v1.12.0+ | Official names and codes for app start, device query, channels, messages and battery. BLE-focused: no serial framing, login, status, telemetry, trace or binary requests. Cross-check only | MIT (firmware repo) |
| swaits/meshcore-spec (unofficial) | Each release records the firmware commit it was checked against | Full-protocol spec incl. companion protocol (section 18) and packet format. Mostly AI-written from the firmware source, then human-reviewed. Use it to find where to look in the firmware; never cite it as the authority | None stated: read only, copy nothing |

**Attribution:** a `NOTICE` file credits meshcore\_py and any code adapted from the other MIT sources, with their copyright lines. The README states that the code was written with AI assistance, and that the project is independent: not affiliated with or endorsed by the MeshCore project (MeshCore is a registered trademark of MeshCore Technologies Ltd).

## Repositories

One repo per product in the `subghz` org. The repo boundary is the API boundary: consumers use the library only through its published package, never a project reference, so a consumer's needs become a library PR with its own tests and version bump rather than a reach into library internals.

| Repo | Contents | Depends on | Create when |
| --- | --- | --- | --- |
| `subghz/repo-template` | Template repo: commit-msg hook, `pr-lint.yml`, build workflow, `.editorconfig`, `.gitattributes` | — | Day 0 |
| `subghz/meshcore` | The library, its diagnostic CLI, FrameRecorder, tests (this spec) | Nothing of ours | Day 0 |
| `subghz/meshmon` | Mesh health-monitor collector (Windows service, `/metrics`); has its own spec | `SubGhz.MeshCore` package | When M2 is done |
| `subghz/tui` | MiniTui client | `SubGhz.MeshCore` and MiniTui packages | M4 |

**Packages during development.** The library packs prerelease builds (`0.x.y-dev.N`) into a local folder feed; consumer repos list that folder in their `nuget.config`. That gives fast iteration with no cross-repo project references. Publish to nuget.org once the API settles, around the end of M2.

**Per-repo setup.** Every repo is created from `repo-template`, so it starts with the hook and lint workflow. The `PR_LINT_RULES` org secret already covers all repos. Rulesets are per repo on the free org plan (organization-level rulesets need GitHub Team or Enterprise): set up the first one by hand, export it as JSON, and import it into each new repo. Each repo gets its own milestones and CI.

## Solution layout

One repository, one library with no third-party runtime dependencies beyond `System.IO.Ports`, plus tests, a CLI and a frame recorder. The layout below is a starting point, not a requirement: change it when a better structure shows up during M1 and M2, and note why in PORTING.md.

```
subghz/meshcore/
  src/SubGhz.MeshCore/              # the library (NuGet: SubGhz.MeshCore)
    Transport/    ITransport, SerialTransport, TcpTransport
    Framing/      FrameReader, FrameWriter
    Protocol/     CommandCodes, ResponseCodes, PushCodes, FrameParser
    Events/       record types per event, EventBus
    Commands/     Device, Contacts, Messaging, Binary (status, telemetry, trace)
    Models/       Contact, SelfInfo, StatusResponse, TelemetryReading, TraceResult
    Lpp/          Cayenne LPP decoder
    MeshCoreClient.cs              # facade: connect, send, await response, events
  src/SubGhz.MeshCore.Cli/          # diagnostic CLI (System.CommandLine), command: subghz-meshcore
  tools/FrameRecorder/              # logs raw frames from a live radio to .jsonl
  tests/SubGhz.MeshCore.Tests/      # unit tests on recorded frames (xUnit)
  tests/SubGhz.MeshCore.LiveTests/  # opt-in tests against real hardware
  upstream.json                     # pinned meshcore_py + firmware versions
  PORTING.md                        # upstream source for each behavior; design departures and why
  NOTICE, README.md
  docs/SPEC.md                      # this spec
  .githooks/commit-msg              # added by hand on Day 0
  .github/workflows/                # build/test, upstream-check; pr-lint (by hand on Day 0)
```

| Layer | Responsibility | Behavior reference |
| --- | --- | --- |
| Transport | Open, read, write bytes; reconnect; ESP32 reset-on-open tolerance | `serial_cx.py`, `tcp_cx.py`, `connection_manager.py` |
| Framing | Split the byte stream into frames; build outgoing frames | `serial_cx.py` (`handle_rx`, `send`) |
| Parser | Frame → typed event record | `reader.py`, `parsing.py`, `packets.py` |
| Events | Publish events; let a command await the matching response | `events.py` |
| Commands | Build request frames; correlate replies | `commands/*.py` |
| Client | Public facade; contacts cache; lifecycle | `meshcore.py` |

## Protocol essentials

Every exchange is a length-prefixed frame. Some requests are answered at once; mesh requests are answered later by a push event that has to be matched back to the request.

**Framing (serial and TCP are identical)**

| Direction | Layout |
| --- | --- |
| App → radio | `0x3C` (`<`), then payload length as uint16 little-endian, then payload |
| Radio → app | `0x3E` (`>`), then payload length as uint16 little-endian, then payload |

- The first payload byte is the command, response or push code.
- Discard bytes before a `0x3E` start marker; a frame can begin mid-chunk.
- Reject a declared length over 300 bytes and resynchronize (meshcore\_py does the same).

**Three kinds of exchange**

1. **Local request → immediate response.** For example, app-start returns self info and device query returns device info. The response is the next frame of the expected type, or `OK`/`ERROR`.
2. **Mesh request → sent confirmation → later push.** Login, status, telemetry and trace first return a *message sent* frame carrying a tag or expected ack and a suggested timeout. The real answer arrives seconds later as a push (login success/failed, status response, telemetry response, trace data) and is matched on that tag or the target's key prefix. Wait for at least the radio's suggested timeout, with a caller-set floor.
3. **Unsolicited pushes.** Adverts, new contacts, path updates, messages waiting, acks and RX log data arrive at any time and go straight to the event stream.

**Implementation rules**

- Take command and response codes from the firmware (`companion_radio`) and meshcore\_py, never from memory, and keep them in one `Protocol/` file with a comment citing the source line.
- One request on the air at a time in the client by default; the event stream is never blocked by a waiting command.
- On connect, ESP32 boards (V3/V4) may reboot when the port opens. Retry the app-start handshake after a delay before failing.

## v1 API surface

v1 implements what the collector needs. The second column points to the `meshcore_py` function that shows the behavior; it is not a naming or structure guide. Model and property names are ours, in .NET style. `PORTING.md` maps them to `meshcore_py`'s field names so the cross-check tests can compare outputs.

| C# method | meshcore\_py source | Result | Needed by |
| --- | --- | --- | --- |
| `ConnectAsync` / `DisposeAsync` | `MeshCore.create_serial`, `create_tcp`, `send_appstart` | `SelfInfo` | All |
| `QueryDeviceAsync` | `send_device_query` | `DeviceInfo` | All |
| `GetContactsAsync` | `get_contacts` | `IReadOnlyList<Contact>` | All |
| `AddContactAsync` | `add_contact` | `Contact` | Collector (seed repeaters by key) |
| `LoginAsync` | `send_login_sync` | `LoginResult` | Collector |
| `RequestStatusAsync` | `req_status_sync` | `StatusResponse?` (null on timeout) | Collector |
| `RequestTelemetryAsync` | `req_telemetry_sync` | `IReadOnlyList<TelemetryReading>?` | Collector |
| `TraceAsync` | `send_trace` + `TRACE_DATA` | `TraceResult?` (SNR per hop) | Collector |
| `RequestNeighboursAsync` | `req_neighbours_sync` | `IReadOnlyList<Neighbour>?` | Collector |
| `GetBatteryAsync` | `get_bat` | `BatteryInfo` | Collector (companion health) |
| `Events` | `subscribe`, `wait_for_event` | `IAsyncEnumerable<MeshEvent>` | All |

**Events in v1:** `Advertisement`, `NewContact`, `PathUpdate`, `RxLogData`, `MessagesWaiting`, `Ack`, `Disconnected`. Messaging, channels and device settings (`send_msg`, `send_chan_msg`, `get_msg`, `get_channel`/`set_channel`, `set_radio`, `set_tx_power`) follow in the TUI milestone.

```csharp
await using var client = await MeshCoreClient.ConnectAsync(
    new SerialTransportOptions("COM5"), ct);

var repeater = (await client.GetContactsAsync(ct))
    .Single(c => c.PublicKey.StartsWith("f811"));

if ((await client.LoginAsync(repeater, password: "", ct)).Success
    && await client.RequestStatusAsync(repeater, TimeSpan.FromSeconds(20), ct) is { } s)
    Console.WriteLine($"{s.BatteryMillivolts} mV, noise {s.NoiseFloorDbm} dBm");

await foreach (var e in client.Events.WithCancellation(ct))
    if (e is Advertisement a) Console.WriteLine($"advert {a.Name}");
```

Timeouts return `null` rather than throwing, because lost replies are normal on a mesh. Protocol errors and transport failures throw.

## Testing

Tests run on frames recorded from a real radio, so the parser is checked against what the firmware actually sends rather than against our reading of the docs.

| Layer | How | Runs in CI |
| --- | --- | --- |
| Framing | Byte streams split mid-frame, junk before the marker, oversize lengths | Yes |
| Parser | Golden frames from `tests/fixtures/*.jsonl` → expected event records | Yes |
| Cross-check | The same fixtures run through meshcore\_py in a Python test step; both outputs must match field for field | Yes |
| Commands | An in-memory fake transport that replays recorded request/response sequences, including timeouts | Yes |
| Live | Login, status, telemetry and trace against FP-FORGE-01 through FP-FORGE-MON; skipped unless `MESHCORE_LIVE_PORT` is set | No |

**FrameRecorder:** a small tool that sits on the radio's port, logs every frame in and out with a timestamp and direction to `.jsonl`, and passes nothing else. Record one session per command against FP-FORGE-01 (and one including a timed-out request) to seed the fixtures. Fixtures from repeaters other than your own stay out of the public repo, or have their keys scrubbed.

## Upstream sync

The repo records exactly which upstream versions it matches. A weekly GitHub Action opens an issue whenever either upstream moves past them, with the protocol-relevant diff attached, so the library never drifts silently.

**`upstream.json`**

```json
{
  "meshcore_py": {
    "repo": "meshcore-dev/meshcore_py",
    "version": "2.3.22",
    "commit": "<sha>",
    "watched": ["src/meshcore/reader.py", "src/meshcore/parsing.py", "src/meshcore/packets.py",
                "src/meshcore/events.py", "src/meshcore/commands/", "src/meshcore/serial_cx.py",
                "src/meshcore/tcp_cx.py", "src/meshcore/lpp_json_encoder.py"]
  },
  "firmware": {
    "repo": "meshcore-dev/MeshCore",
    "tag": "companion-v1.19.0",
    "commit": "<sha>",
    "watched": ["examples/companion_radio/", "docs/companion_protocol.md"]
  }
}
```

Confirm the watched paths against each repo's real layout when creating the file.

**`.github/workflows/upstream-check.yml`**

- **Triggers:** weekly cron (Monday morning) and manual `workflow_dispatch`.
- **Steps:** read `upstream.json`; look up the latest meshcore\_py release (GitHub releases or PyPI) and the latest `companion-v*` tag; if either is newer, fetch the compare diff limited to the watched paths.
- **Output:** open one issue per upstream version, labelled `upstream-sync`, titled `Sync meshcore_py 2.3.23` or `Sync firmware companion-v1.20.0`. Skip if an issue with that title already exists.
- **Issue body:** old → new version, release-notes link, compare link, changed watched files, the diff (truncated, with a link to the full compare), and the sync checklist below.
- **Permissions:** `issues: write`, `contents: read`; no secrets beyond the default token.

**Sync checklist (in each issue)**

- [ ] Read the diff and release notes; note which changes affect frames, codes, fields or timeouts
- [ ] Implement them on a branch `upstream/<version>`
- [ ] Record new fixtures with FrameRecorder if frames changed; update parser tests
- [ ] Update `PORTING.md` (behavior sources, any design departures)
- [ ] Bump `upstream.json` (version and commit)
- [ ] Open a PR that closes the issue

A sync issue is self-contained: the diff, the checklist and `PORTING.md` contain everything needed to work it.

## Milestones

Each milestone ends with something runnable against FP-FORGE-MON.

| Milestone | Delivers | Done when |
| --- | --- | --- |
| M0. Scaffold | Solution layout, CI build/test, `upstream.json`, upstream-check workflow, `NOTICE`, `PORTING.md`. Starts once the repo setup (hook, lint check, ruleset) is done | CI green and `pr-lint` passing on the M0 PR; a manual run of upstream-check reports "in sync" |
| M1. Frames | FrameRecorder; framing; serial and TCP transports; fixtures for app-start, device query, contacts | Parser tests pass on recorded fixtures and match meshcore\_py's output |
| M2. Collector commands | Contacts, add contact, login, status, telemetry, trace, neighbours, battery; event stream | `subghz-meshcore status FP_FORGE_01` prints the same fields as meshcli's `req_status`; live tests pass |
| M3. Collector | meshmon phase 1 built on the library (Windows service, `/metrics`) | Replaces the Python exporter on the desktop for one week with no gaps beyond lost replies |
| M4. TUI groundwork | Messaging, channels, message sync, device settings | A MiniTui prototype can send and receive on a private channel |
