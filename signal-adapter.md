# Signal adapter

This plan covers an adapter host that lets a person read and send Signal messages through Runelink with their existing Signal account ([#197](https://github.com/runelink-org/runelink/issues/197)). Shared terminology and architecture are defined in [Runelink architecture](architecture.md).

Nothing here is a confirmed decision yet. Research was done on 2026-12-24 against `runelink-core` at `c2aa0fd` and the sources at the end. Statements were checked in code or a source unless marked *(inferred)*. Nothing was run against Signal.

An experimental adapter was built on 2026-12-30 in [runelink-signal](https://github.com/runelink-org/runelink-signal), and is merged there as of 2027-01-02. It was only tested with a simulated Signal, never with a real account. Where it had to choose something, this plan marks the choice as *(proposed)*. Those are the builder's choices, not decisions, and the open questions below are still open.

## Direction from the issue

- The adapter is a federated host, a fork of `runelink-server`.
- Signal conversations map to one-to-one and group DMs, with no servers.
- Signal is authoritative for conversations, groups, and membership. The adapter mostly caches.

## Recommendations

| Question | Recommendation |
| --- | --- |
| Library | Run [signal-cli](https://github.com/AsamK/signal-cli) as a child process, over JSON-RPC. Move to mautrix-signal's `signalmeow` if history import becomes important. |
| Hosting | Self-run only at first, with one person per adapter host. Don't offer it to others until the legal and isolation questions are settled. |
| The person's identity | Their real `UserRef`, such as `alice@runelink.chat`, is the member and author in every conversation. |
| Contacts | One adapter user per Signal account, named by its ACI. Names shown to people come from display names ([#20](https://github.com/runelink-org/runelink/issues/20)). |
| Groups | Mirror the roster and roles from Signal. Changes made in Runelink are sent to Signal first, and what Signal then reports is stored *(proposed)*. |
| First version | Text in existing conversations, both ways, with edits, deletes, and replies. |
| Agents | No agent access in the first version. Afterwards, start with reading only and have a person approve what is sent. |

Two findings matter most:

- **Running the adapter yourself doesn't keep messages private from your home host.** Clients only talk to their home host, so every message passes through it in plaintext. Someone on `runelink.chat` who runs their own adapter still shows their Signal messages to `runelink.chat`.
- **An unmodified fork would expose the account.** `GET /users` lists all users without authentication, which here means the person's contacts. Any peer host's user can also create a DM with a local user, and signup is open to anyone. Without limits, strangers could message those contacts as the person.

## Library

| | signal-cli | presage | signalmeow (mautrix-signal) | libsignal alone |
| --- | --- | --- | --- | --- |
| Form | Java program with JSON-RPC, also a native x86_64 Linux build | Rust library | Go package inside the bridge | Rust, with Java, Swift, and Node wrappers |
| License | GPL-3.0 | AGPL-3.0 | AGPL-3.0 | AGPL-3.0 |
| Releases | Monthly, latest 0.14.11 on 2026-12-07 | Active commits, last release May 2025, used from Git | Monthly, latest v26.12 on 2026-12-16 | Several a month, use outside Signal is unsupported |
| Messages | Edits, deletes, reactions, quotes, receipts, typing, polls, attachments | Most of the same | Most of the same | Cryptography and networking only |
| Group changes | Full | Not in its API, though the library beneath it has them | Full, except accepting invites | None |
| History on linking | No | Receives the key but doesn't fetch the archive | Yes | Parts only |

- **Why signal-cli:** it covers everything the first two phases need, has a documented interface, and can be replaced without rebuilding the adapter. That last point matters, because Signal's own clients expire after about two months and signal-cli warns that older releases may stop working.
- **Its cost:** it needs Java 25 or the native build, whose download is about 123 MB, and ARM hosts must supply their own native library.
- **Its weak spot is delivery.** signal-cli saves a message to disk before acknowledging it to Signal, but deletes that copy once it has been handed to listeners. Its HTTP event stream replays the last 1,000 events by ID, from memory only. The adapter should store the last event ID along with its data and reconnect with it. A message is then lost only if signal-cli stops before the adapter stores it. The phone still has it.
- **presage** would keep everything in Rust, but it needs group changes added and tracks Signal with fewer people. It also acknowledges a message even if storing it fails.
- **mautrix-signal** is the most proven bridge. `signalmeow` would need a Go sidecar, as Google Messages does in [#174](https://github.com/runelink-org/runelink/issues/174), so the two could share one. Reusing mautrix's whole bridge framework isn't worth it, because its interface is built from Matrix rooms and events.
- Keep signal-cli behind a small internal interface, so that replacing it doesn't touch the rest of the adapter.
- **Its HTTP daemon has no password.** Any user or program on the same machine can read and send as the person, so the adapter needs a machine that only they use *(proposed for self-run)*. Hosting for others would need it isolated.

### Licenses

These are points to check, not legal advice.

- `runelink-core` is GPL-3.0. Section 13 of the GPL allows combining it with AGPL-3.0 code. AGPL section 13 then applies to the combination, so people who use the adapter over a network must be offered its source. A public fork would satisfy that.
- A separate signal-cli process probably keeps the adapter itself GPL-3.0 *(inferred)*. signal-cli includes AGPL-3.0 libsignal, so check what running it as a hosted service requires.
- mautrix-signal's license exceptions, such as Beeper's, don't cover libsignal, which needs a separate exception from Signal. A closed adapter is therefore not realistic.
- "Signal" is a trademark, so check the adapter's public name.

## Linked device behavior

- **Linking:** the adapter shows a QR code, and the person scans it from **Settings > Linked devices** on their phone. The code is only valid briefly.
- **Limit:** five linked devices per account, and the adapter uses one.
- **History:** the phone can send all chats and the last 45 days of media, but only while linking. Getting history later means linking again.
- **Offline adapter:** Signal holds undelivered messages for up to 45 days, and unlinks a device that has been inactive for 45 days.
- **Idle phone:** Signal asks people to open the phone app at least every 30 days. Its server code has a job that unlinks all linked devices once the phone has been idle for 90 days by default, and another that removes accounts idle for 120 days. The settings used in production aren't public. An adapter that stays online doesn't replace using the phone.
- **After unlinking:** the adapter can't send or receive, and only the phone can link it again. It should keep its data, mark itself disconnected, refuse sends with a clear error, and tell the person. Messages from the gap don't arrive unless history is imported.
- Repeated linking attempts may be rate limited, according to one user's report.

## Mapping

### Users

- Signal identifies an account by its ACI, a stable UUID. The user's name is the ACI's 32 hex digits, which exactly fits the 32-character limit on usernames.
- Phone numbers, Signal usernames, and profile names can change and are private, so they never go in a `UserRef`. Accounts can now exist without a phone number.
- A contact known only by phone number may have just a PNI, a separate ID for the number. Leave these out at first. One-to-one DMs can't change users, so a contact whose ACI is learned later would need a new DM channel.
- The adapter also has a `signal` service user, which sends the person status messages such as being unlinked.

### Conversations

| Signal | Runelink |
| --- | --- |
| One-to-one chat | One-to-one DM between the person's real user and the contact's adapter user |
| Group | Group DM, with the person's real user in place of their own Signal account |
| Note to Self | One-to-one DM with an adapter user for the person's own ACI, since a one-to-one DM needs two different users |

**The one-to-one rule is satisfied.** `check_one_to_one_host` requires the owning host to be the home host of one of the two users, and the contact's home host is the adapter. Home hosts accept these DM channels today without asking the user ([#79](https://github.com/runelink-org/runelink/issues/79) tracks consent for servers).

### The person and their agents

- The adapter's config names the one `UserRef` it serves. Linking happens in the adapter's terminal, so whoever controls the machine makes the connection between the two accounts.
- Messages the person sends from their phone are stored with their real user as the author. The adapter owns the DM channel, and home hosts accept its messages without checking the author.
- Agents are separate Runelink users, but Signal sees only one account. A one-to-one DM can't take a third member, so an agent can't simply be added. Either Runelink gains a way to act for another user with limited access, or shared conversations become groups. The first also suits the email ([#173](https://github.com/runelink-org/runelink/issues/173)) and phone adapters.

### Groups

- Signal's admin and member roles map directly to `DmChannelRole`.
- Runelink lets any member add people and only admins change the title. Signal lets each group choose. The adapter should send the change to Signal, let Signal decide, and store the result.
- Leaving a group in Runelink also removes the adapter's copy. Leaving it on the phone keeps the copy, but nothing can be sent *(proposed)*.
- Pending invites, join requests, group links, bans, and announcement-only groups have no Runelink equivalent. Handle them on the phone. Sending to an announcement-only group fails with Signal's error.
- Group DMs allow 1,024 members by default, which should fit Signal's limit *(the limit itself wasn't confirmed)*.

A one-to-one DM channel appears with its first message, whoever sends it, and groups appear right after linking *(proposed)*.

## Messages

| Signal | Runelink today | First version |
| --- | --- | --- |
| Text | Yes | Yes |
| Edits | Yes, with no time limit | Yes. Refuse edits that Signal would, which its help pages put at 10 edits within 24 hours |
| Delete for everyone | Yes | Yes, within Signal's 24 hours. Admin deletes are applied when received |
| Quotes | Replies within one channel | Yes. Quote as text when the original isn't stored |
| Formatting and mentions | Plain text | Plain text, with mentions as names |
| Disappearing messages | No timers, but deleting clears the text | Yes. Delete when the timer ends, counted from arrival |
| Attachments, voice notes | Yes ([#9](https://github.com/runelink-org/runelink/issues/9)) | Both ways, up to 100 MiB for a message from here. signal-cli downloads everything before the adapter can check limits |
| Stickers | No | A placeholder, such as "Sticker, open Signal to view" |
| View-once media | No | A placeholder. signal-cli downloads it, and the adapter deletes that right away |
| Reactions | Yes ([#43](https://github.com/runelink-org/runelink/issues/43)) | Both ways, with one for each person and message, as in Signal |
| Read state from the phone | Works over the existing protocol | Second phase |
| Delivery and read receipts from others | No | Dropped |
| Typing | Yes | Second phase |
| Calls | Not yet ([#23](https://github.com/runelink-org/runelink/issues/23)) | Dropped, including missed call notices |
| Polls, pins, stories, payments | No | Dropped |

- **Sending** *(proposed)*: the adapter stores the message and an outbox entry together, answers right away, and sends in the background, one at a time. This replaces the earlier idea of sending before storing, which would have made clients wait for Signal and lost messages while signal-cli restarts.
    - The client's idempotency key stops a retry from storing, and so sending, a message twice.
    - An entry is marked before it is handed to signal-cli. If the adapter or signal-cli stops before the answer, nobody can know whether Signal got the message, so it isn't sent again.
    - A failed or uncertain send is told as a reply from the `signal` user in the same DM channel, with the reason. Runelink has no delivery state for messages, and that would be nicer (core item 11).
    - A message waits while signal-cli is down, but only for an hour, since it may no longer be what the person wants to say. Edits and deletions wait for a day, after which Signal ignores them. The person is then told, and deleting a message before it is sent cancels it.
- **Receiving:** Signal identifies a message by author and timestamp. The adapter stores that pair with the message, in the same transaction, for every version of it. That makes replays harmless, and edits, deletes, and quotes find their message. A message that is deleted before it arrives is remembered too.
- **Disappearing messages** count from arrival because the adapter can't reliably tell when something was read. A short timer can therefore end before the person sees the message in Runelink, but the phone still has it.
- **Changed safety numbers:** signal-cli blocks sending to a contact whose key changed until it is trusted. It isn't trusted automatically *(proposed)*, as the contact may be someone else now. The `signal` user tells the person in the chat with that contact, and sending and receiving go on once they reply `trust` or their phone confirms the new key.

## Storage and backup

- PostgreSQL holds the conversations and the mapping to Signal IDs. signal-cli's data directory holds the account's keys. Anyone who copies that directory can read new messages and send as the person.
- The phone keeps its own copy, so losing the adapter loses only Runelink's copy. A new link can bring history back only with a library that supports it.
- **Back up the database, encrypted.** Backups also keep messages that later disappear, so keep them only for a short time.
- **Don't restore signal-cli's directory from an old backup.** Its encryption sessions would be out of date *(inferred)*. Link again instead. ACIs, group IDs, and message timestamps don't change, so existing DM channels still match.

## Trust

- **What a hosted adapter would see:** all messages, contacts, and group members, plus keys that let it send as the person. The home host sees messages in transit but doesn't store them today. A content cache ([#26](https://github.com/runelink-org/runelink/issues/26)) would change that.
- **How to explain it when linking:** "Signal's encryption ends at this adapter. The adapter and your Runelink home host can read your Signal messages, including what other people send you. They won't know you're using this."
- **Terms:** Signal's terms don't name third-party clients. They forbid using the service in "unauthorized manners", "auto-messaging", and charging for the service, and let Signal suspend access for any reason. Check these before hosting it for anyone, especially for money.
- **Agents:** in November 2026 Signal said it is blocking AI agents built into operating systems from reading Signal chats, because they undermine everyone's privacy in a conversation. That isn't about bridges, but agent access is the part Signal is most likely to object to.
- **Account risk:** I found reports of rate limits, but none of bans for using a linked third-party client. That is weak evidence. Avoid bulk sending, messages to strangers, and repeated linking.

**Both options may make sense later, but start with self-run.** A hosted version needs one isolated host and database per person. Cluster mode already runs several hosts in one process, but only from a config file read at startup.

## What the adapter needs from core

The first five items were thought to be needed for the first version. The experimental adapter shows which of them it could do without:

- **Item 1** is proposed to core as [runelink#294](https://github.com/runelink-org/runelink/pull/294), and so is refusing unknown settings in the config as [runelink#295](https://github.com/runelink-org/runelink/pull/295), since a misspelled setting would leave the host open.
- **Item 2** wasn't needed. An outbox that is written along with the change takes its place, with small additions to `ops` for starting chats and, optionally, changing groups.
- **Item 3** is a change that doesn't mention Signal, but stays in the fork for now.
- **Item 4** is in core by now.
- **Item 5** is half done. The adapter refuses DM channels that a home host owns, so messages there can't get lost, and chats have to be started on the adapter's own host, which a client can ask for with `target_host`. For clients to do it by themselves, a home host would also have to say who looks up a contact, since the adapter only shows them to the person. That is a possible change to core.
- **Item 6** is done for messages that arrive late, up to the present, in the fork only.
- **Item 7** works from the phone to Runelink. The other direction needs core.

| Need | Today | Change |
| --- | --- | --- |
| **1. Limit who can use a host** | `ops::users::get_all` and `get_by_ref` are public over HTTP and federation. `ops::dm_channels::auth::federated::create` accepts any peer's user, and `auth_service::signup` lets anyone make a local account. | A host setting for who may sign up, list or look up users, and create DMs. Related to [#44](https://github.com/runelink-org/runelink/issues/44). |
| **2. Hooks before changes** | API and WebSocket handlers call functions in `ops::messages` and `ops::dm_channels` directly. Actors must not wait on the network. | Hooks in the fork that run in `ops` before the actor and can refuse or complete a create, edit, delete, or membership change. |
| **3. Exact group mirroring** | `DmChannelOp::DeleteMember` promotes someone when the last admin leaves, and `check_upsert` refuses to demote the only admin. | An operation, allowed only for the host itself, that sets a group's members and roles exactly. |
| **4. Display names** | `User` has only a name and host. | [#20](https://github.com/runelink-org/runelink/issues/20). Without it, contacts show as 32 hex digits. |
| **5. Refuse DMs owned elsewhere** | Clients create DMs on the person's home host, and `ops::dm_channels::cache` accepts every one. Messages to a Signal contact there would silently never reach Signal. | Let a host refuse, and have the home host create the DM on the contact's host instead. This also affects [#169](https://github.com/runelink-org/runelink/issues/169). |
| **6. Original message times** | The channel actor's `Clock` assigns every time, so late messages get their arrival time and history can't be imported. | Let the host itself supply `created_at`, including times before existing messages. Until then, keep Signal's time in metadata. Shared with imports ([#10](https://github.com/runelink-org/runelink/issues/10)). |
| **7. Read state both ways** | `ReadPositionsSeeded` already lets the channel's host move a position forward, though it is meant for joining. In the other direction, the host only gets `ReadPositionsLocate`, which is also sent after sending a message. | Document the first for general use, and add an update that tells the channel's host when its user reads. The email adapter needs the same. |
| **8. Acting for a user** | A request acts only as its own user. | Limited access for agents to act for a person. |
| **9. Describing a host** | Capabilities apply to a whole connection, and nothing says a host is an adapter. | A host description that clients can show, such as "Signal, not end-to-end encrypted here", and which actions a channel supports. |
| **10. Private hosts** | Home hosts fetch the adapter's keys from its public address, and public hosts refuse private ones (`PeerPolicy`). | [#145](https://github.com/runelink-org/runelink/issues/145), so that a home machine doesn't need a public HTTPS address. |
| **11. Delivery state** | A message has no state after it is stored. | A way for the channel's host to say that a message is waiting, failed, or uncertain. Every adapter needs this. |

- **Attachments:** everyone's uploads to a DM channel are stored on its owning host. When that isn't the adapter, it must read the files from that host. It can probably ask on behalf of the contact, who is also a participant *(inferred)*. Group DMs work the same way.
- **Smaller gaps:** contacts always look offline, since Signal has no presence and nothing means "unknown". Updates to a home host that is down are dropped ([#88](https://github.com/runelink-org/runelink/issues/88)), though clients can still fetch the messages.
- The full composable data layer ([#32](https://github.com/runelink-org/runelink/issues/32)) **isn't needed.** Signal can't be queried for old messages, so the adapter needs its own database anyway.

## Phases

The experimental adapter covers phases 2 and 3, apart from telling the phone what was read in Runelink. The live test in phase 1 still has to happen, and could change any of it.

1. **Live test:** signal-cli only, with no Runelink code. See the steps below.
2. **First useful version:** one person, self-run, linked from the terminal. Text both ways in existing one-to-one and group chats, with edits, deletes, replies, disappearing messages, and placeholders for everything else. The group roster is read-only. Needs core items 1 to 5.
3. **Everyday use:** read state, typing, starting conversations, changing groups, attachments, and reactions.
4. **Later, each decided separately:** history import, agent access, hosting for others, and calls.

## Open questions

The experimental adapter doesn't settle any of these. It was built for the simplest answers: a self-run host for one person, a warning about the home host in its setup guide, no history, and nothing special for agents, which can read and send if they use the person's account.

1. Is it acceptable that `runelink.chat` can read the Signal messages of anyone who uses it as their home host, given the warning above?
2. Should agents get access to Signal at all? If so, is reading plus approved sending enough, and is acting for a user the right general design?
3. Is a first version without history acceptable? If history is essential, start with `signalmeow` and move core item 6 into the first version.
4. Will Google Messages (#174) be built with a Go sidecar? If it comes first, `signalmeow` becomes the better choice here too.
5. Where does it run: a cloud host, or a home machine, which needs core item 10 or a public address?
6. Is a reply from the `signal` user the right way to show a failed send until core has delivery state, or should that come first?
7. Should a changed safety number be trusted automatically?

## First live test

This needs a phone with Signal. Use a real account only if there is no spare one. [The adapter's setup guide](https://github.com/runelink-org/runelink-signal/pull/12) has the steps for testing it as a whole, and [its simulator's README](https://github.com/runelink-org/runelink-signal/pull/4) lists every assumption about signal-cli to check along the way. To test signal-cli alone first:

1. Check that the account has fewer than five linked devices.
2. Install the current signal-cli on the machine that would run the adapter, with its data directory readable only by that user.
3. Run `signal-cli link -n "Runelink test"`, turn the printed link into a QR code locally, and scan it from the phone. Note whether the phone offers to transfer history.
4. Start the daemon with `--http` on localhost only. Check that contacts and groups arrive with names, ACIs, and roles.
5. With one willing contact and a small test group, exchange text, an edit, a delete, a reply, a photo, and a disappearing message. Also send from the phone and read a message there, and record the JSON for each.
6. Stop the client that reads events, receive messages, and reconnect with the last event ID. Then repeat while stopping signal-cli itself.
7. Measure memory use and how long a group send takes. Federation requests time out after 30 seconds, which matters for group changes, since those wait for Signal.
8. Remove the device from the phone. Record what signal-cli reports, then delete its data directory.

## Sources

**Signal**

- [Terms and privacy policy](https://signal.org/legal/)
- [Linked devices](https://support.signal.org/hc/en-us/articles/360007320551-Linked-Devices), edited 2026-12-14
- [How history transfer works](https://signal.org/blog/a-synchronized-start-for-linked-devices/), January 2025
- [More linked devices](https://signal.org/blog/linked-devices-and-android-tablets/), August 2026
- [Signal on AI agents](https://signal.org/blog/protecting-your-privacy/), November 2026
- [Signal-Server](https://github.com/signalapp/Signal-Server/tree/6bfe101c7d9548995cde436e4c689a349d477f7b/service/src/main/java/org/whispersystems/textsecuregcm): `AccountsManager.java`, `Device.java`, `UnlinkDevicesWithIdlePrimaryCommand.java`, and `RemoveExpiredAccountsCommand.java`
- [Edit message](https://support.signal.org/hc/en-us/articles/6255134251546-Edit-Message) and [Delete for everyone](https://support.signal.org/hc/en-us/articles/360050426432-Delete-for-everyone), read only through search results, so confirm the limits

**Libraries**

- signal-cli: [README](https://github.com/AsamK/signal-cli), [JSON-RPC](https://github.com/AsamK/signal-cli/blob/master/man/signal-cli-jsonrpc.5.adoc), [changelog](https://github.com/AsamK/signal-cli/blob/master/CHANGELOG.md), and the source at `eeb81bf` for delivery (`ReceiveHelper.java`, `SseEventBuffer.java`)
- [presage](https://github.com/whisperfish/presage) at `ce0802f`, and [libsignal-service-rs](https://github.com/whisperfish/libsignal-service-rs) at `e4b545d`
- mautrix-signal at `1787a9f`: [roadmap](https://github.com/mautrix/signal/blob/main/ROADMAP.md), [changelog](https://github.com/mautrix/signal/blob/main/CHANGELOG.md), [license exceptions](https://github.com/mautrix/signal/blob/main/LICENSE.exceptions), and [authentication](https://docs.mau.fi/bridges/go/signal/authentication.html)
- [libsignal](https://github.com/signalapp/libsignal)

**Reports from users**

- [signal-cli rate limits](https://github.com/AsamK/signal-cli/issues/2071) and [a linking failure](https://github.com/butler54/minilab/issues/10), both seen only in search results
- [Numberless accounts](https://itsfoss.com/news/signal-numberless-registration/), also from search results. The signal-cli and mautrix-signal changelogs confirm they can be linked.
