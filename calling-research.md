# Calling research

This compares SFUs for voice and video calls ([#23](https://github.com/runelink-org/runelink/issues/23)) and reports what two small test SFUs and a prototype showed. It only gives information about options: nothing in it is decided. [Calling proposal](calling-proposal.md) uses it to propose answers to the calling plan's [open decisions](voice-and-video-calling.md#open-decisions).

Versions, dates, and links were checked on December 30, 2026. Statements that are guesses rather than checked say so.

**In short:** str0m fits the host's build and the planned protocol best, but leaves the forwarding code to us. mediasoup brings that code, but is harder to build and has no SDP. They used about the same CPU. With packet loss, a small SFU on str0m that forwards single packets now matches mediasoup for audio. Its video still freezes more, and shows fewer frames, at 5% loss and above. Complete servers such as LiveKit bring their own protocol and a second binary.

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
| Test SFU | About 590 lines of Rust forwarding whole frames, or 890 forwarding [single packets](#what-forwarding-packets-takes) | About 140 lines of Rust, plus its client library in the browser |
| To build it | Nothing the host doesn't need already, as both use `aws-lc` | A C++ compiler, Python 3 with pip, Meson, and downloads during the build |
| Clean release build of the test SFU, on a busy two-core machine | 7 minutes | 13 minutes |
| Its binary | 13 MB | 19 MB |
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

Two small test SFUs with the same signaling, one on each library, were measured with headless Chromium 161 sending a fake camera and microphone. Video was 960×540 at 20 frames per second, with three simulcast layers of three temporal layers each. They are throwaway code and aren't published.

**What these numbers can't tell:** everything ran on one shared machine with two cores, including the browsers. Most tests ran once or twice, for 10 to 15 seconds. Apart from those with packet loss, they used the version of the str0m SFU that forwards whole frames. They show large differences between the two, not how many people a host can serve, and nothing about real networks or other browsers.

### Costs and joining

| | str0m | mediasoup |
| --- | --- | --- |
| CPU, 5 people all talking (1,000 packets out per second) | 6% of a core | 5% |
| CPU, 10 people all talking (4,500 packets out per second) | 14% | 16% |
| CPU, one camera to 4 viewers | 4% | 3% |
| Memory, 10 people | 15 MB | 26 MB |
| First audio after joining, median of 9 | 103 and 124 ms | 94 ms |
| First video frame | 208 and 232 ms | 142 ms |
| First audio, with 60 ms added to each signaling message | 266 and 268 ms | 333 ms |
| Audio with UDP blocked | Worked, over TCP on the same port | Worked, over TCP on the same port |

CPU is effectively the same. With realistic signaling delays, the difference in joining comes from round trips: mediasoup needs more of them than one offer and answer.

### Bad networks

Random loss was added in each direction between the browsers and the SFU, with 20 ms of delay each way, so a packet from one person to another could be lost twice. The test SFU on str0m came in two versions: one that takes whole frames from str0m and has them packed again, and one that forwards each packet as it arrives, as mediasoup does. The SFUs took turns, so that other work on the machine affected them alike. Each number is the median of 4 to 12 runs of 10 seconds, with the lowest and highest in parentheses.

**Video**, sent at 20 frames per second:

| Loss each way | | str0m, single packets | str0m, whole frames | mediasoup |
| --- | --- | --- | --- | --- |
| 0% | Seconds frozen | 0 | 0 | 0 |
| | Frames per second | 20 | 20 | 20 |
| 5% | Seconds frozen | 0.4 (0–1.3) | Not repeated | 0 (0–0.3) |
| | Frames per second | 17 (15–17) | | 19 (18–20) |
| 10% | Seconds frozen | 1.1 (0–3.7) | 1.7 (0.5–2.2) | 0.3 (0–1.9) |
| | Frames per second | 14 (6–19) | 20 (20–20) | 17 (15–19) |
| 20% | Seconds frozen | 2.4 (0.8–7.3) | 6.6 (2.4–8.3) | 1.1 (0–4.5) |
| | Frames per second | 6 (4–12) | 13 (11–17) | 15 (11–18) |

At 20%, both dropped to low resolutions: 135p with str0m, and 135p or 270p with mediasoup.

**Audio**, as the share that the browser had to conceal:

| Loss each way | str0m, single packets | The same, resending audio | The same, with redundant audio | str0m, whole frames | mediasoup |
| --- | --- | --- | --- | --- | --- |
| 5% | Not measured | 5% (4–7) | 0.5% (0.4–0.7) | Not repeated | 5% (4–5) |
| 10% | 17% (15–19) | 9% (6–11) | 3% (1–5) | 18% (17–20) | 10% (8–13) |
| 20% | 27% (26–31) | 17% (14–20) | 10% (9–11) | 27% (25–33) | 17% (16–20) |

- **Audio is solved.** mediasoup does better by default because it resends audio that was lost on the way to a listener. Doing the same made str0m as good. Redundant audio ([RED](https://www.rfc-editor.org/rfc/rfc2198)), where each packet repeats the one before it, was better than either. The SFU only has to pass it on, but it adds to the bitrate, and only Chromium was tried.
- **Video got better, but isn't equal.** Single packets froze less than whole frames, but showed fewer frames at 10 and 20%. Against mediasoup, str0m froze more and showed fewer frames at every level of loss, although single runs overlap.
- **The bandwidth estimate isn't the cause.** At 20% loss, str0m's was mostly between 50 and 110 kbit/s, which leaves little more than the lowest layer at 5 frames per second. Four runs without it, which were also the ones with redundant audio, had a higher resolution, but still froze for 2.5 seconds (0.6–2.7) and showed only 7 frames per second. At 5 and 10%, turning it off didn't help either.
- **Asking sooner for lost packets doesn't help.** str0m does it every 33 ms, while mediasoup does it at once. With that changed to 5 ms in a copy of str0m, the results were the same within the spread. What causes the rest of the gap is unknown, and it may be a mistake in the test SFU.
- **Resending was limited too.** By default, str0m stops resending once that is 15% of what it sends. The limit was off in all of these runs, but wasn't in the first ones, which had shown the whole-frame version freezing for 1.3 to 2.3 seconds at 10% loss and 5.2 to 8.8 at 20%. Taking it off alone changed little.

20% each way is a very bad connection, on which more than a third of the packets between two people are lost. Losses here were also random, while real ones often come in bursts.

When the connection to a viewer narrowed to 500 kbit/s, neither froze. Once it ended, full quality was back after about 6 seconds with str0m and 2 with mediasoup. mediasoup switched between 270p and 135p at 20 frames per second. The str0m SFU stayed at 540p but dropped to 5 frames per second, because of the order its layers had then. A camera should lose resolution first instead, which it did in the loss tests above, and a screen share frame rate.

### What forwarding packets takes

This is the part of an SFU that mediasoup brings and str0m leaves to us. In the test SFU it took about 300 lines, replacing 80 that forwarded frames:

- giving packets new numbers for each receiver, so that layers left out on purpose close up but lost packets stay missing and are asked for
- the same for VP8's picture numbers. str0m writes them into the packets, so we only have to work out the numbers
- starting a new layer at a keyframe, including packets that arrived before the keyframe's first one
- resending audio

mediasoup has about 1,500 lines of C++ for the first three. What it has that ours still lacks:

| Part | State of the test SFU | What is missing |
| --- | --- | --- |
| Switching simulcast layers | Works | Lining up timestamps by the sender's clock instead of by arrival, and handling a layer that the sender stops |
| Bandwidth | str0m estimates it, and about 60 lines of ours share it out | An estimate that holds up at high loss, and reacting faster than every half second |
| Keyframe requests | Asked for until one arrives, at most every 0.3 seconds for each layer | Little |
| Reordering | Late packets get the number they would have had | Nothing known, but only two small tests cover it |
| Asking senders for lost packets | str0m does it, every 33 ms and up to 5 times | mediasoup asks at once and up to 10 times. Asking sooner made no difference here |
| Resending audio | Works, but through an interface that str0m [means for testing](https://docs.rs/str0m/0.26.0/str0m/rtp/enum.RawPacket.html) | A change to str0m, or redundant audio instead |
| Other video codecs | None | str0m only rewrites VP8. H.264, VP9, and AV1 would need their own code, which mediasoup has |

So the real cost isn't the first 300 lines. It is finding and fixing what only shows on bad networks, and doing so for each codec that we add.

### Switching layers and failures

| | str0m | mediasoup |
| --- | --- | --- |
| Switching to the lowest layer | 0.2 and 0.6 seconds | 0.05 and 0.06 seconds |
| Switching to the top layer | 0.2 and 0.5 seconds | 0.12 and 0.13 seconds |
| Noticing that a client vanished | 15 seconds | 30 seconds, its default |
| Clients noticing that the SFU was killed | 5.6 seconds | 6.3 seconds |
| Starting again | 6 ms | 32 ms |

The str0m SFU only looks at layers every half second, which explains most of its slower switching.

## What the prototype showed

The [prototype](https://github.com/runelink-org/runelink/pull/277), which isn't for merging, puts one call between two federated hosts on one machine. It has about 1,400 lines of Rust: 775 for the SFU on str0m, 490 for the owning host, and 150 for the messages. Home hosts needed about 50 lines, since they only pass requests and updates on.

Tested with five headless Chromium participants, three of them on the second host:

| Tested | Result |
| --- | --- |
| Signaling | Every participant's page had one WebSocket, to its own home host |
| Media | Came from the owning host's SFU for everyone, over UDP. Everyone heard everyone, and saw the one camera |
| Joining from another host | Hearing everyone took about 0.2 to 0.6 seconds, with no network delay |
| Join tokens | One that was used, expired, missing, or another user's was refused, and so was joining without being a member |
| Killing the SFU | The host started another, and everyone heard each other again after 2.3 and 3.1 seconds in two runs |
| Killing the home host of three participants | Their media went on |
| Leaving the server during a call | Media stopped, the others saw it after 0.6 seconds, and joining again was refused |
| Killing the owning host | The SFU stopped too |

What it taught:

- **The host's side is small.** Relaying whole requests and sending the whole call kept home hosts almost free of call logic.
- **Whole-call updates need a revision number.** A reply and an update can overtake each other between hosts.
- **Clients must not miss updates while negotiating.** The first version dropped one that arrived during the first negotiation, so some people didn't hear each other until something else changed.
- **Joining without sending needs care.** Browsers refuse an offer without any media section, so someone who only listens, in a call where nobody sends yet, has to wait for the first stream or offer an unused section.
- **A new SFU ID makes recovery fast.** Browsers took 5 to 6 seconds to notice a dead SFU by themselves. With the ID in the update, clients reconnected as soon as the new one was up.

**One failure is unexplained.** In one run on a busy machine, the camera of a fifth participant didn't reach anyone within 12 seconds. It arrived in every run after that, including 12 in a row on a busy machine, and 46 with the test SFU, 30 of them with single packets.

What it doesn't show: other browsers than Chromium, real networks and NAT, more than five people, mobile clients, access that changes without leaving the server, and an SFU on another machine. No person has listened to or watched a call.

## Channel model

The calling plan needs a `voice` kind of server channel. It isn't built yet, because current clients can't handle one:

- **The SDK refuses the whole list.** Its [schema](https://github.com/runelink-org/runelink-sdk-js/blob/main/src/schema/channel.ts) names each kind of channel, and decoding a list with one unknown kind failed when tried with 0.7.8. One voice channel would keep a server from loading.
- **Hosts do the same**, since `ServerChannelContent` in `runelink-types` is an enum without an unknown case. A home host that wasn't updated couldn't pass on a server with a voice channel. This is from reading the code.
- **The web app** would show it as a `#` channel that opens nothing.

New kinds have been handled by raising the version of the channel capabilities, as [document channels](https://github.com/runelink-org/runelink/commit/275e001) did, which makes older clients and hosts update. That works for voice too, but is only worth it once there are calls to join.
