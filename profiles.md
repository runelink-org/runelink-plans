# Profiles

This plan records the design of bios, server profiles ([#40](https://github.com/runelink-org/runelink/issues/40)), and the profiles that messages can show in place of their author's ([#267](https://github.com/runelink-org/runelink/issues/267)). The first user of the last is the [email bot](email-adapter.md). Shared terminology is defined in [Runelink architecture](architecture.md).

## Layers

Three layers show in front of a user. Each overrides the one before it.

| Layer | Belongs to | Overrides |
| --- | --- | --- |
| Account profile | A user, on their home host | Nothing |
| Server profile | A member of one server, on the server's host | Only the fields it has |
| Message profile | A server or group DM channel, on its host. Messages link to it | Every field |

- Each has a display name and a bio, and later a picture ([#18](https://github.com/runelink-org/runelink/issues/18)).
- **Message profiles have no fallback,** so nothing of the sender's own profiles shows through. One without a bio shows none.
- **The username never changes.** Nothing changes who a user is, so opening a message's profile always shows the real sender's username. Clients don't need to show it next to the name, as anyone can already copy a name with their display name.
- A message without a message profile shows its author's server profile mixed with their account's.

## Bios

- Plain text of up to 500 characters that can have line breaks.
- Anyone can see an account's bio for now. Only members can see a server profile's.
- Users and profiles leave their bio out where they are embedded, such as in messages and member lists. Clients load it when a profile is opened.

## Server profiles

Members change their own, and admins can't change others'. The membership has the profile, so changes arrive as changes to the membership. A profile whose fields are all cleared is deleted, as it is when its member leaves.

Messages don't embed their author's server profile. Clients that have the member list, such as the web client, look it up there. The CLI and MCP tools show the names of accounts on messages, and server profiles on members.

## Message profiles

A bot that copies messages from elsewhere shows who wrote them with these. Many messages can link to one, so its name, bio, and picture are stored once.

- **Only admins** of the server or group DM channel can create them, change them, and send messages with them, until there is a permission for it ([#31](https://github.com/runelink-org/runelink/issues/31)). One-to-one DM channels have no admins, so messages there can't have them. It doesn't matter whether the user is a bot.
- **A message's link can't change** after it is sent.
- **Changing a profile changes every message that links to it.** A bot that doesn't want that creates a new one instead. Whether to reuse profiles is up to each integration, so hosts don't match them to anything, such as an email address. A bot keeps the IDs of the ones it reuses.
- **Unused ones are deleted** once no message links to them and they haven't changed for an hour. Deleting a message removes its link.
- Names can have up to 256 characters, to fit an email address as well, while users' own can have 64.

## Displayed times

A message can also have a time to show in place of when it was sent, such as the date of an email. The same admins can set it, with or without a profile, and it can't change after sending. It can be any time, since the dates of emails are often wrong. Deleting a message clears it.

Clients show it in place of the real time, along with the date if it is on another day, and have both in the tooltip.

## What keeps using the real author and time

Permissions, editing, deleting, idempotency, order, paging, read positions, unread counts, and the web client's check for a user's own messages. Copied messages are therefore in the order they were sent, so an import should go from oldest to newest.

Forum cards say when a post was last active, which is also the real time of its latest message. Right after an import, every card says it was active today, though the order is right.

## Finding posts

The forum's author filter matches the name that a post shows: that of its first message's profile, or else the creator's name in the server. It always matches the creator's username too. Search ([#183](https://github.com/runelink-org/runelink/issues/183)) can decide this for messages when it is designed.
