# Calling proposal

**Status: proposed. Nothing here is approved yet.** It proposes an answer to each [open decision](voice-and-video-calling.md#open-decisions) in the calling plan ([#23](https://github.com/runelink-org/runelink/issues/23)), within what that plan already decides. The evidence is in [Calling research](calling-research.md), and [the last section](#decisions-to-make) lists what needs a decision.

Terms are from [Runelink architecture](architecture.md#terminology) and the [calling plan](voice-and-video-calling.md#terminology).

## Overview

**Proposed:**

- **SFU:** our own small SFU built on the str0m library, for voice and video, in the `runelink-server` binary, run as a child process.
- **Negotiation:** clients make every offer, and the SFU answers. Everything is a request with one reply.
- **State:** the owning host sends the whole call each time it changes. There are no join, leave, or stream events to miss or reorder.
- **Reconnecting:** always a new media connection with a new join token, which takes over the participant's place in the call.
- **Home hosts:** pass call requests and updates on, and keep no call state.

```mermaid
flowchart LR
    client[Client] <-->|signaling| home[Home host]
    home <-->|signaling, federation| owner[Owning host]
    owner <-->|internal API| sfu[SFU process]
    client <-->|"media, directly (UDP or TCP)"| sfu
```

## SFU implementation

**Proposed:** build the SFU on [str0m](https://github.com/algesten/str0m), as a hidden `runelink-server sfu` subcommand.

str0m does WebRTC itself: ICE, DTLS, SRTP, retransmission, and bandwidth estimation. We would own what an SFU adds: sockets, who receives what, choosing layers, and renumbering packets and lining up timestamps when switching between them. The [research](calling-research.md) compares it with the alternatives. mediasoup is the one to use instead if we would rather own less media code and accept a harder build.

**Packet loss** was the condition for this choice, and was [tested again](calling-research.md#bad-networks) after finding [why video was worse](calling-research.md#why-video-was-worse) than with mediasoup:

- **Audio** meets it, and was as good as with mediasoup. Sending it again to listeners uses an interface that str0m means for testing, so the real SFU needs a small change to str0m, or redundant audio instead.
- **Video** was close to mediasoup up to 10% loss each way, with about one frame per second less in most tests. That took about 110 lines of fixes in our own code and no change to str0m.
- **At 20% each way**, video is still worse than with mediasoup, by up to 9 frames per second, and it mostly froze longer. The reason isn't fully known. More than a third of the packets between two people are lost then, and mediasoup's video was mostly down to 135p too.

So the recommendation is now str0m for video too, no longer only for voice. It counts loss up to 10% each way as what matters, which is part of the decision. Voice still comes first, which is also the calling plan's [order](voice-and-video-calling.md#implementation-priorities). The tests used one machine, headless Chromium, and one short delay, so repeat them with other browsers and longer delays before building video. If video isn't close to mediasoup at up to 10% loss then, change to mediasoup. The protocol below should stay, since the host could translate SDP for it, but that is extra code to write.

mediasoup is the better choice from the start if video on very bad networks matters more than an easy build, if a possible change later isn't acceptable, or if we don't want to find and fix problems like these ourselves. There will probably be more of them. The research lists [what our own forwarding still lacks](calling-research.md#what-forwarding-packets-takes).

## SFU deployment

**Proposed:** the SFU connects to its host, not the other way around, whether it is local or remote.

- It opens a WebSocket to `/internal/sfu` on its host and introduces itself with an ID that is new each time it starts. Only the host needs a reachable address and a listening port.
- **Local SFUs:** the host starts the child process and gives it the host's URL, a random secret, and the media address over stdin, since other users of the machine can see arguments. The SFU stops when stdin closes, so it can't outlive its host.
- **Remote SFUs (later):** the same connection, with a credential that a host admin creates. It allows only this API.
- **Assignment (later):** one call is always on one SFU. The host picks the connected SFU with the least load when the call starts.
- **Addresses:** the address to listen on and the address to give clients are separate settings, because they differ behind NAT and in containers.

| Host to SFU | Meaning |
| --- | --- |
| `welcome` | The host's public key for join tokens |
| `negotiate` | A participant's offer, wanted streams, and join token if the connection is new. Answered by `negotiated` |
| `remove` | The participant left or lost access |

| SFU to host | Meaning |
| --- | --- |
| `hello` | The SFU's ID |
| `negotiated` | The answer, or why there is none |
| `connected` | A participant's media connection is up, or the streams they send changed |
| `disconnected` | A participant's media connection ended |

## Join tokens

**Proposed:** a compact JWT, signed with the owning host's existing EdDSA key, valid for 30 seconds.

| Claim | Value |
| --- | --- |
| `iss` | The owning host |
| `aud` | The SFU's ID |
| `sub` | The user, as `name@host` |
| `call_id`, `participant_id` | The place in the call that it is for |
| `jti` | A random ID, which the SFU accepts once |
| `iat`, `exp` | 30 seconds apart |

- **Verification:** the host gives the SFU its public key when it connects. The SFU needs no JWKS request, database, or call back to the host, so this works the same for a remote SFU.
- **Single use:** the SFU remembers used `jti`s until they expire. A restarted SFU has a new ID and so refuses every older token, which means it can forget them.
- **Use:** the client sends it with the first offer of a media connection. Later offers on that connection don't need one.
- **Permissions:** claims such as whether the user may speak can be added once permissions are decided.

**Alternative:** a random string that the host gives to both the client and the SFU. It is simpler and enough while all signaling passes through the owning host. The JWT costs little more, because the host already has the key and the library, and it would also work if clients later sent offers straight to an SFU.

## Signaling

**Proposed:** one `calls` capability with one request type, whose variants are below. Home hosts pass the request on without looking inside, so most changes to calls won't need changes to home hosts' code.

| Request | Contains | Reply |
| --- | --- | --- |
| `get` | | The call, if there is one |
| `join` | The participant ID, when reconnecting | The call, a participant ID, and a join token |
| `negotiate` | Participant ID, offer, the stream wanted in each receiving media section, and the join token if the connection is new | The answer |
| `leave` | Participant ID | |
| `ring` | Who to ring. In DMs, everyone else by default | |
| `decline` | | |

There is one update, `call_updated`, to members of the channel's server or DM. It has the whole call:

```json
{
    "voice_channel_ref": { "host": "example.com", "id": "…" },
    "revision": 1798628400000000,
    "call": {
        "id": "…",
        "sfu_id": "…",
        "participants": [
            {
                "id": "…",
                "user_ref": { "host": "example.org", "name": "alice" },
                "streams": [
                    { "id": "…", "kind": "audio", "source": "microphone" },
                    { "id": "…", "kind": "video", "source": "camera" }
                ]
            }
        ],
        "shares": [],
        "rings": [{ "user_ref": { "host": "example.org", "name": "bob" }, "state": "ringing" }]
    }
}
```

- **Whole calls** make updates larger but remove a class of bugs: a missed update is corrected by the next one. A participant is about 300 bytes, so this suits the small calls the plan targets. A room with hundreds of people would need changes only.
- **Revisions** only go up, even across host restarts, since they are based on the time. A reply and an update can overtake each other between hosts, so clients ignore anything older than what they have. The prototype had this bug at first.
- **Listing:** participants are listed from what the SFU reports, never from requests, because the SFU's session is authoritative. Someone who got a token but never connected is never shown.
- **Devices:** a participant is one user on one device, so a user can be in a call twice, such as while moving it from a laptop to a phone.
- **Connecting later:** like typing, the current calls of a user's channels are sent when their client or home host connects.

### Lifecycle

A participant's place, on the owning host:

```mermaid
stateDiagram-v2
    [*] --> Reserved: join
    Reserved --> Connected: SFU reports the connection
    Reserved --> [*]: 30 seconds pass
    Connected --> Connected: join again, and the new connection takes over
    Connected --> Reserved: the SFU stops
    Connected --> [*]: left, removed, or media timed out
```

- A call starts when its first participant connects, and ends when its last place is gone. A new one then has a new call ID.
- Only `Connected` places are shown, except that clients keep showing the previous list while a stopped SFU is replaced.

A client joining a call whose channel is on another host:

```mermaid
sequenceDiagram
    participant C as Client
    participant H as Home host
    participant O as Owning host
    participant S as SFU
    C->>H: join
    H->>O: join
    O->>O: check access, reserve a place
    O-->>H: call, participant ID, join token
    H-->>C: call, participant ID, join token
    C->>H: negotiate (token, offer, wanted streams)
    H->>O: negotiate
    O->>S: negotiate
    S->>S: check the token, once
    S-->>O: answer
    O-->>H: answer
    H-->>C: answer
    C->>S: ICE and DTLS, directly
    S->>O: connected, with streams
    O->>H: call_updated, for its members
    H->>C: call_updated
    Note over C,S: Others now negotiate to receive the new streams
```

### Ringing

**Proposed:** who is being rung is part of the call's update, not a series of events.

- The owning host adds a `ringing` entry for each user it rings. Their clients ring while their own entry says so, subject to their notification settings.
- Answering is joining, which removes the entry, so every other device of that user stops ringing.
- `decline` changes the entry to `declined`, and 45 seconds without an answer to `unanswered`, so the caller can see what happened.
- If the caller gives up, the call ends and its entries go with it.
- Only a participant of the call can ring others. Server voice channels refuse `ring`.

The plan says ringing isn't part of call state. The entries here are ephemeral, never decide who can join, and aren't recorded. They only share the call's update.

### Mapping to SIP

A gateway joins as an ordinary user with an ordinary WebRTC client, and ends the SIP side itself. The states above cover what [SIP](https://www.rfc-editor.org/rfc/rfc3261) needs:

| SIP | Calls |
| --- | --- |
| `INVITE` to a phone | The gateway's user is `ringing` |
| `180 Ringing` | Nothing to send, since the entry already says so |
| `200 OK` | The gateway joins |
| `486 Busy Here`, `603 Decline` | `decline` |
| `408 Request Timeout`, `480 Temporarily Unavailable` | The entry becomes `unanswered` |
| `CANCEL` | The entry goes away |
| `BYE` | `leave`, or being removed |
| `INVITE` from a phone | The gateway joins the DM's call, then sends `ring` |

Early media doesn't map: `183 Session Progress`, such as a carrier's announcements before a call is answered. The gateway would have to join in order to pass it on.

Keypad tones do, as WebRTC's [telephone events](https://www.rfc-editor.org/rfc/rfc7874#section-3), which str0m supports. Forwarding them wasn't tried.

## Negotiation and reconnecting

**Proposed:** clients make every offer.

- **Why:** two sides can never offer at once, so there is no conflict to resolve. The owning host never has to ask one particular client for something through its home host. It is also how [WHIP](https://www.rfc-editor.org/rfc/rfc9725) works, for the same reasons.
- **Receiving:** when a stream appears in `call_updated`, the client adds a receiving section to its connection and sends a new offer, with a map from each section's MID to the stream it is for. It chooses what to receive, so it can leave out a share that nobody opened.
- **One at a time:** a client has one negotiation in flight. Changes meanwhile are combined into the next one.
- **ICE candidates:** none are sent on their own. The SFU's fixed addresses are in its answer, and it learns the client's from their first packets. The SFU is [ICE-lite](https://www.rfc-editor.org/rfc/rfc8445#section-2.5), meaning that it only answers checks.
- **Listening only:** browsers refuse an offer without any media section, so a client that sends nothing offers an unused audio section.
- **Joining late:** the first offer already asks for every current stream, so joining takes one negotiation however many people are in the call.

**Reconnecting:** the client asks to `join` again with its participant ID, and makes a new connection. The SFU keeps the old one until the new one arrives, so others see no change in the list.

- An ICE restart would keep the same connection and be slightly faster. It would also need its own token check, since access must be checked on every reconnect, and it can't help after the SFU restarted. One way to reconnect is less to get wrong.
- Losing the signaling WebSocket doesn't affect media. The client gets the current call when it is back.

## Quality adaptation

**Proposed:** the SFU chooses a layer for each video a client receives, about twice a second:

1. Give every video its lowest layer.
2. Raise all of them a step at a time while the estimated bandwidth allows. Audio is taken off the top first and is never dropped. Cameras give up resolution before frame rate, and screens the other way around.
3. Going up needs 20% more room than staying, so quality doesn't flap.
4. Going down is immediate for temporal layers. Changing resolution waits for a keyframe, which the SFU asks the sender for.
5. When there is room for a higher layer, the SFU sends padding to find out whether the network can carry it.

Clients also say how large they show each video, and whether it is visible, as a hint that caps its layer. That needs one more request, or a field beside the wanted streams. A later improvement is telling senders to stop encoding layers nobody receives.

## Codecs and defaults

**Proposed:** Opus and VP8 only, at first.

- WebRTC browsers [must support](https://www.rfc-editor.org/rfc/rfc7742#section-5) VP8 and H.264, and [Opus](https://www.rfc-editor.org/rfc/rfc7874#section-3). One video codec means that everyone can receive everything, so no one has to advertise what they support.
- VP8 supports temporal layers, which the SFU can drop without decoding. Chrome and Safari let a page [ask for them](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/addTransceiver#browser_compatibility). Firefox doesn't, so assume that it may only send one.
- Opus should be sent with redundant audio ([RED](https://www.rfc-editor.org/rfc/rfc2198)) where browsers support it, since it repairs [packet loss](calling-research.md#bad-networks) without waiting for a round trip. Asking for lost audio again did at least as well in the tests, where the delay was short, and also works for bursts, so both together may be best.
- H.264 would save battery on devices that encode only it in hardware, and VP9 or AV1 would save bandwidth. Adding one later doesn't change the protocol, once each client can say what it supports, but the SFU's forwarding needs [its own code](calling-research.md#what-forwarding-packets-takes) for each.

| Stream | Layer | Resolution | Frame rate | Bitrate |
| --- | --- | --- | --- | --- |
| Microphone | | | | 32 kbit/s, with FEC and silence suppression |
| Camera | `f` | 1280×720 | 30 | 1,500 kbit/s |
| | `h` | 640×360 | 30 | 450 kbit/s |
| | `q` | 320×180 | 30 | 150 kbit/s |
| Screen | `f` | 1920×1080 | 15 | 2,500 kbit/s |
| | `q` | 640×360 | 5 | 200 kbit/s |

Each camera layer has three temporal layers. The numbers are near [LiveKit's defaults](https://github.com/livekit/client-sdk-js/blob/main/src/room/track/options.ts) and should be constants in clients, since the protocol and SFU don't depend on them. Sending all camera layers takes about 2.1 Mbit/s of upload, and browsers drop the top layer when there is less.

## Failures

**Proposed:**

| What fails | What happens |
| --- | --- |
| A client's network, briefly | Media resumes by itself |
| A client's network, for longer | The client reconnects when its connection fails. If it doesn't, the SFU times out its media and it leaves the call |
| A client's WebSocket or home host | Media continues. The client can't see changes until it is back |
| The SFU | The host starts it again and sends an update with the new `sfu_id`. Clients reconnect at once instead of waiting for a timeout, and places are kept for 30 seconds |
| The owning host, with a local SFU | The call ends, since the SFU stops too. Clients join again once the host is back |
| The owning host, with a remote SFU (later) | Media continues. The SFU connects again and reports who is in each call. Nobody can join or be removed meanwhile, so the SFU should end calls after a few minutes without a host |
| The connection between two hosts | The same as losing the home host, for its users. The owning host can still remove them, since it tells the SFU directly |

A host upgrade restarts its local SFU, so it interrupts every call for a few seconds. Avoiding that needs a remote SFU, or handing sockets over, and can wait.

## Network traversal

**Proposed:** no TURN or STUN servers at first.

- **STUN:** clients don't need one. The SFU has a public address and learns the client's address from its packets.
- **UDP blocked:** clients connect to the SFU over TCP, on the same port number. WebRTC browsers [must support](https://www.rfc-editor.org/rfc/rfc8835#section-3.4) this, and it exists for exactly this case.
- **What that doesn't cover:** networks that only allow TLS, or HTTP through a proxy. TCP media isn't TLS even on port 443. Those need TURN over TLS, which can be added later as another service of the owning host without changing the protocol, apart from a list of ICE servers in the reply to `join`.
- **Hosts at home:** the media port has to be forwarded for both UDP and TCP, and the public address configured. The host shouldn't ask a third-party STUN server for its address by default.

## Permissions

**Deferred by the plan, so this only checks that the design fits [Roles and permissions](roles-and-permissions.md).** It does, without a new permission:

- `read` could allow seeing and joining a call, `send` speaking, camera, and shares, and `moderate` removing or silencing others. DM members could do all but the last.
- The token would carry whether the user may send, and the SFU would refuse sending sections otherwise.
- The existing check when a member leaves becomes a check on every access change: users who lose `read` are removed from the SFU, and those who lose `send` have their streams dropped.
- `call_updated` is about one channel, so it needs the same `audience` as other updates from restricted channels.

## External participants

**Proposed:** nothing specific in the protocol. A gateway has users and joins calls as they would, whichever host owns the channel.

- This follows from the plan's [separation](voice-and-video-calling.md#external-interoperability) of owning a channel from running a gateway. The SFU sees another WebRTC client that sends only audio.
- Phone numbers need users that can be in DMs, so the gateway is probably an [adapter host](integrations.md#bots-or-adapter-hosts), as it is for texts ([#174](https://github.com/runelink-org/runelink/issues/174)).
- An outbound call is a DM with the phone number's user, whose gateway sees the ring. An inbound call is the gateway starting a call in that DM and ringing.
- Converting to and from telephone audio stays in the gateway.

## Channel model

**Proposed, and deliberately not built yet:**

- A `voice_channels` table, a `voice` kind of server channel that owns one, and one for each DM channel, as [the architecture](architecture.md#channels) describes. Existing DM channels get theirs in the migration.
- A `voice_channel_ref` beside `text_channel_ref` in the channel types.

This needs no open decision, but it shouldn't ship before calls do. Clients that don't know the new kind handle it badly, which the [research](calling-research.md#channel-model) describes, and until calls exist it is only dead code. It should be the first pull request of the real implementation, after clients ignore kinds they don't know.

## Decisions to make

Everything else above follows from these or is easy to change later.

| Decision | Recommendation | What depends on it |
| --- | --- | --- |
| **1. Which SFU?** | str0m with our own forwarding code, for voice and then video. Test packet loss again before building video, and change to mediasoup if it isn't close to it at up to 10% loss each way. mediasoup from the start if video on very bad networks matters more than an easy build | All media work, and whether the protocol can carry SDP as planned |
| **2. Who makes offers?** | Always the client | The signaling messages, for good. Changing it later breaks every client |
| **3. Whole-call updates, or an event for each change?** | Whole calls | The signaling messages, and how large calls can get |
| **4. JWT or random join tokens?** | JWTs signed with the host's key | The internal API. Easy to change, since clients only pass the token on |
| **5. Is ringing part of the call's update?** | Yes, as short-lived entries | DM calls and gateways, not calls in server channels |
| **6. First codecs?** | Opus and VP8 only | What clients must support. More can be added |
| **7. No TURN at first?** | Yes, only UDP and TCP to the SFU | Which strict networks can't join. Can be added without breaking anything |

The first three are needed before implementation starts. The simulcast numbers, timeouts, and layer choice are defaults to adjust with use.
