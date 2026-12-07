# h2-net - Roadmap

> Path from scaffold to a stable 1.0. Hard parts are front-loaded; each phase has hard exit criteria.
> Design and decisions: [`PLAN.md`](./PLAN.md).
>
> **Anti-deferral rule:** no listed hard task moves to a later phase unless this file records the move and the reason.

## v0.1.0 - Scaffold (DONE, 2026-10-13)
- [x] Manifest, README, CHANGELOG, REPS, dual license, CI, deny, clippy, rustfmt, DIRECTIVES, ROADMAP, PLAN.

## v0.2.0 - Codec (frames and HPACK; API locked for those modules)
The design lock of 0.2.0 now covers the codec only; the connection API moves to 0.3.0, where it is designed with serve-net's engine slot (D-007).
- [x] Every frame type of RFC 9113 and `PRIORITY_UPDATE` (RFC 9218): decode as borrowed views, encode, and every check RFC 9113 puts on a frame by itself. `decode(encode(f)) == f`.
- [x] Size limits from `SETTINGS_MAX_FRAME_SIZE`, checked from the header before the payload is buffered.
- [x] `SETTINGS` parameters with their ranges (RFC 9113, RFC 8441, RFC 9218).
- [x] HPACK decoder and encoder: bounded dynamic tables, Huffman coding, the header list budget, size update rules, credentials never indexed.
- [x] RFC 7541 Appendix C examples, byte for byte, and the static table and Huffman code generated from the RFC's text.
- [x] Fuzz targets for the frame decoder, the HPACK decoder, the HPACK round trip, and the Huffman code; a CI smoke run for each.
- [x] Benchmarks: frame decode and encode, HPACK decode and encode of realistic request and response sections, the HPACK bomb, the Huffman code (baseline in PLAN section 7).
- [x] Released as part of v0.3.0 (not on its own).

## v0.3.0 - Engine
- [x] Connection preface, `SETTINGS` exchange and acknowledgment, `PING`, `GOAWAY` and graceful shutdown.
- [x] Stream state machine (RFC 9113 section 5.1), concurrent stream cap.
- [x] Flow control: connection and stream windows, `WINDOW_UPDATE`, `SETTINGS_INITIAL_WINDOW_SIZE` changes.
- [x] Field blocks across `CONTINUATION` with a block budget; pseudo-header and connection-specific field checks (RFC 9113 section 8).
- [x] Mapping to http-net's request type; responses from status and fields (HTTP/1.1's connection fields dropped).
- [x] Every budget in PLAN section 5, each with an attack test that must fail without it; offences reported (`ConnError::is_abuse`) so serve-net can make them bouncer strikes.
- [x] A fuzz target for the connection.
- [ ] The priority field's dictionary parser moves to parse-net's Structured Fields once http-net depends on a parse-net that has them (one parse-net in the tree, not two).
- [x] Priority signals (RFC 9218): read and reported to the driver (moved here from v0.4.0's list once built; the scheduling stays serve-net's).
- [x] Released: tagged v0.3.0 on GitHub, 2026-11-20. Not published on crates.io; 0.3.1 is the first publish (D-016).

## v0.4.0 - Client, and in serve-net
- [x] The client side: `ClientConn`, sharing the protocol and the budgets with the server side (D-015); tests against the server side in memory; a fuzz target with a hostile server.
- [ ] A response head as http-net's type, once http-net has an owned response head (asked of http-net).
- [x] HTTP/2 measured against HTTP/1.1 on the same work (`h1/requests_10k`); the encoder's static lookup and the per-head allocation taken (PLAN section 7).
- [ ] The rest of the gap: the experiments in PLAN section 7.
- [ ] serve-net's engine slot for several streams per connection; ALPN `h2` selects h2-net; serve-net's scheduler uses the priority signals. Waits on h2-net's first functional release: serve-net takes dependencies at published versions only, never by path.
- [x] Head pooling: tried and rejected (PLAN section 6).
- [x] v0.3.1: the client side, released and published on crates.io, the first publish (D-016).
- [x] Extended `CONNECT` (RFC 8441), server side, off unless `Config::connect_protocol` is on: `SETTINGS_ENABLE_CONNECT_PROTOCOL`, `:protocol` with the section 4 rules, the request reported as the `GET` it replaces with `ServerConn::protocol`, and the stream a tunnel after its `2xx` (D-017). For serve-net's WebSocket over HTTP/2. Tests for both settings and the rules, and the server fuzz target sends extended `CONNECT`s with the setting on and off.
- [x] A peer's `WINDOW_UPDATE` for a stream that just closed no longer pushes a client that gives window back for every `DATA` frame over the control budget: `DATA` frames sent count as work (D-018).

## v1.0.0 - Stable
- [ ] Frozen after direct mode has served HTTP/2 in production.
