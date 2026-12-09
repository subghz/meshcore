# 2. Three kinds of exchange

**Builds:** `Events/EventBus`, the request/response logic in `MeshCoreClient` and `Commands/` (milestones M1 and M2)
**Behavior reference:** meshcore_py `events.py` (`subscribe`, `wait_for_event`), `reader.py`, `commands/*.py`

## The core idea

Framing tells you where frames start and end. It doesn't tell you which request a frame answers. The companion protocol has no request IDs on local commands: a reply is linked to its request by **what kind of frame it is and when it arrives**, and for mesh requests by a **tag or key prefix** inside the frame.

Every frame from the radio is one of three kinds.

## Kind 1: Local request → immediate response

The radio can answer from its own memory, so the reply comes straight back.

```
app   → radio   command: device query
radio → app     response: device info        (within milliseconds)
```

Examples: app-start (returns self info), device query, get contacts, get battery.

The reply is the **next frame of the expected type**, or a generic `OK`/`ERROR`. Because there's no request ID, **only one command can be outstanding at a time**: if two were in flight and an `OK` came back, you couldn't tell which one it answered. That's why the spec says "one request on the air at a time in the client by default."

## Kind 2: Mesh request → sent confirmation → later push

The answer has to cross the radio mesh: your companion transmits over LoRa, the repeater replies over LoRa, maybe through several hops. That takes seconds, and the reply might never come.

```
app   → radio   command: request status from repeater X
radio → app     response: "message sent"     (immediately)
                  ├─ a tag / expected ack
                  └─ a suggested timeout
   ...seconds pass; other frames may arrive here...
radio → app     push: status response         (later, or never)
                  └─ carries the tag or X's public-key prefix
```

Two steps:

1. **The immediate "sent" response** confirms the radio queued the packet. It carries a value to match the later answer against, and the radio's estimate of how long to wait (based on the path length and radio settings).
2. **The push** arrives later and is matched back on that tag, or on the target's public-key prefix.

Login, status, telemetry, trace and neighbours all work this way.

**Timeout rule (from the spec):** wait at least the radio's suggested timeout, with a floor the caller sets. If nothing matches in time, return `null`, not an exception. Lost replies are normal on a mesh.

**Important:** the "one at a time" rule applies to the *sent* step. While waiting for a mesh reply, the client must keep reading and routing other frames.

**To verify (M1):** the exact layout of the "sent" response (which bytes hold the tag and the timeout, and in what units), and which field each push type uses for matching. Take these from the firmware and meshcore_py, not from these notes.

## Kind 3: Unsolicited pushes

The radio reports things nobody asked for, at any time:

- an advert heard from another node
- a new contact added
- a path update
- messages waiting to be fetched
- an ack for a message you sent
- RX log data (raw packet info)

These go straight to the `Events` stream (`IAsyncEnumerable<MeshEvent>`).

**To verify (M1):** in the firmware, push codes appear to use a separate high range of values from response codes, which would let the reader tell them apart from the code byte alone. Confirm this against `companion_radio` when writing `Protocol/`.

## Why this shapes the design

A push can land **between** a command and its response:

```
app   → radio   command: device query
radio → app     push: advert            ← not the answer
radio → app     response: device info   ← the answer
```

So the library can't simply read the next frame after sending a command. Instead:

- **One reader loop** owns the transport and reads every frame.
- Each frame is **parsed into an event** and published.
- A waiting command **subscribes** for the frame type (and tag) it expects, and ignores the rest.
- Pushes flow to `Events` whether or not a command is waiting, and **the event stream is never blocked by a waiting command**.

This is the "request-then-push pattern" the spec wants the client to make easy. To the caller, `RequestStatusAsync` looks like one awaitable call. Underneath, it sends a command, waits for "sent", then waits for a matching push with a timeout.

## Check yourself

- You send get-battery and the next frame is an advert push. What happens? (Answer: the advert goes to `Events`; the command keeps waiting for the battery response.)
- Why does `RequestStatusAsync` return `StatusResponse?` and not throw on timeout? (Answer: a lost reply is a normal mesh outcome, not an error.)
- Could you send a device query while a status request is waiting for its push? (Answer: yes in principle. The status request's sent step is already done, so only the push wait remains, and it's matched by tag or prefix, not by order. Whether the client allows this is a design choice for M2.)
