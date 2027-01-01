# Email integration

This plan is for a bot that lets Runelink users, including agents, work with an existing mailbox ([#173](https://github.com/runelink-org/runelink/issues/173)). Shared terminology and architecture are defined in [Runelink architecture](architecture.md). Attachments follow [Integrated asset management](integrated-asset-management.md).

It was first built as an adapter host, a fork of `runelink-server`. The [bot](https://github.com/runelink-org/runelink-email-bot) replaces that. It is reading only so far, including attachments, and its README says what it does. The fork's pull requests ([#1](https://github.com/runelink-org/runelink-email/pull/1), [#2](https://github.com/runelink-org/runelink-email/pull/2), and [#3](https://github.com/runelink-org/runelink-email/pull/3)) were closed without merging. The [runelink-email](https://github.com/runelink-org/runelink-email) repository and their branches stay as a reference until the bot is done, and `feat/mailbox-settings` has all of the work. Its [README](https://github.com/runelink-org/runelink-email/blob/feat/mailbox-settings/README.md) describes how the fork behaves.

Provider rules were read in December 2026 and change often, so recheck them before building.

## Bot or adapter host

**Decided:** a bot, meaning a program that signs in to an existing host as a normal user and is an admin of the servers it works in.

- **Nothing extra to host:** no second host name, port, or Postgres database.
- **No fork to keep merging.** The fork changed 12 existing files of the core, mostly to create users for senders.
- **Works with any host,** since it only uses the protocol.

What it gives up:

- **Senders aren't users,** so nobody can filter by them as such. [Message profiles](profiles.md#message-profiles) ([#267](https://github.com/runelink-org/runelink/issues/267)) cover how emails look.
- **Sent emails can still be edited or deleted** in Runelink, so a message may stop matching what was sent. [#218](https://github.com/runelink-org/runelink/issues/218) would partly cover this.
- **The host's operator can read the emails,** which suits a host that you or someone you trust operates.
- **Nothing is saved in one transaction** with a message. The sections below say how the bot avoids doing things twice anyway.

## Order of work

1. **[Message profiles and displayed times](profiles.md)** (#267) in core, the SDKs, the CLI, the MCP tools, and the web client.
2. **Signing in again after a reconnect** in `runelink-client`, which every bot needs. Connections reconnect on their own today, but each client has to authenticate again.
3. **The bot, reading only:** one forum per mailbox, new emails as they arrive, and open and closed posts from the mailbox.
4. **Settings in a document,** with commands and a live status.
5. **Old unread emails,** regardless of `history_days`.
6. **Replies and closing,** then OAuth.

These aren't needed first:

- **Scoped subscriptions** ([#48](https://github.com/runelink-org/runelink/issues/48)): a connection only gets updates for the servers and DMs its user is in, and only the kinds it negotiated.
- **Catching up** ([#88](https://github.com/runelink-org/runelink/issues/88)): the bot refetches its forums after a reconnect. #88 would make that cheaper.
- **A shared crate for bots:** commands, settings, and refetching start inside this bot. They move into a crate once a second bot shows what is common.

## How the bot works

The bot has a repository of its own, uses `runelink-client`, and signs in with an API token.

### Importing emails

- **Nothing is posted twice.** The idempotency key of each message is derived from its forum and the email's identity, so the host refuses a second copy, and creating the same post again returns the first one.
- **Oldest first.** Displayed times don't change the order of messages, so the import works out the chains, then posts from the oldest email to the newest. An email that turns up late is at the end of its post, with its real time shown.
- **Import before inviting others,** since each new post is sent to every member.

### Finding posts again

The metadata of messages and posts says which emails they are. The bot reads it when it starts and keeps an index in memory, from `Message-ID` to post. Where each email is in the mailbox comes from IMAP. A local cache can speed this up, but must be safe to lose. If reading everything at startup takes too long for a large mailbox, a small local database is the next step.

### Sending emails

1. A message asks to be sent through its metadata. The bot waits 10 seconds after its last change, then reads it again.
2. It posts a "Sending…" reply, whose idempotency key is derived from the message. If the host says that the key was used, sending was already tried.
3. It sends the email with a `Message-ID` derived from the message, then edits its reply to say what happened.
4. If it stops between 2 and 3, it looks for the `Message-ID` in the folder of sent emails on its next start. Without one there, the reply says that the email may have been sent, and it isn't tried again.

The bot checks the role of the message's real author, never its profile: admins send, and what others want to send is saved as a draft. It ignores messages of its own.

### Missed events

On each start and reconnect, the bot compares the open and closed posts with the inbox, and looks for messages that ask to be sent but have no reply from it. The two sides can disagree after both changed, so it needs to know which state it last saw. It keeps that in the post's metadata.

### Settings

Everything except logins is in the server, so that the bot can move to another machine with a single file:

- **A `settings` document** lists the accounts as JSON. Each gets its own forum, which its metadata ties to the address. Its title is in the settings too, and renaming the forum changes it there.
- **A `commands` channel** takes commands from admins, such as `/add`, `/set`, and `/reload`, so that nobody has to edit JSON. The bot also says there what changed after someone edited the document.
- **A `status` document** shows how syncing each account goes, including missing passwords.
- **A backup document** only exists while the settings can't be parsed. The bot goes on with the last ones that worked, and keeps them there.
- **One version number** covers how the bot stores everything in the server, not each forum, since a later version may also change which forums there are, such as one for spam. It is in the metadata of the settings document, where nobody changes it by accident. Each migration decides itself how to keep track of what it did already.

The logins are in a file on the bot's machine: its own API token and server, and the mail server, username, and password of each address. A `login` command writes them. Mail servers are there because another admin could otherwise have a password sent to one of theirs, and the bot's server because nobody else should decide where emails go.

Limits that whoever runs the bot sets for others, such as on delays, could go in an optional config file once someone hosts it for others.

## What to take from the fork

Paths are in `runelink-server/src/email/` on `feat/mailbox-settings`.

| Code | For the bot |
| --- | --- |
| `imap.rs`, `parse.rs`, `html.rs` | Carry over almost unchanged, about 1,500 lines without tests |
| `sync.rs`, `post.rs`, `send.rs`, `settings.rs`, `mod.rs` | The logic carries over, reworked around `runelink-client` |
| `queries/email.rs`, `queries/outgoing_emails.rs` | Mostly go away |
| Changes to the rest of the server | Go away |

Reviews and tests of the fork found these cases, which the bot has to handle too:

- **`async-imap` reports some refused commands and lost connections as empty results.** Taken at face value, they look like an empty folder and would delete posts. The fork reads the responses to those commands itself.
- **Nothing counts as deleted while a folder or email can't be read,** for up to a day, since it may have moved there.
- **An email can be in several folders, and folders can get new UIDs.** An email is recognized by a hash of its sender, `Message-ID`, and delivery headers, so a forgery that reuses an ID stays separate.
- **All folders are treated alike,** including Gmail's `[Gmail]/All Mail`. The sync doesn't use `X-GM-LABELS`, `X-GM-THRID`, or `CONDSTORE`.
- **Chains** are only found through `Message-ID`, `In-Reply-To`, and `References`, for emails with the same subject.
- **Anyone can put your address in `From`.** Only emails in the folder of sent emails count as yours. The fork showed others as `Unverified` until they turned up there. A message can't link to another profile later, so the bot has to check that folder before it posts them.
- **Only the DMARC result is kept,** since SPF and DKIM alone don't say whether the address in `From` is real. It needs `authserv_id` in the settings, except for Gmail.
- **Quoted text** is only left out if it is at the end of a reply and another email in the post starts with all of it.
- **Crafted emails** can take a lot of time, memory, or output to parse. The fork's own HTML converter on `html5ever` limits all three.
- **Later emails in a post wait** until earlier ones were sent, since they go to the same people by default, and those can still be changed.
- **Recipients can change until an email is sent.** One that arrives just before changes who a reply goes to, unless the message has `reply_to` or `to`.
- **An email that arrives after its post was closed** opens it again, while the emails from before it still move to the archive.
- **A failed move isn't repeated.** The post goes by the mailbox again.
- **Settings can change in the middle of a send.** Whether the sender may send is checked again right before.
- **Two servers can claim the same mailbox.** It would be synced twice, and closing a post in one would close it in the other, so the bot refuses the second.
- **Another admin could point a mailbox at their own mail server** to get its password. A saved password is only kept while the mail servers stay the same.
- **Settings could reach into the bot's network,** so mail servers need public addresses unless the bot's operator allows others.
- **The sync window starts at a fixed time,** 90 days before the first sync, so email doesn't leave Runelink as it gets older.
- **Folders aren't created,** and moving emails needs `UID MOVE`. iCloud doesn't list `MOVE`, but reportedly supports it.

Neither had BCC, search of older email, or OAuth.

## Mailbox access

**Recommendation:** IMAP and SMTP cover every provider below with one implementation.

| Option | Covers | Hosted | Self-hosted |
| --- | --- | --- | --- |
| IMAP and SMTP | Gmail, Microsoft, iCloud, Yahoo, Fastmail, most own domains | Per-provider OAuth, or app passwords | App password, or the user's own OAuth client |
| Gmail API | Gmail | Same verification as IMAP, with narrower scopes. Push needs Cloud Pub/Sub and a `watch` renewed at least every 7 days | The user's own Cloud project |
| Microsoft Graph | Microsoft | App registration. Delta queries are per folder, and push subscriptions expire | The user's own app registration |
| JMAP | Fastmail and self-hosted servers such as Stalwart | OAuth | API token |

JMAP is the best protocol of the four, with threads, push, and incremental changes built in, but too few providers have it to start there.

### Provider requirements

- **Gmail, self-hosted:** an app password works if the account has 2-Step Verification, though not for most work accounts or with Advanced Protection. Alternatively, Google's **Personal mode** OAuth clients work only for the account that created them, need no verification, and don't have the 7-day expiry of apps in testing.
- **Gmail, hosted:** IMAP needs the restricted `https://mail.google.com/` scope. An app that reads restricted data through a server needs verification and a security assessment every 12 months. Google publishes no price. Forum posts expect over $10,000, which is unconfirmed. Unverified apps may have up to 100 users over the project's lifetime, behind a warning screen, which would cover a trial with friends.
- **Google's AI terms:** the Workspace AI Tools Addendum applies from February 1, 2027. It requires tools that are "driven by" an AI agent, or that systematically retrieve data for a model to query, to use Google's own MCP servers, and forbids hiding a tool's nature to avoid that. A bot whose purpose is giving agents email may well count **(inferred)**. Whether it reaches IMAP with an app password is unclear. This needs a decision before any hosted Gmail option.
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
- Gmail closes OAuth IMAP sessions after about an hour, so reconnecting is routine.

## Mapping

| Email | Runelink |
| --- | --- |
| Mailbox | A forum in a private server, which can have several. Access is per server until channels have permissions (#31) |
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

The bot is the real author of every email it posts. The sender's name and address go in the message's [profile](profiles.md#message-profiles), and all of the email's headers in use go in its metadata. Emails sent from the mailbox, from any client, show the mailbox's own address.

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
- SMTP can't confirm whether a send went through if the connection drops. See [Sending emails](#sending-emails).
- Gmail saves a Sent copy itself. Elsewhere, the bot checks Sent and appends a copy if it's missing.

## Read state

Home hosts store read positions, only move them forward, and never tell the owning host about a move as such. The bot needs reads to go both ways, and mail can also be marked unread.

| Design | Core changes | Result |
| --- | --- | --- |
| A. Per-user positions, with `\Seen` in thread metadata | None | Works now. Two unread states that disagree |
| B. The bot moves users' positions through their home hosts | New updates in both directions, and positions that move backward | Copies one state into many. Breaks the forward-only rule |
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

The mailbox stays authoritative for mail, and the host stores the synced copy as normal messages. [Finding posts again](#finding-posts-again) covers the bot's own state.

- **Initial sync:** 90 days by default, plus the rest of any chain that is still active. Fetch bodies but not attachments. Older mail stays in the mailbox, with search through IMAP as a later addition.
- **Deletions:** mail that is deleted or moved to spam or trash is deleted in Runelink. An empty post is deleted too, unless it has notes.
- **Disconnecting a mailbox** should offer to delete its synced data. Google's terms forbid permanent copies.

## Security

- **Credentials:** they are only in a local file that only the bot's user can read, along with its API token. They never go to the host, not even for a moment, so they can't be entered in the app.
- **Prompt injection:** treat every email as untrusted input that may try to instruct an agent. No filter fixes this, so limit what an agent can do after reading one: it can draft, but not send. Google also requires protection against prompt injection from apps that use its data.
- **Who may send:** the server's admins, so agents should be normal members. Their emails go to the Drafts folder, where the person reviews and sends them from any mail client. No approval UI is needed.
- **Spoofed senders:** show the provider's DMARC result in metadata. Only trust `Authentication-Results` headers from the provider's own server name, since senders can forge others. Always show the address along with the display name.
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


## Open questions

- **How do people send from the web client?** It can't set the `email` metadata yet, so sending needs the CLI or the API. A command such as `/send` in the message would work in every client, and would go with others such as `/reload` and `/help`.
- **Should messages be notes or emails by default?** They were notes in the fork, since an email can't be unsent.
- **Is shared read state (design C) worth adding to the core?** It would also suit shared support inboxes. Otherwise unread state stays per user and won't match other mail clients.
- **Can agents ever send without review,** such as to an approved list of recipients?
- **Is 90 days the right default window?**
- **Will a hosted version ever be offered for Gmail?** It would need an unverified app limited to 100 users, or a yearly assessment, and a reading of Google's AI terms for agents.

## What wasn't tested

- The fork was never used with a real mailbox, only a local Dovecot and a fake SMTP server. Provider behavior after login is unverified, including Gmail's full IMAP extensions.
- Whether Outlook keeps the bot's `Message-ID` and saves its own Sent copy needs a test account.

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
