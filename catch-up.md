# Catch-up after disconnects

This plan is a proposed design for [#88](https://github.com/runelink-org/runelink/issues/88), waiting for approval. It covers how clients, peer hosts, and the [agent harness](ai-agent-harness.md) recover durable changes they missed. Presence and typing are out of scope. Shared terminology is defined in [Runelink architecture](architecture.md).

## Recommendation

Use the message rows themselves as the record of changes, and build no buffer.

Each text channel's actor already gives every message change its own `updated_at`, strictly later than any before it in that channel, even if the clock steps back. Deleted messages stay as rows without text. The index on `(text_channel_id, updated_at)` already exists. So `updated_at` is already a version, and "everything after my position" is an index scan.

- **One new request**, `messages_get_changes`, returns the messages in a list of text channels that changed after given positions.
- **One new field**, `previous_updated_at`, on every message update lets a client notice a gap by itself.
- **One new update**, `updates_missed`, has a home host tell its clients that a peer's updates may have been lost, so that quiet channels catch up too.
- **Everything else is refetched** after a disconnect, as today: servers, channels, memberships, threads, DM channels, and read positions. These are small lists. They get no versions at first.
- **Peer hosts cache no messages**, only their users' memberships and the servers and DM channels those are in. After a reconnect, the owning host sends those again.

This adds no statements to any write, no tables, no columns, and no migration. It also answers the issue's two open questions:

- **Resets:** versions never reset, since they are times stored with the messages. After restoring a backup, new changes still get later times than any position a client holds, as long as the clock is right.
- **Restarts:** nothing is lost when the owning host restarts, and nothing expires. A position from a month ago works as well as one from a second ago.

### What it gives up

- **In-between states.** A message edited three times is returned once, as it is now. One sent and deleted while away is returned only as deleted. This is a way to become current, not an event log.
- **Changes that don't move `updated_at`.** When a user is deleted, their name is cleared from their messages without changing the version, so a client that missed it shows the old author until it reloads the channel. Starting or deleting a thread also leaves its starter message's version alone, but the refetched threads cover active ones.
- **A smaller reconnect for structure.** Each reconnect still fetches a few lists for each server. See [Versions for servers and DM channels](#versions-for-servers-and-dm-channels) for what to add if that turns out to matter.

### Two findings

- **The demo client has this bug today.** After a reconnect it refetches its lists, but not the messages of channels it already loaded: `fetchLatestMessages` returns early once a channel has a window. Messages missed in those channels stay missing until the page reloads or the reader jumps. This comes from reading the code, not from reproducing it.
- **The harness can already recover every new message after a crash**, with read positions (#87) and paging messages `after` one. It needs #88 for edits and deletions, and for cheap short reconnects. #88 may not need to block the harness.

## Protocol

### Positions

A position is the `updated_at` of the latest change a client has applied in a text channel. It means "everything up to here is reflected in what I have loaded".

- It starts as the greatest `updated_at` in the newest page of messages. If the page is empty, there is no position, which stands for the start of the channel.
- It belongs with the cache it describes. If the cache is lost, so is the position, and the client loads the channel again.
- Clients keep the timestamp string as received, since JavaScript dates drop its microseconds.
- Read positions stay separate. They say what was read or handled, and edits don't affect them.

### Noticing a gap

`message_upserted` gains the version of the change before it in the channel, or `null` for the first:

```json
{
  "type": "message_upserted",
  "data": {
    "message": { "id": "0b1c…", "text_channel_id": "7f3a…", "body": "hi", "updated_at": "2026-12-24T09:00:13.000201Z" },
    "previous_updated_at": "2026-12-24T09:00:12.481220Z"
  }
}
```

The client merges the message either way. Then:

- If `previous_updated_at` is at or before its position, it missed nothing. The position moves to the later of the two.
- Otherwise there is a gap. The position stays, and the client asks for the changes after it. It runs one request per channel at a time, and another afterwards if an update newer than its position is left over.

Only these updates and `messages_get_changes` replies move a position. Other replies, such as to sending a message, never do.

This check works end to end. It doesn't matter whether the update was lost between the owning host and the home host, between two federation connections, or in a failed lookup on the home host. A wrong guess costs one small request.

### Asking for changes

Clients send this for every loaded text channel after reconnecting, one request per host, and for one channel after a gap:

```json
{
  "type": "messages_get_changes",
  "data": {
    "target_host": "example.com",
    "text_channels": [
      { "text_channel_id": "7f3a…", "since": "2026-12-24T09:00:12.481220Z" },
      { "text_channel_id": "91de…", "since": "2026-12-23T18:22:40.000917Z" },
      { "text_channel_id": "c04b…", "since": "2026-12-20T07:10:02.110034Z" }
    ],
    "limit": 50
  }
}
```

```json
{
  "type": "messages_get_changes",
  "data": {
    "changed": [
      {
        "text_channel_id": "7f3a…",
        "messages": [
          { "id": "0b1c…", "body": "hi", "updated_at": "2026-12-24T09:00:13.000201Z" },
          { "id": "55aa…", "body": null, "deleted_at": "2026-12-24T09:00:20.700100Z", "updated_at": "2026-12-24T09:00:20.700100Z" }
        ],
        "has_more": false
      }
    ],
    "unavailable": ["c04b…"]
  }
}
```

- `messages` are whole messages in order of change, oldest first. The position moves to the last one's `updated_at`.
- Channels without changes, such as `91de…`, are left out.
- `unavailable` lists channels that no longer exist or that the user can't read, without saying which. The client drops them.
- `limit` applies to each channel, with the same default (50) and maximum (100) as message pages. A request may ask for at most 1,000 messages in total, counted as channels times `limit`, and is refused above that, so a client with many channels sends several.

### When it is too much

The host never refuses an old position. If `has_more` is true, the client chooses:

- An interactive client drops the channel's messages and loads the newest page when it is next shown.
- The harness asks again from the last message's `updated_at` until nothing is left.

### Deletions, edits, and access

| Change while away | How the client learns of it |
| --- | --- |
| Message sent, edited, or deleted | `messages_get_changes`. Deleted messages are rows without text. |
| Channel, thread, server, or DM channel deleted | Missing from the refetched lists, and `unavailable` |
| Removed from a server or DM channel | The same. Access is checked when the request arrives, so nothing sent since is returned. |
| Removed, then added again | Changes since the position, all of which a member can page through anyway |
| Added to a server or DM channel | In the refetched lists, with no position yet |
| Read elsewhere | `read_positions_get_all`, already one request |

Read marks and forums (#195, #196) fit as they are. Marks arrive with the read position summaries. Each post is a thread with its own text channel, so its messages catch up like any other, and paged thread lists reload their first page on reconnecting, as that branch does.

### On the owning host

- **Reads:** one statement handles a whole request, including the membership check, as read position summaries do. I tried its shape on a scratch database with 200,000 messages: 20 channels took 20 index searches and about 1 ms locally.
- **Writes:** no extra statements, so the message fast path (#116) stays at one and batching (#117) still works, since the actor assigns each time itself. It already remembers the channel's latest time. It must remember the latest one *stored*, and forget it after any database error, so that the next write reads it again.
- **A commit with an unknown result:** if the connection drops during a commit, the message may be stored though nobody was told. Reading the latest time again makes the next update name it as the previous one, so clients find the gap.
- **Forums** are written by both the server actor and the channel actor. The server's lock already keeps them apart and that branch already reads the latest time each time, so both can fill in `previous_updated_at`.
- **Old messages:** ones from before the channel actors may share an `updated_at`, so a page must not end between two that do.
- **Edits that change nothing** should stop sending updates, as repeated deletions already do.

## Federation

The home host stores nothing new for messages and keeps no position for its clients. It passes `messages_get_changes` to the owning host, which checks the user's membership, and passes `previous_updated_at` along with each update.

A client can stay connected to its home host while that host loses its connection to a peer. The gap check catches this at the next message, but a quiet channel would stay behind. So after a connection to a peer opens, or one closes while another stays open, the home host tells its users who are in a server or DM channel there:

```json
{ "type": "updates_missed", "data": { "host": "example.com" } }
```

Clients then do what they do after a reconnect, for that host only. Presence already reconnects to peers that online users need, so this follows soon after an outage. If the host can't be reached, clients keep their positions and wait for the next `updates_missed`.

| | Owning host | Home host | Client |
| --- | --- | --- | --- |
| Messages | Rows, which are the record | Nothing | Loaded messages and a position per text channel |
| Servers, DM channels, memberships | Rows | Its own users' memberships and what they are in | Loaded lists |
| Read positions | Nothing | Its users' positions | Loaded summaries |

### Peers' caches

Removals are already covered: each connection between hosts starts with `server_members_listed` and `dm_members_listed`, the receiving host's users in the sender's servers and DM channels, and the receiver forgets cached memberships that aren't in them. What follows would also add missing memberships and refresh stale ones.

After a reconnect, the home host sends the owning host the memberships it has cached there. The owning host runs each server and DM channel through its actor, which writes nothing and sends that peer the usual updates: `membership_upserted` for each of the peer's members, and `membership_deleted`, `server_deleted`, or their DM equivalents for cached entries that are gone.

Because the actor sends them, they are in order with live changes, and the peer applies them with the code it already has. The cost is about one query for each shared server or DM channel per reconnect. This covers the main case of #47. Removing records of deleted users stays with #55.

If home hosts cache messages later (#26), they would keep a position for each cached channel and use the same two message pieces as clients.

## How the harness uses it

The harness keeps no position of its own on disk. Its read positions, stored by its host, say what it has handled.

1. **Running.** It receives message M in a tool channel, starts or continues an execution, and persists that with an idempotency key derived from M's ID. Only then does it move its read position to M, or mark M if it finished out of order.
2. **Short disconnect.** It reconnects, authenticates, and refetches its lists. It sends `messages_get_changes` with the positions it holds in memory, paging until nothing is left. It sorts new messages by `created_at` before handling them, since changes come in order of change.
3. **Crash**, say after starting M's execution but before moving the read position. Everything in memory is gone.
4. **Restart.** It authenticates first, so that updates start arriving, and holds them. Then `read_positions_get_all` gives the read message and the latest message of every text channel it is in. Where they differ, it pages with `messages_get_by_text_channel` and `after`. It compares the two messages rather than using the unread count, which leaves out some messages, and skips those with read marks. Threads have read positions only once joined, so it joins the ones it handles.
5. **M comes back.** Repeating its write with the same key fails with the original message, so the harness knows M was already started, and resumes instead. It then moves the read position and handles the held updates, skipping messages it has seen by ID.
6. **Contexts are rebuilt** by loading channels as executions need them, which includes any edits and gives fresh positions.

A read position can't show that an already handled message was edited. That matters only for things derived from messages and kept on disk, such as a vector index. Such an index stores a position for each text channel with it, and asks for changes from there however long it was down. A buffer couldn't promise that. To build the index, it pages through the history newest first and starts from the first page's position, so edits made meanwhile are returned.

## Steps

Sizes are rough changed lines, including tests.

1. **Core, about 500:** `messages_get_changes` for clients and federation, `previous_updated_at` in the channel and server actors, a new `messages.events` version, and the Rust client. This is all the harness needs, since its host is co-located.
2. **JavaScript SDK and demo client, about 300:** the new types, a position for each loaded text channel, and catching up after reconnects and gaps. Fixes the bug above.
3. **`updates_missed`, about 150:** core and the demo client.
4. **Resending memberships to peers, about 400:** core only, for #47.
5. **Versions for servers and DM channels:** only if reconnects prove slow.

Steps 1 and 2 are the smallest useful set. Step 1 changes the shape of `message_upserted`, so clients and peers must update with it. Following the usual rule for production, it keeps no old version.

### Versions for servers and DM channels

If step 5 is needed, each server and DM channel gets one number that its actor raises whenever it, its channels, its memberships, or its threads change. After a reconnect, clients send the numbers they have and refetch only what differs. One number for all of it means hard deletions need no record of their own.

It costs one more statement for each such change, and none for messages. It has to live outside the `servers` row, where raising it would move `updated_at` and make unrelated edits conflict.

## Open questions

1. **Is "current state, not every step" enough?** I recommend yes. If the harness should see each edit separately, that needs a log, and the harness could instead treat those channels as append-only, as its plan already does.
2. **Can structure stay without versions at first?** I recommend yes, with step 5 waiting for a measurement.
3. **Should #88 still block the harness?** I recommend keeping it, but only for step 1, and moving steps 3 to 5 into their own issues.
4. **Should peers' caches be repaired here or in #47?** I recommend #47, using the design above.
5. **Should the demo client's missing messages be fixed before this?** Reloading loaded channels on reconnect is a small client-only change, but step 2 would replace it. I recommend going straight to step 2 if step 1 is approved soon.

## Rejected alternatives

| Alternative | Extra per message write | After a restart | Why not |
| --- | --- | --- | --- |
| Versioned rows (chosen) | None | Nothing lost, no limit | |
| Buffer in memory, as #88 describes | None | Everyone refetches | Needs a reset prefix and a size, and a harness that is down for long misses the window. |
| Log of updates in Postgres | An insert, which could share the message's statement | Nothing lost until trimmed | See below. |
| Buffer in Redis or Valkey | A network call | Survives | Another service for every self-hoster, and still limited in size. |

- **The log is the strongest alternative.** It would cover every kind of change in one way, including hard deletions and each edit. But it stores every message twice, needs trimming, and still needs a full refetch once trimmed. Deleting a message would have to remove its text from the log too, and replaying would have to filter by access. It is worth revisiting if something needs true history.
- **A counter instead of `updated_at`:** consecutive numbers show gaps without `previous_updated_at`. But it needs a column, an index, and a backfill of every message, only to repeat an order that already exists. It could also repeat numbers after restoring a backup.
- **One position for a whole host:** simpler for clients, but channels commit in parallel, so a change with an earlier time can commit after a later one was seen, and would be missed. Avoiding that means ordering every write on the host.
- **Queues for each client on the home host:** they grow while clients are away, need storage to survive restarts, and still need a fallback.
