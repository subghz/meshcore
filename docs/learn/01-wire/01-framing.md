# 1. Framing

**Builds:** `Framing/FrameReader`, `Framing/FrameWriter` (milestone M1)
**Behavior reference:** meshcore_py `serial_cx.py` (`handle_rx`, `send`)

## The problem

A serial port or TCP socket delivers a **stream of bytes** with no message boundaries. One read might return half a message, or two and a half. Framing is how both sides agree where each message starts and ends.

## The format

MeshCore uses a **start marker plus length prefix**. Serial and TCP are identical.

```
App → radio:   3C  LL LL  <payload...>
Radio → app:   3E  LL LL  <payload...>
               │   └────── payload length, uint16 little-endian
               └────────── '<' (to radio) or '>' (from radio)
```

**Little-endian** means the low byte comes first. A 7-byte payload has length `0x0007`, written `07 00`. A 260-byte payload (`0x0104`) is written `04 01`.

The two directions use different markers, so in a raw capture (like FrameRecorder's) you can tell at a glance which way a frame went.

## The code byte

The first payload byte, which is counted in the length, says what the frame is:

- **Command:** the app asking for something.
- **Response:** the direct answer to a command.
- **Push:** something the radio volunteers, such as an advert it heard.

`CC` below stands for a code byte. Real values come from the firmware source when `Protocol/` is written.

```
3E 03 00 CC AA BB
│  └──┘  │  └───┘
│   │    │    data bytes, laid out per that code
│   │    code byte (response or push type)
│   length = 3 (the code byte + 2 data bytes)
start marker, radio → app
```

## What the reader has to handle

These are the cases the framing tests cover:

1. **Junk before the marker.** If the stream starts `00 FF 3E 03 00 …`, throw bytes away until you reach `3E`. This happens right after an ESP32 reboots and prints boot messages.
2. **Split frames.** One read returns `3E 03`, and the next returns `00 CC AA BB`. Keep a buffer and don't parse until all `3 + length` bytes have arrived.
3. **Several frames in one read.** Parse one, then keep going with what's left in the buffer.
4. **A length that doesn't make sense.** If the declared length is over 300, the "marker" was probably just a `0x3E` that happened to be inside junk. Drop that byte and search again. This is called **resynchronizing**. meshcore_py uses the same 300-byte limit.

## Check yourself

- What bytes does the app send for a 2-byte payload `AA BB`? (Answer: `3C 02 00 AA BB`. The length counts only the payload, and the code byte is part of the payload: here `AA` is the code byte. The 3 header bytes are never counted.)
- A read returns `3E 05`. What does the reader do? (Answer: buffer it and wait; the length isn't even complete yet.)
