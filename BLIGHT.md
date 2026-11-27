# blight's fork of lazymc

This is [timvisee/lazymc](https://github.com/timvisee/lazymc) v0.2.11 with one patch, for
[blight](https://github.com/blighthosting/platform)'s nano Minecraft servers. lazymc is GPL-3.0 (see `LICENSE`), and
so is this fork. Every changed line is marked with a `blight:` comment; the branch is `blight/proxy-listener`, and the
nano image builds a pinned commit of it.

## The patch: a PROXY protocol v2 listener

lazymc can already _send_ a PROXY v2 header to the server it runs (`send_proxy_v2`), but the address it puts in is
always the TCP peer of the connection it accepted. Behind another proxy (mc-router, which routes players by the
address they typed), that is the proxy's address, not the player's, and a PROXY header from that proxy would be read as
Minecraft bytes.

The patch adds `public.proxy_address`: a second listener that **requires** a PROXY v2 header on every connection and
takes the client's address from it. That address is then used everywhere lazymc uses the client's: IP bans, logs, and
the PROXY header it sends to the server (direct, `hold`, `forward` and `lobby` alike). The usual `public.address`
listener is unchanged: no header expected, the socket peer is the client.

- Only PROXY v2, TCP over IPv4 or IPv6. A `LOCAL` header (a proxy's health check) means the peer itself.
- No header, a v1 header, a malformed or oversized one, or none within 5 seconds: the connection is dropped.
- Exactly the header is read, so the Minecraft bytes after it are untouched.
- A v4 client with a v6 local address (or the reverse) is sent on as v6 (v4-mapped), as PROXY v2 requires one family.

**Only expose `proxy_address` to the trusted proxy.** Whoever can reach it can claim any client address. blight
binds it where only the node itself can reach it (a 127.0.0.1 allocation; mc-router runs on the node).

Tests: `cargo test proxy::tests`.
