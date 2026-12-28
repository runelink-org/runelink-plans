# Integrations

Integrations connect Runelink to external systems. Some are bots on a normal host, and others are adapter hosts, which are hosts of their own.

This compares what the planned [email](email-adapter.md), [Signal](signal-adapter.md), and [T3 Code](t3-code-adapter.md) integrations need from Runelink, so that work they share is designed once. Details, code paths, and sources are in each plan. Shared terminology is defined in [Runelink architecture](architecture.md).

Nothing here is a confirmed decision yet. In particular, which of these should be adapter hosts at all is [being reconsidered](#bots-or-adapter-hosts), and the sections after that one were written before it.

## Bots or adapter hosts

**Open.** These were all called adapters at first, but many may only need automations that a bot with server or host admin privileges can do, without a host of their own. Others may have to be adapter hosts, and Signal is probably one of those. Email may not be, so how it was built is worth rethinking, even though its open pull requests might have to be redone.

A possible test is whether people outside Runelink need to be real users in it, mainly so that they can be in DMs:

| Integration | Likely type | Why |
| --- | --- | --- |
| Canvas ([#266](https://github.com/runelink-org/runelink/issues/266)) | Bot | It mostly posts updates to a server |
| T3 Code ([#198](https://github.com/runelink-org/runelink/issues/198)) | Bot | [Its plan](t3-code-adapter.md) already starts with a bridge that signs in as a bot |
| Email ([#173](https://github.com/runelink-org/runelink/issues/173)) | Bot, or the adapter host that was built | A mailbox maps to a forum, not DMs. See [the comparison](email-adapter.md#bot-or-adapter-host) |
| Signal ([#197](https://github.com/runelink-org/runelink/issues/197)) | Adapter host | A one-to-one DM can only be owned by the home host of one of its two users, and contacts have no other home host |
| Phone number ([#174](https://github.com/runelink-org/runelink/issues/174)) | Probably an adapter host | Texts are DMs too |

### Storage

Needing to store additional data can be another reason for an adapter host, which can add its own tables. Much of it fits in what Runelink already has, though, so a bot often needs no database of its own:

| Data | In a database | In Runelink |
| --- | --- | --- |
| Many records of one kind | A table with rows | A text channel with a JSON message for each |
| A single object, such as settings or sync state | A row or a file | A [document channel](https://github.com/runelink-org/runelink/issues/188) with JSON, up to 256 KiB |
| Details about a message or thread, such as its ID in the other system | A mapping table | The metadata of that message or thread, up to 64 KiB |

These can be in a private server for the bot, or in the server it works in if members may see them. The [agent harness](ai-agent-harness.md) plans to store its state in Runelink too.

An adapter host, or a bot with its own database, fits better if the data needs:

- **Lookups by field.** Messages can't be searched yet ([#183](https://github.com/runelink-org/runelink/issues/183)), so a bot reads the channel when it starts and keeps an index in memory. That suits thousands of records better than millions.
- **Changes to several records at once.** Each message or document is saved on its own. Creating messages together is only planned ([#93](https://github.com/runelink-org/runelink/issues/93)).
- **Constraints,** such as unique values, beyond the idempotency keys of messages.

Secrets such as passwords stay in the bot's config either way, since the host's operator and anyone with access to the channel could read them.

### What bots would need

Bots are only a use of regular users, not a separate kind of user. Anything core adds for them should be something that any user with permission can do.

- **Privileges:** server admin is probably enough. Host admin would expose the whole host if the bot's credentials leaked, so use it only where something requires it.
- **Displayed author and time:** a bot is the author of everything it posts, at the time it posts it. Core could let users with permission set a displayed author and time ([#267](https://github.com/runelink-org/runelink/issues/267)), which email and Canvas could both use. Until then, those go in the message's text or metadata.
- **Catching up:** a bot must find what it missed while offline ([#88](https://github.com/runelink-org/runelink/issues/88)).

Canvas could be a small first test of this before changing email, if schools give students access to its API.

## Recommendations

- **Start with T3 Code, as a bridge.** It signs in to an existing host as a bot user and talks through DMs, so its first version needs no changes to core and no adapter host.
- **Then make hosts private.** Servers already can be. Email and Signal hosts also need limits on who can use them.
- **Build adapter hosts as forks of `runelink-server`**, following the [direction in the architecture](architecture.md#direction). Core doesn't provide extension points for them.
- **Don't build the composable data layer ([#32](https://github.com/runelink-org/runelink/issues/32)) for these.** None of them needs it. Email and Signal both work best with the normal database as a synced copy.

## Shared needs

| Need | Email | Signal | T3 Code bridge |
| --- | --- | --- | --- |
| Private servers ([#36](https://github.com/runelink-org/runelink/issues/36), done) | First version | No, it uses only DMs | Before using server channels |
| Limits on signup, listing users, and creating DMs (related to [#44](https://github.com/runelink-org/runelink/issues/44)) | First version | First version | No |
| Acting on changes before they are stored, in the fork | For sending | First version | No |
| Message times set by the host | First version | For history | No |
| Display names ([#20](https://github.com/runelink-org/runelink/issues/20)) | Soon after | First version | Later |
| Read state sent to the channel's host | Shared inboxes | Marking as read in Signal | No |
| Attachments ([#9](https://github.com/runelink-org/runelink/issues/9)) | Later | Later | Later |
| Send permission ([#31](https://github.com/runelink-org/runelink/issues/31)) | Later | No | For collaborators |
| Private networks ([#145](https://github.com/runelink-org/runelink/issues/145)) | To run at home | To run at home | No |

## Changes in the forks

Both adapter hosts need the same two things, which each fork adds to its own copy of the server:

1. **A step in the actors, inside the transaction.** It can refuse a change, or store work to do along with it.
2. **Background tasks and migrations** of the adapter's own.

The two plans differ on where the first goes. Email records an outgoing message in the same transaction and sends it afterwards. Signal wants to finish the change with Signal first, before the actor runs. The email approach suits both: actors must not wait on the network, and a stored outbox survives a crash. The cost is that a failed send shows up after the message appears, so messages need a visible delivery status.

## Order

1. T3 Code bridge, in DMs.
2. Display names (#20) and limits on who can use a host.
3. Email, reading only at first.
4. Signal.

## Open questions

- Which of these should be bots instead of adapter hosts? See [above](#bots-or-adapter-hosts).
- Which of them store data that doesn't fit in channels, documents, and metadata? See [Storage](#storage).
- Is a failed send after the message appears acceptable, in exchange for using the same approach in both forks?
- Should read state that an owning host shares between users be part of core? Email needs it for people and agents working from one inbox.
