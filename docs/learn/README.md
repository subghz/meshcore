# Learning the MeshCore companion protocol

Notes written while building SubGhz.MeshCore, one lesson per concept, in the order the library needs them. Each lesson ties the protocol to the code that implements it.

Sources, in order of authority: the firmware (`examples/companion_radio` in meshcore-dev/MeshCore), then meshcore_py, then the official companion protocol doc. Any code value or field offset in these notes must cite one of them. Anything marked **To verify** hasn't been checked against the source yet.

## Lessons

### Part 1: The wire

1. [Framing](01-wire/01-framing.md): how a byte stream becomes frames
2. [Three kinds of exchange](01-wire/02-exchanges.md): immediate replies, delayed mesh replies, and unsolicited pushes

### Planned

- **Part 2, Session:** app-start and self info, device query, ESP32 reset on open
- **Part 3, Contacts:** the contact table, public keys and prefixes, adding a contact
- **Part 4, Talking to repeaters:** login, status, telemetry (Cayenne LPP), neighbours
- **Part 5, Paths and trace:** routing paths, path updates, trace and SNR per hop
- **Part 6, Events:** adverts, new contacts, RX log data, acks, messages waiting
