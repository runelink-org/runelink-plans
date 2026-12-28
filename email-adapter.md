# Email adapter

This plan records the research and recommendations for an adapter host that lets Runelink users, including agents, work with an existing mailbox ([#173](https://github.com/runelink-org/runelink/issues/173)). Shared terminology and architecture are defined in [Runelink architecture](architecture.md). Attachments follow [Integrated asset management](integrated-asset-management.md).

Phases 1 and 2 are built in the fork [runelink-email](https://github.com/runelink-org/runelink-email), as [#1](https://github.com/runelink-org/runelink-email/pull/1) and [#2](https://github.com/runelink-org/runelink-email/pull/2). [#3](https://github.com/runelink-org/runelink-email/pull/3) lets users set their mailboxes up in the app. They are open for review. [What was built](#what-was-built) lists where they differ from the rest of this plan, which is otherwise still a proposal. Claims are from the linked sources or from reading the core at `16e2358` on `feat/question-channels` unless marked **(inferred)**. Provider rules were read in December 2026 and change often, so recheck them before building.

Whether this should be an adapter host at all is open again. See [Bot or adapter host](#bot-or-adapter-host).

## Bot or adapter host

**Open.** This plan assumed an adapter host and never compared it with a bot that has admin privileges in a normal server. Email may work better as [a bot](integrations.md#bots-or-adapter-hosts), even though the open pull requests might then have to be redone.

| | Adapter host (built) | Bot |
| --- | --- | --- |
| To run | A fork of `runelink-server` to keep merging, with its own host name and Postgres | A program that uses a server on an existing host, maybe with a small database of its own |
| Where email is stored | On the adapter's host | On the host of the server, whose operator can read it |
| Sync state | In its own tables, changed together with messages | In [Runelink itself](integrations.md#storage) where it fits, each part saved on its own |
| Senders | Users of the adapter's host | The bot is the author, with the sender in metadata, unless core supports displayed authors ([#267](https://github.com/runelink-org/runelink/issues/267)) |
| Times | When the email arrived | When the bot posted it, with the email's date in metadata, unless core supports displayed times ([#267](https://github.com/runelink-org/runelink/issues/267)) |
| Sent emails | Edits and deletes are refused | Can't be refused by the bot. [#218](https://github.com/runelink-org/runelink/issues/218) would partly cover this |
| Delivery status | In the message's own metadata | In a reply or the thread's metadata |
| Passwords | Taken out of the settings document when it is saved | In the bot's config, since it can't take them out before the document is stored |
| Missed events | Recorded in the same transaction | The bot looks for unhandled messages and closed posts when it starts ([#88](https://github.com/runelink-org/runelink/issues/88)) |

If it becomes a bot, the code for IMAP, parsing, and HTML should carry over almost unchanged (about 1,500 lines without tests). Syncing, posting, sending, and settings (about 2,500 lines) would be reworked around `runelink-client`, with much of the same logic.

Most of what the fork's tables hold could be stored in Runelink instead:

- **Mailboxes and folders:** a document with JSON.
- **Which email a message is,** such as its `Message-ID`, references, and copies in folders: the metadata of the message or thread.
- **Emails being sent:** a text channel with a JSON message for each. The attempt must be saved before the email is sent, so that nothing is sent twice.

The bot would look emails up by `Message-ID` or folder in an index that it builds in memory when it starts, which has to stay practical for a large mailbox. If it doesn't, that favors a small database, or keeping the adapter host.

The main question is whether emails may show the bot as their author at first. If not, core needs displayed authors ([#267](https://github.com/runelink-org/runelink/issues/267)) before email can move.

The rest of this plan describes the adapter host.

## Recommendations

- **Access:** act as a mail client over IMAP and SMTP submission. Add provider APIs only if a provider forces it.
- **Hosting:** ship it self-hosted first. A hosted Gmail option needs Google's verification and yearly security assessment, and Google's new AI terms may not allow it for agents at all.
- **Mapping:** one server per mailbox, one forum for its mail, and one post per reply chain. Folders and labels are metadata, not channels.
- **Closing:** a post is open while its chain is in the inbox. Closing archives it.
- **Senders:** each external address becomes a user on the adapter's host without an account.
- **Storage:** keep the normal Postgres database as a bounded synced copy. The mailbox stays authoritative for mail.
- **Read state:** start with today's per-user positions and show the mailbox's `\Seen` in metadata. Then add an opt-in, shared read state that the owning host keeps.
- **Sending:** messages in a post are internal notes unless they explicitly ask to be sent. Only listed users may send, and agents write drafts by default.
- **Privacy:** the mailbox's server is private and not discoverable, and its users join with invites ([#36](https://github.com/runelink-org/runelink/issues/36)).

## What was built

The fork's README describes how it behaves. These choices are new, or replace what this plan says elsewhere:

- **Sender names end in random characters,** not a hash of the address. With a hash, anyone who can look up users could test whether the mailbox has email from an address. Clients and other hosts aren't told when these users are created, for the same reason.
- **The sync window starts at a fixed time,** 90 days before the first sync. Email doesn't leave Runelink as it gets older.
- **All folders are treated alike,** including Gmail's `[Gmail]/All Mail`. The sync doesn't use `X-GM-LABELS`, `X-GM-THRID`, or `CONDSTORE`. An email is recognized in several folders by a hash of its sender, `Message-ID`, and delivery headers, so a forgery that reuses an ID stays separate.
- **Chains** are only found through `Message-ID`, `In-Reply-To`, and `References`, for emails with the same subject.
- **Sent emails** are those in the folder of sent emails. Others that claim to be from the mailbox's own address are shown as `Unverified`.
- **Late emails** get the time of the newest message before them, since clients read in order.
- **Nothing counts as deleted while a folder or email can't be read,** for up to a day, since it may have moved there.
- **Quoted text** is only left out if it is at the end of a reply and another email in the post starts with all of it.
- **HTML** is turned into text by the fork's own small converter on `html5ever` instead of `html2text`, to limit the time, memory, and output of crafted emails.
- **Spoofing:** only the DMARC result is kept, since SPF and DKIM alone don't say whether the address in `From` is real. It needs `authserv_id` in the settings, except for Gmail.
- **Messages are notes by default.** One is only sent if its metadata has an `action`, 10 seconds after its last change so that it can be undone.
- **Delivery status** is in the message's own metadata, changed in the database so that the message doesn't show as edited.
- **Nothing is sent twice.** An email whose sending was interrupted gets the status `unknown` until it turns up in the folder of sent emails.
- **Later emails in a post wait** until earlier ones were sent, since they go to the same people by default, and those can still be changed.
- **`References` only names the parent,** which is enough for clients to group a chain.
- **Mailboxes are set up in the app.** A server on the host starts with a `settings` document, a [document channel](https://github.com/runelink-org/runelink/issues/188) where its admins list mailboxes as JSON, and a `status` document that says how syncing goes. Each mailbox gets its own forum. Settings apply when they are saved, and saving them again retries a failed login. The config only lists who can create servers on the host.
- **Passwords** are taken out of the document when it is saved, and stored in the database without encryption, which suits a host whose operator is its user. One is only kept while the mailbox's mail servers stay the same, so that another admin can't have it sent elsewhere.
- **Commands** such as fetching new email or showing help are left to bots, which would suit other servers too, instead of a commands channel in the host.
- **Members who aren't admins** can only save drafts. That covers agents, which need no rule of their own.
- **Any member can close a post,** which archives its emails, until hosts have finer permissions (#31).
- **Folders aren't created,** and moving emails needs `UID MOVE`. iCloud doesn't list `MOVE`, but reportedly supports it.

Not built: BCC, search of older email, a way to disconnect a mailbox that deletes its data, encrypted credentials, and OAuth.

## Mailbox access

**Recommendation:** IMAP and SMTP cover every provider below with one implementation.

| Option | Covers | Hosted adapter | Self-hosted adapter |
| --- | --- | --- | --- |
| IMAP and SMTP | Gmail, Microsoft, iCloud, Yahoo, Fastmail, most own domains | Per-provider OAuth, or app passwords | App password, or the user's own OAuth client |
| Gmail API | Gmail | Same verification as IMAP, with narrower scopes. Push needs Cloud Pub/Sub and a `watch` renewed at least every 7 days | The user's own Cloud project |
| Microsoft Graph | Microsoft | App registration. Delta queries are per folder, and push subscriptions expire | The user's own app registration |
| JMAP | Fastmail and self-hosted servers such as Stalwart | OAuth | API token |

JMAP is the best protocol of the four, with threads, push, and incremental changes built in, but too few providers have it to start there.

### Provider requirements

- **Gmail, self-hosted:** an app password works if the account has 2-Step Verification, though not for most work accounts or with Advanced Protection. Alternatively, Google's **Personal mode** OAuth clients work only for the account that created them, need no verification, and don't have the 7-day expiry of apps in testing.
- **Gmail, hosted:** IMAP needs the restricted `https://mail.google.com/` scope. An app that reads restricted data through a server needs verification and a security assessment every 12 months. Google publishes no price. Forum posts expect over $10,000, which is unconfirmed. Unverified apps may have up to 100 users over the project's lifetime, behind a warning screen, which would cover a trial with friends.
- **Google's AI terms:** the Workspace AI Tools Addendum applies from February 1, 2027. It requires tools that are "driven by" an AI agent, or that systematically retrieve data for a model to query, to use Google's own MCP servers, and forbids hiding a tool's nature to avoid that. An adapter whose purpose is giving agents email may well count **(inferred)**. Whether it reaches IMAP with an app password is unclear. This needs a decision before any hosted Gmail option.
- **Microsoft:** IMAP and SMTP with OAuth work for Microsoft 365 and Outlook.com. Basic authentication is gone for IMAP. For SMTP it is being turned off by default for existing tenants, with final removal still unannounced. Outlook.com users must first enable IMAP. A hosted app also needs publisher verification for most work accounts to consent.
- **iCloud and Yahoo:** app passwords. Yahoo doesn't offer them on every account.
- **Fastmail:** app passwords or OAuth, without manual registration for native clients.

### Sync

IMAP servers differ too much to depend on one extension. These were advertised before login on December 24, 2026, and servers may offer more after it:

| Server | `IDLE` | `CONDSTORE` | `QRESYNC` | Thread ID |
| --- | --- | --- | --- | --- |
| Gmail | Yes | No | No | `X-GM-THRID` |
| Outlook | Yes | No | No | No |
| Yahoo | Yes | No | No | `OBJECTID`, where thread IDs are optional |
| Fastmail | Yes | Yes | Yes | No |
| iCloud | No | No | No | No |

- Build the baseline from plain IMAP: `IDLE` or polling as the signal, UIDs above the last one seen for new mail, and a periodic comparison of UIDs and flags within the synced window for deletions and flag changes.
- Use `CONDSTORE` when offered to fetch only changed flags. Skip `QRESYNC` at first.
- On Gmail, sync only `[Gmail]/All Mail` with `X-GM-LABELS`. Every message then appears once, and archiving is a label change instead of a move.
- Gmail closes OAuth IMAP sessions after about an hour, so reconnecting is routine.

## Mapping

| Email | Runelink |
| --- | --- |
| Mailbox | A server, since access is per server until channels have permissions (#31) |
| Reply chain | A post, titled with the subject, or "(no subject)" |
| First email in the chain | The post's starter message |
| Later emails, received or sent | Messages in the post |
| In the inbox | Open post |
| Archived | Closed post |
| Folders and labels | `email.labels` in the thread's metadata |
| To, CC, and headers | `email` in the message's metadata |
| Drafts | Not synced. Agents' drafts are written to the Drafts folder |
| Spam and trash | Not synced |

- **Folders aren't channels.** A Gmail message can have several labels, and the core can't move a thread to another channel.
- **BCC:** received mail rarely shows it. For sent mail, BCC recipients are visible to every member of the server, which the client should say.
- **Mail sent from another client** is authored by the mailbox's own address, never by a Runelink user. That user's home host didn't vouch for it.

### External senders

**Recommendation:** a `UserRef` on the adapter's host with a readable name and a hash, such as `alice-example-com-k3f9q2` for `alice@example.com`. The full address goes in the message's metadata, and later in a display name (#20).

- `UserRef::parse_subject` splits at the first `@`, so a raw address can't be a name.
- Thread filters pass creator names through `normalize_username`, which strips everything but letters, digits, and single dashes. An escaped form such as `alice=example.com` would never match, so the name must already be normalized. Names are also limited to 32 characters at signup.
- These users have no account and no membership. The host can already author their messages with `Authorization::host()`.
- One shared "email" author would be simpler, but loses filtering by sender and makes every email look like it came from the same user.

### Reply chains

1. Use the provider's thread ID where there is one.
2. Otherwise, join messages that share any ID across `Message-ID`, `In-Reply-To`, and `References`, and whose subjects match after removing prefixes such as `Re:`. RFC 8621 suggests this same rule.

- **Changed subject:** starts a new post that links to the old one in metadata. Renaming the post in Runelink doesn't change the email's subject.
- **Late messages** can connect two existing chains. The core can't merge posts, so the older one takes new mail and both get a link.
- **Import order matters.** A throwaway simulation of 5,000 made-up chains per case never needed a merge with full `References`. With only the last two IDs, creating posts newest first needed one in 40% of chains, and oldest first in none, or 0.5% when some emails were missing. The importer should fetch every header in the window, work out the chains, then create posts oldest first.

### Runelink replies as email

- `In-Reply-To` is the parent's `Message-ID`, and `References` is the parent's `References` plus that ID. The parent is the message replied to, or else the latest email in the post. Internal notes are skipped.
- The subject is the parent's with one `Re:`. Gmail only threads replies whose subject matches.
- Recipients default to reply-all: `Reply-To` or `From`, plus To and CC, without the mailbox's own addresses. BCC goes only in the SMTP envelope and the Sent copy.
- The `Message-ID` is generated from the outgoing message's ID, so a retry reuses it.
- SMTP can't confirm whether a send went through if the connection drops. The adapter records the attempt first, then looks for the ID in Sent, and asks a person rather than sending twice.
- Gmail saves a Sent copy itself. Elsewhere, the adapter checks Sent and appends a copy if it's missing.
- Sent emails can't be edited or deleted from Runelink, so the adapter refuses both.

## Read state

Home hosts store read positions, only move them forward, and never tell the owning host about a move as such. The adapter needs reads to go both ways, and mail can also be marked unread.

| Design | Core changes | Result |
| --- | --- | --- |
| A. Per-user positions, with `\Seen` in thread metadata | None | Works now. Two unread states that disagree |
| B. The adapter moves users' positions through their home hosts | New updates in both directions, and positions that move backward | Copies one state into many. Breaks the forward-only rule |
| C. The owning host keeps one shared state for channels that opt in | A channel flag, requests to read, mark, and unmark, and an update for members | One state that maps directly to `\Seen` |
| D. Infer reads from the `ReadPositionsLocate` requests that home hosts already send | None | Fragile, one-way, and also triggered by sending |

**Recommendation:** A first, then C. A matches the comment on #173 that `\Seen` will probably be kept separately in metadata. C is what makes unread counts correct:

- Home hosts forward reads for shared channels instead of storing them, so there is nothing to reconcile.
- Replies in a chain are unread for everyone. Today only members who joined a post see its replies as unread, and an owning host can't join its members to a thread.
- Fetching a message never marks it read, so an agent can process mail without clearing it for the person. Agents should leave the shared state alone and close a post to say it's handled.

Until C exists, someone who hasn't replied in or joined a post gets no unread state for later replies. This is the main gap in the first version.

## Closing and reopening

- **Closing** removes the chain from the inbox: it drops Gmail's `\Inbox` label, or moves the messages to the archive folder elsewhere. **Reopening** puts it back.
- **New mail** in a closed post reopens it in the core already, just as Gmail returns an archived chain to the inbox.
- Internal notes also reopen a closed post, which returns the chain to the inbox. That seems acceptable.
- Closing doesn't mark as read, following #185.

## Content

- **Bodies:** use the plain text part, or convert the HTML to text. Never store HTML in the message or render it in a client. Markdown output can come later if messages support it.
- **Quoted text:** hide it when the quoted email is already in the post. Keep it otherwise, since it may be the only copy. Signatures stay, because removing them is guesswork.
- **Attachments:** list each one's name, type, and size in metadata at first. Once #9 exists, store them as assets, including inline images. Posts use their forum's asset store.
- **Metadata limit:** 64 KiB per message. Keep only the headers in use, and shorten very long recipient lists.

## Storage

**Recommendation:** keep Postgres, with adapter tables that map each message to its `Message-ID`, folder, UID, and flags. The mailbox can't hold Runelink's IDs, notes, idempotency keys, or memberships, and every query in the core is written against Postgres. This doesn't need the composable data layer (#32).

- **Initial sync:** 90 days by default, plus the rest of any chain that is still active. Fetch bodies but not attachments. Older mail stays in the mailbox, with search through IMAP as a later addition.
- **Deletions:** mail that is deleted or moved to spam or trash is deleted in Runelink. An empty post is deleted too, unless it has notes.
- **`UIDVALIDITY` changes:** match messages again by provider ID or `Message-ID` instead of importing them twice.
- **Disconnecting a mailbox** deletes its synced data. Google's terms forbid permanent copies.

## Security

- **Credentials:** encrypt them in the database with a key from a file outside it. `aws-lc-rs` is already in the lockfile. Never accept them in a Runelink message. The first version reads them from a file named in the config.
- **Prompt injection:** treat every email as untrusted input that may try to instruct an agent. No filter fixes this, so limit what an agent can do after reading one: it can draft, but not send. Google also requires protection against prompt injection from apps that use its data.
- **Who may send:** a list of `UserRef`s per mailbox, separate from membership. Agents' emails go to the Drafts folder, where the person reviews and sends them from any mail client. No approval UI is needed.
- **Spoofed senders:** show the provider's SPF, DKIM, and DMARC result in metadata. Only trust `Authentication-Results` headers from the provider's own server name, since senders can forge others. Always show the address along with the display name.
- **Tracking pixels:** text-only bodies never load remote content. Inline images come from the email itself. Links are shown in full.

## Rust crates

All are compatible with the core's GPL-3.0 license.

| Purpose | Crate | Latest release | License |
| --- | --- | --- | --- |
| IMAP | `async-imap` 0.12.0 | September 2026 | MIT or Apache-2.0 |
| SMTP and building mail | `lettre` 0.11.26 | December 2026 | MIT |
| Parsing mail | `mail-parser` 1.0.6 | December 2026 | Apache-2.0 or MIT |
| HTML to text | `html2text` 0.17.4 | October 2026 | MIT |
| OAuth, later | `oauth2` 5.0.0 | January 2025 | MIT or Apache-2.0 |

- `async-imap` works with Tokio and supports `IDLE`, `CONDSTORE`, and Gmail's labels. It parses Gmail's thread ID, but 0.12.0 has no way to read it. `main` does, so wait for the next release or pin a commit.
- `io-imap` 0.12.0 is the alternative. It also has `QRESYNC`, but it's younger and its API still changes often.
- `lettre` removes the BCC header by default, as sending needs.
- `jmap-client` 0.4.5 is maintained if JMAP is added.
- Avoid `html2md`, which is GPL-3.0 or later, and `imap`, whose 3.0 has been in alpha for years.

The fork uses the first three. `async-imap` reports some refused commands and lost connections as empty results, so the fork reads the responses to those commands itself.

## What the adapter needs from the core

Ordered by how much they block. Paths are in `runelink-server/src/`.

1. **Private servers (#36). Done.** Only members and host admins can look up a private server, joining one takes an invite, and only host admins can list a host's users, who here include everyone the mailbox has corresponded with.
2. **Changes in the fork.** These stay in the adapter's fork rather than in core.
    - A step inside the transaction that can refuse a change or record work with it. It belongs before the commit in `actors/channel.rs`, `execute`, for messages, and in `actors/server.rs`, `apply`, for threads. Sending an email must be recorded with its message, or a crash loses it.
    - Background tasks with `AppState`, started in `main.rs`, and the adapter's own migrations.
3. **Creating messages with a past time.** `Clock::next` in `actors/channel.rs` and `create_post` in `actors/server.rs` always use the current time, so imported mail would all be dated to the import. A host-only time that must still be later than the channel's latest message is enough. It needs no protocol change.
4. **Shared read state,** as design C above.
    - `ops/read_positions.rs`: `set`, `mark`, `get_all`, and `remote_summaries` need a path that forwards to the owning host instead of storing.
    - A channel flag, federation requests to set, mark, and unmark, and an update to members, as a versioned capability.
    - Marking as unread, which nothing supports yet.
5. **External users.** Display names (#20), and a way for clients to tell an external sender from a normal user.
6. **Assets for forums (#9),** including the host uploading for an external sender.
7. **Permission to send messages (#31).** Until then, the adapter checks its own list in the step from item 2.

Smaller points:

- Home hosts only accept memberships that their users asked for (#79). The adapter gives each configured user on another host an invite for that user, rather than adding them itself.
- Changing only a message's metadata sets `edited_at`, so delivery status on a message would show it as edited. The adapter can keep the status on the thread instead.
- Missed updates aren't retried (#88), so clients can miss mail until they reload.
- A large import sends each new post to every member. Import before adding members.

The adapter doesn't need the composable data layer, moving threads, or merging threads.

## Phases

1. **Read-only inbox, self-hosted.** One mailbox from the config, IMAP with an app password, 90 days of history, new mail as it arrives, open and closed from the mailbox, `\Seen` and attachment names in metadata. Needs items 1 to 3, or a host reachable only by its own users. This is the smallest useful version: agents can already read and triage mail.
2. **Replies and closing.** Listed users send replies and new emails, agents' emails go to Drafts, and closing archives.
3. **Shared read state** in the core, synced both ways with `\Seen`.
4. **Attachments** once #9 is done.
5. **Several mailboxes and OAuth.** Users connect their own mailbox through a web page, starting with Microsoft and Fastmail. Hosted Gmail depends on the questions below.

## Open questions

- **Should this be a bot instead of an adapter host?** See [above](#bot-or-adapter-host).
- **Should messages be notes or emails by default?** They are notes for now, since an email can't be unsent. The cost is that sending needs client support for the `email` metadata, which the web client lacks. The alternative is a per-mailbox setting.
- **Is shared read state (design C) worth adding to the core?** It would also suit shared support inboxes. Otherwise unread state stays per user and won't match other mail clients.
- **Is self-hosted only acceptable for Gmail at first?** The alternatives are an unverified app limited to 100 users, or paying for a yearly assessment. How do you read Google's AI terms for agents?
- **Is 90 days the right default window?**
- **Can agents ever send without review,** such as to an approved list of recipients?

## What wasn't tested

- No real mailbox was used, only a local Dovecot and a fake SMTP server. Provider behavior after login is unverified, including Gmail's full IMAP extensions.
- Whether Outlook keeps the adapter's `Message-ID` and saves its own Sent copy needs a test account.

## Sources

Google:

- [Gmail API scopes](https://developers.google.com/workspace/gmail/api/auth/scopes) and [OAuth for IMAP and SMTP](https://developers.google.com/workspace/gmail/imap/xoauth2-protocol)
- [Restricted scope verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification), [security assessment](https://support.google.com/cloud/answer/13465431), and a [forum post on its cost](https://discuss.google.dev/t/eligibility-for-free-casa-tier-2-assessment-gmail-restricted-scope/416538)
- [When verification isn't needed](https://support.google.com/cloud/answer/13464323) and [app audience, Personal mode, and user cap](https://support.google.com/cloud/answer/15549945)
- [Workspace AI Tools Addendum](https://workspace.google.com/terms/ai-tools/), [usage tiers and MCP requirement](https://developers.google.com/workspace/guides/quota-usage-tiers), and [user data policy](https://developers.google.com/workspace/workspace-api-user-data-developer-policy)
- [App passwords](https://support.google.com/accounts/answer/185833), [IMAP extensions](https://developers.google.com/workspace/gmail/imap/imap-extensions), [IMAP and SMTP limits](https://developers.google.com/workspace/gmail/imap/imap-smtp), [push notifications](https://developers.google.com/workspace/gmail/api/guides/push), and [threads](https://developers.google.com/workspace/gmail/api/guides/threads)

Other providers:

- Microsoft: [OAuth for IMAP and SMTP](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth), [SMTP basic authentication timeline](https://techcommunity.microsoft.com/blog/exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835), [publisher verification](https://learn.microsoft.com/en-us/entra/identity-platform/publisher-verification-overview), [Outlook.com settings](https://support.microsoft.com/en-us/office/pop-imap-and-smtp-settings-for-outlook-com-d088b986-291d-42b8-9564-9c414e2aa040), [message delta queries](https://learn.microsoft.com/en-us/graph/delta-query-messages), and [change notifications](https://learn.microsoft.com/en-us/graph/change-notifications-overview)
- [iCloud app-specific passwords](https://support.apple.com/en-us/102654), [Yahoo app passwords](https://help.yahoo.com/kb/SLN15241.html), and [Fastmail for developers](https://www.fastmail.com/dev/)

Standards:

- [RFC 5322](https://www.rfc-editor.org/rfc/rfc5322#section-3.6.4) (message IDs and replies), [RFC 8621](https://www.rfc-editor.org/rfc/rfc8621#section-3) (JMAP mail and threads), [RFC 5256](https://www.rfc-editor.org/rfc/rfc5256) (base subjects), [RFC 7162](https://www.rfc-editor.org/rfc/rfc7162) (`CONDSTORE` and `QRESYNC`), [RFC 8474](https://www.rfc-editor.org/rfc/rfc8474) (`OBJECTID`), and [RFC 8601](https://www.rfc-editor.org/rfc/rfc8601#section-7.1) (`Authentication-Results`)

Crates:

- [async-imap](https://github.com/chatmail/async-imap), [io-imap](https://github.com/pimalaya/io-imap), [lettre](https://github.com/lettre/lettre), [mail-parser](https://github.com/stalwartlabs/mail-parser), [html2text](https://github.com/jugglerchris/rust-html2text), [oauth2](https://github.com/ramosbugs/oauth2-rs), and [jmap-client](https://github.com/stalwartlabs/jmap-client), with versions from crates.io
