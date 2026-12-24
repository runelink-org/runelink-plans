# T3 Code adapter

This plan covers talking to T3 Code's agents through Runelink ([#198](https://github.com/runelink-org/runelink/issues/198)). Shared terminology and architecture are defined in [Runelink architecture](architecture.md).

Nothing here is a confirmed decision yet. Research was done on 2026-12-24 against T3 Code `main` at `2ca367b`, its v0.1.17 release, and the `runelink-core` question channels branch at `16e2358`. Statements were checked in code or a source unless marked *(inferred)*. Nothing was run against a live T3 Code environment.

## Recommendations

| Question | Recommendation |
| --- | --- |
| Adapter host or client | **No adapter host at first.** Build a bridge: a small process beside T3 Code that signs in to an existing host as a bot user. |
| Integration surface | T3 Code's MCP server with its event stream. Not the app's private WebSocket API. |
| Mapping | One Runelink conversation per followed T3 thread. Private group DMs first, question threads once servers can be private. |
| Activity shown | Final replies, questions, and notices that the agent is blocked. No reasoning, tool calls, or command output. |
| Project bots | T3 Code has none today. Bind a DM to a long-lived coordinator thread, and swap in the real thing if it ships. |
| Who can start work | Only the owner. Others' messages wait for the owner to approve them. |
| Approvals | Shown in Runelink, answered in T3 Code. |
| Servers | One server for all of someone's work. A separate server for each project that has collaborators, since membership is per server. |

Three findings shape the rest:

- **The bridge needs no core changes if it uses DMs.** It only makes outbound connections, so it also avoids private networking ([#145](https://github.com/runelink-org/runelink/issues/145)) entirely.
- **Any server on a host can be read by anyone who can use that host** ([#36](https://github.com/runelink-org/runelink/issues/36)). Agent output must not go into server channels on `runelink.chat` until that is fixed.
- **T3 Code can't limit a credential to some projects.** The bridge's credential can read every thread in the environment, so the bridge itself must enforce which projects are exposed.

## Is an adapter host needed?

Not for a first version. This departs from #198, which assumes one.

| | Bridge (client) | Adapter host (fork) |
| --- | --- | --- |
| Networking | Outbound only | Peers must reach it to fetch its keys |
| Works from a laptop or home machine | Yes, on any host | Only with a public address or #145 |
| Code to maintain | One small Rust program on `runelink-client` | A fork of `runelink-server` with its database |
| Bot users | One account each, created on the host | As many as it likes, such as one per project |
| History | Copies of the messages it posts | Could load T3 threads on demand, with [#32](https://github.com/runelink-org/runelink/issues/32) |
| When it is offline | Conversations stay readable | Channels it owns are unavailable |

Build the host when at least one of these matters: a user per project or agent without provisioning accounts, showing T3 history without copying it, or custom capabilities. A host doesn't keep content private from people's home hosts, since clients read everything through them.

Keep the T3 Code half (events, sending, state) in its own crate so an adapter host can reuse it.

## Integration surface

| Surface | Status | Authentication | Events and resuming | Use |
| --- | --- | --- | --- | --- |
| **MCP at `/mcp`** | Documented for outside agents | OAuth, approved by a person, with a permission ceiling. Lasts 30 days, with no refresh token. | Poll, stream, or webhook, with a cursor | **Main surface** |
| **`t3 thread` CLI** | Documented | None beyond being the same OS user. Always full access. | None. `--wait` blocks. | Prototype and fallback |
| **WebSocket and HTTP API** | Used by T3 Code's own clients. Unpublished packages, and no stability promise found. | Pairing code, then a scoped session. No permission ceiling. | Full thread stream, resumed by sequence number | Later, only for approvals or live activity |
| **Scheduled task webhooks** | Documented, needs T3 Connect | Signature | Inbound only, with no reply | Not needed |

The wire format does change between releases: `main` already has an event log ID in its cursors that v0.1.17 lacks.

**MCP details**

- Events cover a run settling (`thread.run_settled`), needing or getting input (`thread.needs_input`, `thread.input_resolved`), and pull request updates. They can be filtered by project or thread, and subagents are left out by default.
- The server keeps only the latest 1,000 events, in memory. After T3 Code restarts, or when a cursor is too old, the read says it was `truncated`. The bridge must then list its followed threads and compare them with its own state.
- `t3_thread_launch` and `t3_thread_send` take a `clientRequestId`, so they can be retried safely.
- OAuth works only over HTTPS or localhost. A bridge on the same machine uses localhost.
- Someone must approve the bridge again every 30 days. It should send the owner a DM a few days before.

**Resuming without losing or repeating messages**

- The bridge keeps a small SQLite database: the T3 thread for each conversation, the last Runelink message handled, the event cursor, and pending confirmations.
- From Runelink to T3: after reconnecting, page through messages after the last one handled. Use the Runelink message ID as the `clientRequestId`.
- From T3 to Runelink: derive the message's `idempotency_key` from the run or request ID.

## Mapping

| T3 Code | Runelink, first version | Later |
| --- | --- | --- |
| Environment (a machine) | A label in messages and metadata | The same |
| Project | An allowlist entry in the bridge's config | A question channel, in a category if it needs more channels |
| Thread | A group DM titled after the thread, with the bot and the owner | A question thread |
| Coordinator thread | The one-to-one DM with the bot | The project bot's DM, or a text channel |
| Prompt sent from Runelink | The owner's message | The same |
| Prompt sent in T3 Code | A short quoted line, so replies make sense | The same |
| Run | Its final reply as one message | The same, plus typing while it runs |
| Subagents, tool calls, reasoning | Not shown | One edited status message, if it proves useful |
| Question from the agent | A message listing the choices | Buttons, if Runelink gets them |
| Approval | A notice with a link to T3 Code | Owner can answer |
| Pull request links | Plain links | The same, plus metadata |
| Attachments | A note naming the file | Real attachments ([#9](https://github.com/runelink-org/runelink/issues/9)) |
| Settled thread | Nothing | An archived thread, both ways |

- **Group DMs work today with two members.** A thread's title fits, only members can read them through the API, and the owner can add someone to share one. They can't be archived, so follow threads by request instead of mirroring all of them.
- **Question threads are the better fit later.** They have titles, archiving, metadata, and per-thread notifications.
- **IDs go in message metadata:** environment, project, thread, run, and request. Other agents can then use T3 Code directly if they have access.
- **Don't copy activity.** It is noisy and often contains secrets or file contents. T3 Code also has an option to delete old tool calls, so its details can't be relied on later.

## Project bots upstream

- **Merged:** the pieces of an orchestrator. Agents can start, message, and wait on other threads, delegate tasks, run on a schedule, and reach linked environments ([#2829](https://github.com/pingdotgg/t3code/pull/2829), [#16655](https://github.com/pingdotgg/t3code/pull/16655)). Any long-lived thread can act as a project's coordinator today.
- **Proposed by maintainers:**
    - "Home", an agent that manages threads across machines ([#15975](https://github.com/pingdotgg/t3code/pull/15975)), was closed unmerged on 2026-11-20. A maintainer said parts were being rebuilt on current primitives.
    - An open draft lets agents hear back when a thread they started settles ([#52287](https://github.com/pingdotgg/t3code/pull/52287)). This would make coordinator threads much better.
- **Requested by the community:** persistent bots ([discussion #41423](https://github.com/pingdotgg/t3code/discussions/41423)) and similar ideas. I found no maintainer commitment. Several "bots" pull requests came from forks and were closed, and a maintainer said on [#57900](https://github.com/pingdotgg/t3code/pull/57900) that those screens "aren't present in upstream T3 Code".
- **Guessed:** that official project bots will ship, and whether they will be threads, users, or something else.

**Decision:** a Runelink bot is configured with a T3 thread ID. If upstream bots arrive, only that binding changes.

Start with one bot user for each T3 Code owner. A bot user per project is clearer in a shared server, but each needs its own account and credentials.

## Messages and control

| The owner's message | Effect |
| --- | --- |
| In a new conversation, such as `/new <project> <prompt>` | Launches a thread |
| In an idle thread | Starts a run |
| While a run is active | Queued by default. `/steer` adds it to the active run. |
| As a Runelink reply to a pending question | Answers that question |
| `/stop` | Interrupts the run |
| `/follow <thread>` | Creates the conversation for an existing thread |

- **Queue by default** because chat messages are often sent without seeing what the agent is doing. It never disturbs a run.
- T3 Code refuses to steer from MCP while the agent waits on a question. The bridge should say so and point to the question.
- Acknowledge every message, such as with "queued" or "started". Silence looks like a broken bridge.

**Approvals**

- MCP can answer an agent's questions but not its permission requests. Support for approvals was merged and then reverted the same day because it widened what MCP clients may do ([#15464](https://github.com/pingdotgg/t3code/pull/15464), [#22152](https://github.com/pingdotgg/t3code/pull/22152)). A request for a way to approve from chat is open ([discussion #40828](https://github.com/pingdotgg/t3code/discussions/40828)).
- The only other way is `runtime-request.respond` on the private WebSocket. It needs a credential with no permission ceiling, which would undo the main safety limit of the bridge.
- If this is added later, accept only the owner, only a reply to the exact request, and only a fixed command. Never interpret free text as approval.

## Permissions and prompt injection

Agents run as the owner's OS user. T3 Code's docs are clear that a project isn't a sandbox, and new threads default to full access. A message that starts a run should be treated as **running code on the owner's machine**.

| Who | Default |
| --- | --- |
| Owner, by exact `UserRef` | Start, queue, steer, stop, and answer questions |
| Listed collaborators | Read, and suggest messages. The owner confirms before the agent sees one. |
| Other agents | The same as collaborators, even when the owner runs them |
| Anyone else | Ignored |

T3 Code's own [guest links](https://github.com/pingdotgg/t3code/blob/main/docs/user/guest-links.md) work the same way: guest messages wait for the owner.

- **Permission ceiling:** cap the bridge's credential at Auto while only the owner uses it, and at Auto-accept edits once collaborators can suggest messages. Never use Full access. In Auto, the provider reviews actions and asks only about risky ones. The lower modes ask about most commands, and each of those stops the agent until the owner opens T3 Code. A capped credential can only send to threads at or below its cap, so it can't drive existing full-access threads. It can still read them.
- **Projects:** denied unless listed in the bridge's config. Check on every read and every event, since T3 Code won't.
- **Prompt injection:**
    - Send the agent only the approved message, never surrounding channel history.
    - Mark a collaborator's text as quoted from that person. Labels help the model but aren't a security boundary; the ceiling and the owner's confirmation are.
    - The owner should see the exact text they are confirming. Editing the message afterwards must not change what is sent.
- **Loops:** ignore the bridge's own messages, and limit how many runs agents' messages can cause without a person in between.
- **Leaks:** a final reply can still contain secrets. If someone who isn't listed joins a conversation, stop posting there until the owner confirms. Any group DM member can add another.
- **Trust in hosts:** the bot's host and the owner's home host can read these messages. The owner's home host could also send one as the owner. Whoever operates it can therefore run code on the owner's machine, up to the ceiling.

## Where it runs

- **One machine:** the bridge runs beside T3 Code and connects to it on localhost.
- **Several machines:** run one bridge on an always-on machine. Its T3 Code environment can link to the others, and the MCP tools take an `environmentId`. Two limits:
    - Below Full access, linked work is limited to threads the credential started.
    - Events come only from the environment the bridge is attached to *(inferred)*. For live updates, connect to each environment's `/mcp`, which needs HTTPS such as Tailscale Serve.
- One bridge can use one bot user for all machines. Two bridges must not share a bot user, or both would handle each message.

## Private networks

Only an adapter host needs this section. The bridge doesn't.

`PeerPolicy` (`runelink-server/src/peer_policy.rs`) decides once at startup. If the host's own name resolves only to non-public addresses, it may contact any address. Otherwise it may contact only public ones. `100.64.0.0/10`, the range Tailscale uses, already counts as non-public. So do Tailscale's IPv6 addresses, as part of `fc00::/7`.

| Setup | Today |
| --- | --- |
| Both hosts use tailnet names | Works *(inferred from code)*, if both use the same scheme and MagicDNS is up at startup |
| `runelink.chat` and an adapter on a tailnet | Refused. `runelink.chat` would also have to join the tailnet. |
| An adapter published with Tailscale Funnel | Reachable, but only on port 443, 8443, or 10000, so its host name must include that port |

What #145 needs for Tailscale:

1. **An allowlist of private peers** in `HostConfig`, by host name and optionally address range. A public host then allows one tailnet peer without opening its whole private network. Checking the name alone isn't enough: the resolved address must also be in the allowed range.
2. **An explicit policy setting** instead of only guessing from DNS. Two cases go wrong today:
    - If MagicDNS isn't up when the host starts, it stays public-only until it is restarted.
    - A Funnel host's name can resolve to its tailnet address on its own machine *(inferred)*. It would then allow any private address while being open to the public.
3. **The same check everywhere.** The policy is applied in `jwks_resolver.rs`, `ops/federation.rs`, `ws/federation_manager.rs`, and the HTTP client's resolver in `main.rs`. All four need the peer's name, not only its address.

**A better option for adapters:** let a host's config pin a peer's public key. Today an adapter that connects outward still fails, because the other host must fetch its keys from its address. With a pinned key, the adapter keeps one outbound connection open and both sides use it. It needs no tailnet, public address, or Funnel. Hosts already reuse an open connection in either direction.

## What the adapter needs from core

The first version, in DMs, needs **nothing**. The rest is ordered by how much it blocks. Paths are in `runelink-server/src/` unless noted.

| Need | Today | Change | Blocks |
| --- | --- | --- | --- |
| **1. Private servers** | `ops/memberships.rs`, `auth::upsert_base` lets any user join any server. `ops/servers.rs::get_all` lists every server without authentication. | [#36](https://github.com/runelink-org/runelink/issues/36): invites, and private servers hidden from others | Any use of server channels |
| **2. Adding people to a thread** | `ops/threads.rs::join` only lets users join themselves, and replies notify only those who joined. A bot can't bring the owner into a thread it opens. | Let a thread's creator add members of the server, or have mentions do it ([#42](https://github.com/runelink-org/runelink/issues/42)) | Question threads |
| **3. Channel permissions** | `ServerRole` has only `Member` and `Admin`. Any member can post anywhere. | [#31](https://github.com/runelink-org/runelink/issues/31): who can read, post, and open threads per channel | Collaborators. The bridge can ignore people meanwhile. |
| **4. Catching up** | Clients refetch after reconnecting. Edits and deletes made meanwhile are missed, and a dead connection isn't noticed. | [#88](https://github.com/runelink-org/runelink/issues/88), and [#150](https://github.com/runelink-org/runelink/issues/150) in `runelink-client/src/ws/` | Reliability |
| **5. Bot accounts** | A bot is a normal account with a password, and nothing marks it as a bot. | Scoped tokens the owner can revoke, and a bot marker with display names on `User` ([#20](https://github.com/runelink-org/runelink/issues/20)). No issue covers the tokens; [#41](https://github.com/runelink-org/runelink/issues/41), on managing clients, is closest. | Offering this to others |
| **6. Choices on a message** | Metadata can describe choices, but no client shows them and nothing records an answer. | A small standard for a message with choices, where the host records who chose what. No issue exists that I found. Reactions ([#43](https://github.com/runelink-org/runelink/issues/43)) could stand in. | Comfortable questions and confirmations |
| **7. Content** | No attachments, and no Markdown in the web client. | [#9](https://github.com/runelink-org/runelink/issues/9), and Markdown in `runelink-demo-web` | Readable agent output |
| **8. Fewer updates** | A connection gets updates for everything its user can see. | Scoped subscriptions ([#48](https://github.com/runelink-org/runelink/issues/48)) | Efficiency only |

Only for an adapter host:

| Need | Change |
| --- | --- |
| **9. Reaching a host without a public address** | Pinned peer keys, in `jwks_resolver.rs` and `HostConfig`. Otherwise the #145 allowlist above. |
| **10. Acting on messages before they're stored** | Extension points in `ops` ([#89](https://github.com/runelink-org/runelink/issues/89)), and `runelink-server` split into a library and a binary |
| **11. Limiting who can use the host** | Settings for signup, listing users, and creating DMs or servers. Related to [#44](https://github.com/runelink-org/runelink/issues/44). |
| **12. T3 Code as storage** | The composable data layer ([#32](https://github.com/runelink-org/runelink/issues/32)). Useful but not required, since an adapter can copy messages. |

- **Smaller gap:** creating a DM channel has no idempotency key, so a crash at the wrong moment can leave a duplicate.
- **Not needed:** imported timestamps, shared read state, or external users.
- **Shared with other adapters:** the [email](email-adapter.md) and [Signal](signal-adapter.md) plans also need items 1 or 11, display names, attachments, and extension points.

## Phases

0. **Prototype:** a script using `t3 thread` and the `rune` CLI, for one thread and one DM. Check that talking to an agent this way is useful before building more.
1. **Smallest useful version:** the bridge, for the owner only, in DMs on an existing host. `/new`, `/follow`, `/stop`, and `/steer`, final replies, questions, and blocked notices. One machine, listed projects, capped credential. Needs nothing from core.
2. **A private server:** a question channel per project, thread titles and archiving in sync with T3 Code, and a DM bound to a coordinator thread. Needs core items 1 and 2.
3. **Collaborators and other agents:** suggestions the owner confirms, a server per shared project, several machines. Needs items 3 and 5, and is better with 6.
4. **Decide separately:** approvals from Runelink, live activity, upstream project bots, and an adapter host.

## Open questions

1. **Is a bridge acceptable instead of an adapter host at first?** It is much smaller, but #198 and the architecture describe adapters as hosts.
2. **Which host should hold these conversations?** `runelink.chat` is easiest. Your own private host keeps agent output on your machine, but only if your account is on that host too.
3. **Should a message during a run queue or steer by default?** I suggest queue. T3 Code's own default from MCP is automatic.
4. **What permission ceiling do you want?** I suggest Auto for you alone. Lower modes will often stop and wait for you in T3 Code. Any cap means your existing full-access threads can be read from Runelink but not messaged.
5. **Should approvals ever be answered from Runelink?** Today that means relying on T3 Code's private API with an uncapped credential. Waiting for an upstream answer is safer.
6. **Pinned keys or tailnets for private hosts?** Pinned keys would suit every adapter run at home, and might replace much of #145.
7. **Do you know more about upstream project bots than is public?** I found nothing merged or announced. If they are close, phase 2's coordinator thread may not be worth much work.

## What wasn't tested

- No MCP client was connected to T3 Code. The OAuth flow, event stream, and truncation behavior come from code and docs.
- No Tailscale setup was tried. The federation behavior comes from reading `PeerPolicy` and Tailscale's docs.
- Third-party bridges for Slack, Discord, and Telegram exist, such as [t3-bridge](https://github.com/rizaardiyanto1412/t3-bridge) and [sidekick](https://github.com/lilong7676/sidekick). Their code wasn't read, and is worth a look before phase 1.

## Sources

- T3 Code ([repository](https://github.com/pingdotgg/t3code), MIT license), at commit [`2ca367b`](https://github.com/pingdotgg/t3code/tree/2ca367bff85e59f778f6c581af2f5358d63bc9f1):
    - Docs: [outside agents](https://github.com/pingdotgg/t3code/blob/2ca367bff85e59f778f6c581af2f5358d63bc9f1/docs/user/outside-agents.md), [permission modes](https://github.com/pingdotgg/t3code/blob/2ca367bff85e59f778f6c581af2f5358d63bc9f1/docs/user/permission-modes.md), [guest links](https://github.com/pingdotgg/t3code/blob/2ca367bff85e59f778f6c581af2f5358d63bc9f1/docs/user/guest-links.md), [remote access](https://github.com/pingdotgg/t3code/blob/2ca367bff85e59f778f6c581af2f5358d63bc9f1/docs/user/remote-access.md), [environment authentication](https://github.com/pingdotgg/t3code/blob/2ca367bff85e59f778f6c581af2f5358d63bc9f1/docs/internals/04_environment-auth.md)
    - Code: [`milestones.ts`](https://github.com/pingdotgg/t3code/blob/2ca367bff85e59f778f6c581af2f5358d63bc9f1/packages/contracts/src/milestones.ts), [`MilestoneHub.ts`](https://github.com/pingdotgg/t3code/blob/2ca367bff85e59f778f6c581af2f5358d63bc9f1/apps/server/src/milestones/MilestoneHub.ts), [`orchestratorMcp.ts`](https://github.com/pingdotgg/t3code/blob/2ca367bff85e59f778f6c581af2f5358d63bc9f1/packages/contracts/src/orchestratorMcp.ts), [`orchestrationV2.ts`](https://github.com/pingdotgg/t3code/blob/2ca367bff85e59f778f6c581af2f5358d63bc9f1/packages/contracts/src/orchestrationV2.ts)
    - Events: [#40774](https://github.com/pingdotgg/t3code/pull/40774). Linked environments: [#16655](https://github.com/pingdotgg/t3code/pull/16655), [#16684](https://github.com/pingdotgg/t3code/pull/16684), [#16719](https://github.com/pingdotgg/t3code/pull/16719)
    - Permission ceilings for paired sessions, closed as not planned: [#50933](https://github.com/pingdotgg/t3code/issues/50933). A designated orchestrator role, also closed: [#58087](https://github.com/pingdotgg/t3code/issues/58087)
    - Other bot requests: discussions [#24793](https://github.com/pingdotgg/t3code/discussions/24793), [#28959](https://github.com/pingdotgg/t3code/discussions/28959)
- Tailscale docs: [IP addresses](https://tailscale.com/docs/concepts/tailscale-ip-addresses), [MagicDNS](https://tailscale.com/docs/features/magicdns), [Serve](https://tailscale.com/docs/features/tailscale-serve), [Funnel](https://tailscale.com/docs/features/tailscale-funnel)
- Runelink: `runelink-server/src/` files named above, `runelink-types/src/{host,message,thread,dm_channel,metadata}.rs`, `runelink-client/src/ws/mod.rs`, and issues [#89](https://github.com/runelink-org/runelink/issues/89), [#145](https://github.com/runelink-org/runelink/issues/145), [#179](https://github.com/runelink-org/runelink/issues/179), and [#185](https://github.com/runelink-org/runelink/issues/185)
