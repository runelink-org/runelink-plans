# Adapters

This compares what the planned [email](email-adapter.md), [Signal](signal-adapter.md), and [T3 Code](t3-code-adapter.md) adapters need from Runelink, so that work they share is designed once. Details, code paths, and sources are in each plan. Shared terminology is defined in [Runelink architecture](architecture.md).

Nothing here is a confirmed decision yet.

## Recommendations

- **Start with T3 Code, as a bridge.** It signs in to an existing host as a bot user and talks through DMs, so its first version needs no changes to core and no adapter host.
- **Then make hosts and servers private.** Email and Signal can't safely hold real data until this exists.
- **Shape extension points ([#89](https://github.com/runelink-org/runelink/issues/89)) around email and Signal**, which need nearly the same thing.
- **Don't build the composable data layer ([#32](https://github.com/runelink-org/runelink/issues/32)) for these.** None of them needs it. Email and Signal both work best with the normal database as a synced copy.

## Shared needs

| Need | Email | Signal | T3 Code bridge |
| --- | --- | --- | --- |
| Private servers ([#36](https://github.com/runelink-org/runelink/issues/36)) | First version | No, it uses only DMs | Before using server channels |
| Limits on signup, listing users, and creating DMs (related to [#44](https://github.com/runelink-org/runelink/issues/44)) | First version | First version | No |
| Extension points ([#89](https://github.com/runelink-org/runelink/issues/89)) | First version | First version | No |
| Message times set by the host | First version | For history | No |
| Display names ([#20](https://github.com/runelink-org/runelink/issues/20)) | Soon after | First version | Later |
| Read state sent to the channel's host | Shared inboxes | Marking as read in Signal | No |
| Attachments ([#9](https://github.com/runelink-org/runelink/issues/9)) | Later | Later | Later |
| Send permission ([#31](https://github.com/runelink-org/runelink/issues/31)) | Later | No | For collaborators |
| Private networks ([#145](https://github.com/runelink-org/runelink/issues/145)) | To run at home | To run at home | No |

## Extension points

Both adapter hosts need the same three things:

1. **A library.** `runelink-server` is only a binary today. Splitting it into a library and a small binary lets an adapter be a crate that depends on core, rather than a fork that keeps merging it.
2. **A hook in the actors, inside the transaction.** It can refuse a change, or store work to do along with it.
3. **Background tasks and migrations** of the adapter's own.

The two plans differ on where the hook goes. Email records an outgoing message in the same transaction and sends it afterwards. Signal wants to finish the change with Signal first, before the actor runs. One hook in the transaction can serve both: actors must not wait on the network, and a stored outbox survives a crash. The cost is that a failed send shows up after the message appears, so messages need a visible delivery status.

## Order

1. T3 Code bridge, in DMs.
2. Display names (#20), private servers (#36), and limits on who can use a host.
3. The library split and hook (#89), with message times set by the host.
4. Email, reading only at first.
5. Signal.

## Open questions

- Should adapters depend on a `runelink-server` library, or stay forks?
- Is a failed send after the message appears acceptable, in exchange for a single hook?
- Should read state that an owning host shares between users be part of core? Email needs it for people and agents working from one inbox.
