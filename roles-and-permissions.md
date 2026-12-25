# Roles and permissions

This is a proposed design for role-based server permissions ([#31](https://github.com/runelink-org/runelink/issues/31)), for approval before implementation. It covers servers only: DM channels keep their own member and admin roles. Terms are from [architecture.md](architecture.md#terminology).

## Recommendation

- **Four permissions:** `read`, `send`, `moderate`, and `manage_channels`. All of them can be set for the whole server, a category, or a channel.
- **Each permission is a list of roles.** The server has a list for each permission, and any category or channel can replace a list for itself and everything beneath it. The nearest list wins. There is no allow, deny, or merging.
- **Admins hold every permission everywhere**, and only admins change roles or lists. Nobody else can change who has access, so roles need no ranking.
- **Members can hold any number of custom roles**, on top of today's `member` or `admin` role, which stays as it is.
- **The owning host names the audience** of each update from a restricted channel, as suggested on the issue. Channels every member can read name nobody and cost nothing extra.
- **When the channels a user can read change, their clients are told to refetch the server**, through one small update.

It takes four new columns, no new tables, and no data backfill. With the default lists, every server behaves as it does today.

## Rules

### Permissions

| Permission | Allows | Today |
| --- | --- | --- |
| `read` | Seeing the channel, its messages, threads, typing indicators, and search results; keeping read positions; joining threads | Member |
| `send` | Sending messages, editing your own, starting threads and posts, showing as typing, and changing threads you started | Member |
| `moderate` | Deleting others' messages; changing and deleting others' threads | Server admin |
| `manage_channels` | Creating channels in a category; editing, moving, and deleting channels | Server admin |

- `read` is needed for the other three. A list that names a role without `read` gives it nothing.
- Authors can always delete their own messages, even after leaving, as today.
- Threads aren't in the category tree. They use their parent channel's lists and have none of their own.
- These stay admin-only: editing and deleting the server, removing members, managing invites and bans, and changing roles and lists. Users can still join and leave by themselves, with an invite if the server is private. `invite` and `ban` can become server-wide lists.
- Host admins keep their current access to servers on their own host.

### Roles

- `member` and `admin` are built in. Everyone in a server is a `member`, so a list containing `member` means everyone.
- Custom roles have an ID and a title, and give nothing until a list names them.
- There are no permissions for single users. A role with one member does the same job.

### Lists

To check a permission in a channel, start at the channel and walk up through its categories to the server. Use the first list found for that permission. The user has the permission if they are an admin, or if the list contains `member` or one of their roles.

- Each permission is looked up separately, so a channel can replace `send` and still inherit `read`.
- An empty list means admins only.
- The server's defaults are `member` for `read` and `send`, and empty for `moderate` and `manage_channels`.
- A readable channel can sit in a category the user can't read. They don't receive the category, so clients show such channels at the root.

### Who can change access

Only admins, with no exceptions:

- Creating a channel with its own lists, or changing any list, needs an admin.
- Non-admins can only move a channel to where all four of its permissions resolve to the same lists as before. Otherwise a move could expose a channel or give the mover more access.

### Example: a community server

| Where | `read` | `send` | `moderate` |
| --- | --- | --- | --- |
| Server | member | member | mod |
| `#rules` | | (empty) | |
| Staff (category) | mod, helper | | |
| Staff / `#welcome` | member | | |
| Staff / `#mod-log` | mod | (empty) | |

- A member with no roles can read `#rules` but not send there. In Staff they see only `#welcome`, shown at the root, where they can also send.
- A helper can read and send in Staff channels without lists of their own, since `send` is still the server's `member` list. They can't see `#mod-log`.
- A mod can read `#mod-log` but not send there, and can delete messages in every channel here.
- A new `artist` role can't see Staff, whatever else it is given.

### Example: an agent's server

The harness user is the admin.

| Where | `read` | `send` | `manage_channels` |
| --- | --- | --- | --- |
| Server | agent, human | agent, human | (empty) |
| Memory (category) | | agent | |
| Notes (category) | | agent | agent |
| Executions (category) | | (empty) | |
| Tools (category) | | (empty) | |
| Tools / `#bash` | agent, human, bash-responder | bash-responder | |

- The responder sees `#bash` and nothing else, so it can't read execution channels.
- The agent can edit its memory messages but can't rename or delete the memory channels. It can organize everything in Notes, including renaming Notes itself, so the harness should refer to channels by ID.
- This assumes the harness user writes the execution channels. If agents do, `send` there is `agent`.
- **Don't use `member` for `read` in these servers** unless they are private, since anyone can join a public one. Naming roles keeps new joiners out.

### Compared to Discord

Discord combines every role's server-wide permissions, then applies the channel's overrides in order: the everyone role, denies from the user's other roles, allows from those roles, and finally overrides for that user. Categories aren't really inherited from: a channel synced with its category copies its overrides, and stops following the category once it is edited.

Replacing lists is simpler in three ways: the list itself answers "who can read this?", a role added elsewhere can never open a private channel, and changes to a category always reach the channels beneath it.

It gives up three things:

- **Adding one role to an inherited list.** The channel gets its own copy of the list, which no longer follows changes above it. Settings can prefill the copy.
- **Roles that take access away**, such as "muted". A timeout would be a separate feature.
- **Moderators who assign roles.** If that is needed later, an admin could name, for each role, which roles may assign it.

## Storage and evaluation

### Schema

| Column | Holds |
| --- | --- |
| `servers.access` (JSONB) | The server's custom roles and lists |
| `server_channels.access` (JSONB) | The channel's own lists |
| `server_users.role_ids` (UUID array) | A member's custom roles |
| `user_remote_server_memberships.role_ids` (UUID array) | The same, cached by home hosts as `role` is |

- All four default to empty, which means today's behavior. The `server_role` enum stays.
- Nothing in the database ties a role ID to a role. Role IDs are never reused, so a deleted role's ID left in a list or membership matches nobody. That fails closed and needs no cleanup.

### Checks

- The server actor's shared `OwnerState` gains each member's role IDs, the server's lists, and each channel's parent and resolved lists. Its set of text channels becomes a map to the server channel, so threads resolve through their parent.
- `Requirement` gains a variant for a permission in a channel. Sending a message then costs two hash lookups and a short list scan, with no query. This fits [#116](https://github.com/runelink-org/runelink/issues/116), which moves message authorization into the channel actor.
- Reads use the same state through its read lock, replacing the membership queries in `DbFacts`. One function then decides access everywhere, instead of one in Rust and another in SQL. The cost is that a read can briefly wait for a server change to commit. The first read after a restart also loads the server's state.
- Channel actors hold the read lock until their message is fanned out, and access changes take the write lock. So once an access change commits, no later message goes to someone who lost access.

### What needs filtering

- **Requests:** channel lists, thread lists, read position summaries, and later search (#34, #183) and catch-up ([#88](https://github.com/runelink-org/runelink/issues/88)). Requests for one unreadable channel, thread, or message fail as not found.
- **Updates:** channels, threads, messages, and typing, including the typing state sent when a client or host connects.
- **Read positions** given to new members, which only cover channels they can read.

## Fan-out

Locally, a channel's updates go to the members who can read it. `OwnerState::targets` already goes through every member for each message, so filtering adds little.

For peer hosts, the federation update envelope gains `audience`: the names of the receiving host's users who may see the update.

- It is absent when the channel's `read` list contains `member`, and then means every member, as today.
- Hosts with no readers get nothing.
- `readable_channels_changed` always names its audience, since it is only for the affected users.
- The home host sends the update only to users who are both in the audience and in its cached members, so an owning host can't use it to reach anyone else ([#79](https://github.com/runelink-org/runelink/issues/79)).
- The home host keeps no permission data. The one addition is the audience beside each channel's cached typing state, which it sends to users who connect later.

### Does it hold up?

- **Bandwidth:** a name takes about 15 bytes of JSON. The worst case is a large server that hides most channels behind a "verified" role. With 2,000 readers on one home host, each message to that host grows from about 0.6 KB to 30 KB. If 200 of them are online, that home host already sends out 120 KB for the message, so the names add about a quarter to the total. At one message per second it is 30 KB/s to that host. These are estimates, not measurements.
- **If that becomes a problem:** give each distinct audience an ID, and send its names only the first time a connection uses it. A changed audience gets a new ID, so nothing goes stale. This isn't worth building now.
- **What a home host learns:** which of its own users can read a channel, which it needs in order to deliver, and nothing about other hosts' readers. It also relays role titles, lists, and members' roles, which every member can see.
- **Failures:** a home host that misses updates can't leak restricted channels, because each of their updates carries its own audience. Other channels name nobody, so they rely on the lists of members that start each connection between hosts, which make home hosts forget members who were removed. With mirrored permissions, a missed change would keep sending private messages to someone who lost access.

I recommend naming the audience.

## When access changes

Access changes when an admin edits a list, a member's roles, or the server's roles, or when a channel moves. The server actor compares the channels each distinct set of roles can read before and after, then sends:

1. The normal update for what changed. When a category's lists change, that includes the channels beneath it, since they carry the lists they inherit.
2. `readable_channels_changed` to each user whose readable channels changed. Their clients refetch the server's channels, threads, and read positions, and drop what is no longer there.

One signal covers gaining and losing access, so there are no separate cases to handle.

- **Read positions and thread memberships are kept** when access is lost, but not shown. A mistaken edit then doesn't wipe everyone's place, and regaining access restores both.
- **Giving a member a role** starts them at the latest message in the channels it opens, as joining a server does. Channels opened by a list change show as unread instead, to avoid writing positions for every member.
- **Open channels and threads** close when the refetch no longer includes them. Clients also drop their cached messages. This is a courtesy, since a client can always keep what it already received.
- **Home hosts** cache no channels or messages, so they have nothing to remove.
- **Disconnected clients** refetch when they reconnect, as they do now. Catch-up (#88) must check access when it is requested, not when the update happened.

A list change in a large server makes many clients refetch at once. It is rare, and clients can add a short random delay.

## Protocol and SDK changes

- **`ServerWithChannels`** gains `access`: the server's roles and lists.
- **`ServerChannel`** gains `access`, its own lists, and `inherited_access`, the nearest lists from its categories. Both are omitted when empty. Clients resolve a permission as own, then inherited, then the server's, without needing categories they can't see.
- **`PUT /servers/{host}/{id}/access`** replaces the server's roles and lists together, guarded by the server's `updated_at`. This avoids separate requests for creating, editing, and deleting roles, and sets up a server's roles in one request.
- **Creating and updating channels** accept `access`, for admins only.
- **Memberships** gain `role_ids`. Admins set them with the member PATCH from [#170](https://github.com/runelink-org/runelink/issues/170).
- **New updates:** `server_access_updated`, with the roles and lists, and `readable_channels_changed`.
- **The federation envelope** gains `audience`. Every capability that can carry it needs a new version, because an older home host would ignore it and send restricted updates to everyone.
- **Both SDKs** get the types, requests, and updates, plus one `can(permission)` helper so that clients don't each write the rule.

An example channel with its own `send` list, in a category with its own `read` list:

```json
{
  "title": "mod-news",
  "access": { "send": ["0194c0de-…"] },
  "inherited_access": { "read": ["0194c0de-…", "0194c0df-…"] }
}
```

## Related work

- **Bots and scoped subscriptions ([#48](https://github.com/runelink-org/runelink/issues/48)):** bots are ordinary members with roles. A subscription only narrows what they get: an update is sent if the bot can read the channel and subscribed to it. Subscribing to an unreadable channel fails, and losing access ends the subscription. All #48 intents within a channel need only `read`. The home host applies subscriptions, so the owning host doesn't need to know about them. Acting on behalf of a user is separate, and would be limited to what that user can do.
- **Invitations (#36):** an invitation may carry roles only if an admin creates it. Otherwise, inviting would be a way to grant access.
- **Ownership ([#35](https://github.com/runelink-org/runelink/issues/35)):** only admins can fix access, so losing the last one matters more. Refusing to remove or demote the last admin is a small check in the server actor.
- **Mentions ([#42](https://github.com/runelink-org/runelink/issues/42)):** role mentions can use role IDs, and should only notify users who can read the channel.
- **Members pane ([runelink-demo-web#14](https://github.com/runelink-org/runelink-demo-web/issues/14)):** the SDK helper works for any member, so the client can filter the pane itself.

## Implementation steps

Sizes are rough changed lines, including tests. Read marks (#195) and forums (#196) should land first, since they change the same files. #116 helps but isn't required.

| Step | Work | Lines |
| --- | --- | --- |
| 1 | Shared types and the function that resolves lists, with tests for the rules above | 250 |
| 2 | Migration, state in the actors, and every server check moved to the four permissions, with no change in behavior | 600 |
| 3 | Filtered requests and read positions | 250 |
| 4 | Filtered fan-out: local, `audience`, and typing | 350 |
| 5 | Changing access: the PUT, channel lists, member roles, and `readable_channels_changed` | 450 |
| 6 | Rust client and CLI commands | 300 |
| 7 | JS SDK, and the demo: refetching, showing channels at the root, and hiding actions the user can't take | 400 |
| 8 | Demo settings for roles and lists, and the members pane | 700 |

Access can't be restricted until step 5, so no earlier step can leak a restricted channel. **Steps 1 to 6 unblock the harness**, which uses the Rust client. Step 7 should ship in the same release so that the demo handles restricted channels correctly. Step 8 can wait, with roles managed through the CLI.

## Open questions

1. **Are replaced lists right, rather than allow and deny for each role?** I recommend lists. The main cost is that a channel with its own list stops following changes above it.
2. **Can changing roles and lists stay admin-only for now?** I recommend yes. It removes role ranking and every way to escalate access, but moderators can't assign roles.
3. **Should member lists require membership?** They are public today, even without signing in, and would now show each member's roles. I recommend requiring it as part of this work.
4. **Is one `send` permission enough?** It covers messages, thread replies, and starting threads and posts. Splitting out starting threads later is easy, so I recommend waiting for a need.
5. **Can the built-in roles stay fixed?** `member` and `admin` couldn't be renamed or given a color. Custom roles could get a color in step 8.

## Rejected alternatives

- **Allow and deny per role, with the nearest setting winning for each role.** It can add one role without copying a list. But a role with server-wide `read` would see every private channel that doesn't deny it, so adding a role could quietly expose channels.
- **Children can only narrow `read`.** Categories would always be visible, but the responder would then need access to the whole Tools category, and every other tool channel would have to shut it out.
- **Tables for roles, member roles, and lists.** They add foreign keys, but also joins, several requests and updates, and a way to store "replaced with an empty list". The server actor already checks and orders every change.
- **`member` and `admin` as ordinary role rows.** This is more uniform and would allow renaming them, but it needs a backfill, changes every membership, and makes clients look up a role to know who is an admin.
- **Home hosts mirror permissions.** This sends the least data per message, but repeats the rules on every peer and leaks when an update is missed.
- **Naming who is excluded from an update, when that is shorter.** A stale cached member who isn't named would receive restricted messages.
- **Separate updates for each channel gained or lost.** Clients would still have to fetch the threads and read positions of each new channel.
