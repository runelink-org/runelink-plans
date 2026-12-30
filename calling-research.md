# Calling research

This compares SFUs for voice and video calls ([#23](https://github.com/runelink-org/runelink/issues/23)) and reports what two small test SFUs and a prototype showed. It only gives information about options: nothing in it is decided. [Calling proposal](calling-proposal.md) uses it to propose answers to the calling plan's [open decisions](voice-and-video-calling.md#open-decisions).

Versions, dates, and links were checked on December 30, 2026. Statements that are guesses rather than checked say so.

**In short:** none of the options is a complete fit. Complete servers bring their own protocol and a second binary. Of the libraries, str0m fits the host's build and the planned protocol best but leaves the forwarding code to us, and mediasoup brings that code but is harder to build and has no SDP.

**Pending:** the measurements and the prototype's results, which are marked below.

## What the SFU has to do

From the [calling plan](voice-and-video-calling.md) and the release targets of `runelink-server`:

- Run as a child process of the host on Linux (x64 and ARM, with a static musl build for x64), macOS (ARM), and Windows (x64), without anything else to install.
- Take all media on one port, over UDP with a TCP fallback.
- Forward simulcast video with temporal layers, and choose layers by bandwidth.
- Use Runelink's own signaling, with SDP offers and answers, and its own join tokens.
- Have a license that fits GPL-3.0.

## Options

| | Kind | Version | License | On every release target | One port, UDP and TCP | SDP |
| --- | --- | --- | --- | --- | --- | --- |
| [str0m](https://github.com/algesten/str0m) | Rust library for WebRTC, without I/O | 0.26.0, November 22 | MIT or Apache-2.0 | [Yes](https://github.com/algesten/str0m#platform-support), except that musl isn't listed | Yes, we own the sockets | Yes |
| [mediasoup](https://github.com/versatica/mediasoup) | C++ SFU with a Rust API | 1.0.0, December 23 | ISC | Not musl in its [CI](https://github.com/versatica/mediasoup/tree/v3/.github/workflows) | Yes | No |
| [webrtc-rs](https://github.com/webrtc-rs/webrtc) | Rust library for WebRTC | 0.21.5, with 0.22 in alpha | MIT or Apache-2.0 | Probably, not checked | Yes | Yes |
| [LiveKit](https://github.com/livekit/livekit) | Complete server in Go | 1.14.1, December 16 | Apache-2.0 | [No macOS binaries](https://github.com/livekit/livekit/blob/master/.goreleaser.yaml) | UDP and TCP ports are separate settings | Inside its own protocol |
| [Janus](https://github.com/meetecho/janus-gateway) | Complete server in C | 1.4.7 | GPL-3.0 | [No Windows](https://github.com/meetecho/janus-gateway#readme) | Not checked | Yes |
| [Galene](https://github.com/jech/galene) | Complete server in Go | 1.2.3 | MIT | Not checked | [UDP, with TCP through its own TURN server](https://github.com/jech/galene/blob/master/galene-install.md) | Inside its own protocol |

Others were ruled out early:

- **[Jitsi Videobridge](https://github.com/jitsi/jitsi-videobridge)** needs a Java runtime.
- **[Pion](https://github.com/pion/webrtc)** is the Go counterpart of webrtc-rs, so it would add a second language and binary without being a complete SFU.
- **[ion-sfu](https://github.com/ionorg/ion-sfu)** has had no changes since 2023.
- **[SRS](https://github.com/ossrs/srs) and [MediaMTX](https://github.com/bluenviron/mediamtx)** are streaming servers, made for one sender and many viewers.

### Complete servers

LiveKit is the best of these and is by far the fastest way to a full feature set. It would be a good choice if calls were a separate product. Here it works against the plan:

- It has its own rooms, tokens, permissions, and client protocol. Clients would use LiveKit's SDKs and connect to it for signaling, instead of signaling through their home host.
- Every host would need a second binary, which we would have to build for macOS ourselves.
- Our own API would be a layer over its API, so replacing it later would change the protocol for clients.

The others have the same problem of a second binary, with fewer platforms.

### Libraries

- **mediasoup** is the only library that is a complete SFU. It chooses layers, shares out bandwidth, rewrites streams when switching, and reports who is speaking, and it has been used in production for years. What it costs is described [below](#what-each-would-cost).
- **str0m** does the WebRTC part and leaves forwarding to us. It is a state machine without threads or sockets, which suits an SFU with one task and one port.
- **webrtc-rs** covers about the same as str0m. It was [rewritten](https://github.com/webrtc-rs/rtc) in 2026 around a sans-I/O core much like str0m's, first released in July. It offers no more SFU parts than str0m, and is worth another look if str0m disappoints.

So the test was between str0m and mediasoup.

## What each would cost

| | str0m | mediasoup |
| --- | --- | --- |
| Code we own | Forwarding, layer choice, timestamps when switching, sockets | Little, apart from translating SDP |
| Test SFU | About 590 lines of Rust | About 140 lines of Rust, plus its client library in the browser |
| To build it | Nothing the host doesn't need already, as both use `aws-lc` | A C++ compiler, Python 3 with pip, Meson, and downloads during the build |
| Clean release build | Pending | Pending |
| Binary | Pending | Pending |
| If it crashes | Memory-safe Rust, apart from cryptography | The C++ worker runs on a thread of our process, so it takes the SFU process down |
| Stability | Before 1.0, with breaking changes in almost every release | 1.0 for Rust is a week old, but the worker is mature |
| Activity | 335 commits in a year, a third by its author | 651 commits in a year, most by one author |

Details behind the table:

- **SDP:** mediasoup has none. It describes media with its own parameters, and a client library in the browser turns those into SDP. The plan says that the protocol carries SDP offers and answers. Using mediasoup means either changing that, so that every client needs mediasoup's library or its equivalent, or writing the translation in Rust ourselves.
- **musl:** the static Linux build is the riskiest target for mediasoup. It [has been built on Alpine](https://github.com/versatica/mediasoup/blob/v3/doc/Building.md), but our release build targets musl from Ubuntu, which would need a C++ toolchain and standard library for musl. str0m's only C dependency is `aws-lc`, which `runelink-server` already ships on every target through `sqlx`. Neither was built for musl here, because the toolchain isn't installed.
- **DTLS:** str0m uses [dimpl](https://github.com/algesten/dimpl), a DTLS implementation in Rust from the same author that is under two years old. It can use OpenSSL instead. mediasoup uses OpenSSL.
- **Security record:** mediasoup published [eight advisories](https://github.com/versatica/mediasoup/security/advisories) between June and October 2026, most of which let a participant crash the worker, and one an out-of-bounds write. str0m has published none, but its [changelog](https://github.com/algesten/str0m/blob/main/CHANGELOG.md) has fixes for panics that a peer could cause, such as #1143 in 0.26.0. Fewer advisories may only mean that fewer people looked. Either way, a participant may be able to crash an SFU, which is a good reason for it to be its own process that restarts quickly.
- **Production use:** str0m names [one company](https://github.com/algesten/str0m#readme) that uses it as an SFU. Its README says that its example SFU isn't meant for production, and that writing one is a significant undertaking.

## Measurements

**Pending.** Two small test SFUs with the same signaling, one on each library, will be measured with headless Chromium: time to join, CPU and memory, packet loss, narrow connections, layer switches, TCP, and recovery.

## What the prototype showed

**Pending.** A [prototype](https://github.com/runelink-org/runelink/pull/277), not for merging, puts one call between two federated hosts, with signaling through home hosts and media directly to the owning host's SFU process.

## Channel model

The calling plan needs a `voice` kind of server channel. It isn't built yet, because current clients can't handle one:

- **The SDK refuses the whole list.** Its [schema](https://github.com/runelink-org/runelink-sdk-js/blob/main/src/schema/channel.ts) names each kind of channel, and decoding a list with one unknown kind failed when tried with 0.7.8. One voice channel would keep a server from loading.
- **Hosts do the same**, since `ServerChannelContent` in `runelink-types` is an enum without an unknown case. A home host that wasn't updated couldn't pass on a server with a voice channel. This is from reading the code.
- **The web app** would show it as a `#` channel that opens nothing.

New kinds have been handled by raising the version of the channel capabilities, as [document channels](https://github.com/runelink-org/runelink/commit/275e001) did, which makes older clients and hosts update. That works for voice too, but is only worth it once there are calls to join.
