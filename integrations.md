# Integrations

Integrations connect Runelink to external systems. Some are bots on a normal host, and others are adapter hosts, which are hosts of their own.

This compares what the planned [email](email-adapter.md), [Signal](signal-adapter.md), and [T3 Code](t3-code-adapter.md) integrations need from Runelink, so that work they share is designed once. Details, code paths, and sources are in each plan. Shared terminology is defined in [Runelink architecture](architecture.md).

Email will be a bot. The rest are proposals, not confirmed decisions.

## Bots or adapter hosts

These were all called adapters at first, but many only need automations that a bot with server admin privileges can do, without a host of their own. Email was built as an adapter host first, and will be [rebuilt as a bot](email-adapter.md#bot-or-adapter-host). Others may have to be adapter hosts, and Signal is probably one of those.

A possible test is whether people outside Runelink need to be real users in it, mainly so that they can be in DMs:

| Integration | Likely type | Why |
| --- | --- | --- |
| Canvas ([#266](https://github.com/runelink-org/runelink/issues/266)) | Bot | It mostly posts updates to a server |
| T3 Code ([#198](https://github.com/runelink-org/runelink/issues/198)) | Bot | [Its plan](t3-code-adapter.md) already starts with a bridge that signs in as a bot |
| Email ([#173](https://github.com/runelink-org/runelink/issues/173)) | Bot (decided) | A mailbox maps to a forum, not DMs. See [the reasons](email-adapter.md#bot-or-adapter-host) |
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

Secrets such as passwords are kept by the bot itself, since the host's operator and anyone with access to the channel could read them.

### What bots would need

Bots are only a use of regular users, not a separate kind of user. Anything core adds for them should be something that any user with permission can do.

- **Privileges:** server admin is probably enough. Host admin would expose the whole host if the bot's credentials leaked, so use it only where something requires it.
- **Profiles and times of messages:** a bot is the author of everything it posts, at the time it posts it. [Message profiles and displayed times](profiles.md#message-profiles) ([#267](https://github.com/runelink-org/runelink/issues/267)) let it show where content came from. This comes first, since email and Canvas both need it.
- **Signing in again after a reconnect,** in `runelink-client`. An API token never needs refreshing, so the client can do this on its own.
- **Catching up:** a bot must find what it missed while offline. It can refetch what it works with, and [#88](https://github.com/runelink-org/runelink/issues/88) would make that cheaper.
- **Scoped subscriptions** ([#48](https://github.com/runelink-org/runelink/issues/48)) can wait until a bot is in large, busy servers. A connection already only gets updates for the servers and DMs its user is in, and only the kinds it negotiated. Limiting what a bot may see is what roles ([#31](https://github.com/runelink-org/runelink/issues/31)) are for.

Code that bots could share, such as for commands, settings documents, and refetching, starts inside the email bot. It moves into a crate once a second bot shows what is common.

## Recommendations

- **Start with email, as a bot,** after message profiles. Much of its code already exists.
- **Build T3 Code as a bridge.** It signs in to an existing host as a bot user and talks through DMs, so its first version needs no changes to core and no adapter host.
- **Make hosts private before Signal.** Servers already can be. A Signal host also needs limits on who can use it.
- **Build adapter hosts as forks of `runelink-server`**, following the [direction in the architecture](architecture.md#direction). Core doesn't provide extension points for them.
- **Don't build the composable data layer ([#32](https://github.com/runelink-org/runelink/issues/32)) for these.** None of them needs it. Signal works best with the normal database as a synced copy.

## Shared needs

| Need | Email bot | Signal | T3 Code bridge |
| --- | --- | --- | --- |
| Private servers ([#36](https://github.com/runelink-org/runelink/issues/36), done) | First version | No, it uses only DMs | Before using server channels |
| Message profiles and displayed times ([#267](https://github.com/runelink-org/runelink/issues/267)) | First version | No, its contacts are users | No |
| Signing in again after a reconnect | First version | No | First version |
| Limits on signup, listing users, and creating DMs (related to [#44](https://github.com/runelink-org/runelink/issues/44)) | No | First version | No |
| Acting on changes before they are stored, in the fork | No | First version | No |
| Message times set by the host | No | For history | No |
| Display names ([#20](https://github.com/runelink-org/runelink/issues/20), done) | No | First version | Later |
| Read state sent to the channel's host | Shared inboxes | Marking as read in Signal | No |
| Attachments ([#9](https://github.com/runelink-org/runelink/issues/9)) | Later | Later | Later |
| Send permission ([#31](https://github.com/runelink-org/runelink/issues/31)) | Later | No | For collaborators |
| Private networks ([#145](https://github.com/runelink-org/runelink/issues/145)) | No | To run at home | No |

## Changes in a fork

An adapter host such as Signal needs two things, which its fork adds to its own copy of the server:

1. **A step in the actors, inside the transaction.** It can refuse a change, or store work to do along with it.
2. **Background tasks and migrations** of the adapter's own.

Signal's plan wants to finish a change with Signal first, before the actor runs. The email fork instead recorded an outgoing message in the same transaction and sent it afterwards. That suits Signal too: actors must not wait on the network, and a stored outbox survives a crash. The cost is that a failed send shows up after the message appears, so messages need a visible delivery status.

## Order

1. Message profiles and displayed times (#267).
2. Email bot, reading only at first.
3. T3 Code bridge, in DMs. It doesn't depend on the others, so it can move.
4. Limits on who can use a host, then Signal.

## Open questions

- Which of the others should be bots instead of adapter hosts? See [above](#bots-or-adapter-hosts).
- Which of them store data that doesn't fit in channels, documents, and metadata? See [Storage](#storage).
- Is a failed send after the message appears acceptable for Signal?
- Should read state that an owning host shares between users be part of core? Email needs it for people and agents working from one inbox.
