# Team Server

Team server mode adds multi-user collaboration on top of [[Listener-Mode]]. Operators on different workstations share a single callback listener, a persistent chat channel, shared notes, a feed of flagged requests, and publishable project configurations, and they can see who else is online.

## Starting a team server

Run the team server on a remote host (the same kind of host you would use for plain listener mode). If you built Joro on a different OS than the remote host, use `make build-all` (see [[Installation]]) to produce a Linux binary and copy it across.

```bash
./joro --listener --teamserver --domain callback.example.com --response-ip <remote-host-ip>
```

On startup, a 32-character hex authentication token is generated and printed to the console:

```
[TEAM] Auth token: a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6
DNS callback listener on :53
HTTP callback listener on :80
Callback API available at http://localhost:9090
```

Share this token with everyone you want to let onto the team server. Like regular listener mode, the team server is API-only; there is no web UI on the remote host.

## Joining from a proxy

Each operator runs `./joro` locally in proxy mode. On the **Settings** tab, open the **Project** category and fill in the **Team Server** card:

- **Listener URL**: `http://<teamserver-ip>:9090`
- **Team Token**: paste the token printed by the team server
- **Nickname**: the name other operators will see

Click **Save**.

The listener URL and team token fields are barred while streamer mode is on, here and on the first-run setup screen and the team server login prompt. Operator nicknames and any connection error the server returned are barred too. See [[Settings]].

## What becomes shared

Once connected:

- **Team Chat** is a shared channel with a persistent history.
- **Notes** gains a **Shared Notes** tab with collaborative notes organized by host (see [[Notes]]).
- **Interact** data (callback interactions and XSS Hunter fires) now comes from the team server's listener and is visible to everyone connected.
- **Flagged Requests** carries requests any operator has singled out for the team.
- **Team Configs** lets you publish a project configuration for others to load.
- **Active Users** lists every operator currently connected, with their status.

Team Chat and Active Users are dashboard widgets. If they are not on your [[Dashboard]], add them from **Settings** → **Appearance** → **Dashboard layout**.

## Flagged requests

Flagging shares a specific request and its response with everyone on the team. Flag one from:

- **[[History]]** — right-click a row or the detail pane and choose **Flag to team**.
- **[[Manipulate]]** — the **Flag** button in the HTTP editor toolbar.
- **Team Chat** — `/flag <seq> [note]`, using the sequence number from History. This is the only route that lets you attach a note.

Flagging both stores the artifact and posts a clickable chip into chat.

A flagged request carries **its own raw bytes**, not a reference into your local history, so a teammate on another machine opens the real request and response rather than a dead link. Large responses are truncated, and the viewer says so when they are.

Review flagged requests from the **Flagged Requests** dashboard widget or by clicking the chat chip. Either opens a read-only viewer showing the request and response, who flagged it, and any note. **Send to Manipulate** loads the raw request into the [[Manipulate]] tab so you can pick up where they left off. Deleting a flagged request removes it for everyone.

For sharing requests when there is no team server, see [[Dead-Drop]].

## Publishing project configurations

**Settings** → **Project** → **Team Configs** appears once a Listener URL is set.

**Publish to team** uploads your entire current project under a name you choose — scope, noise filter, Match & Replace, Custom Data, notes, highlights, history, detection rules and findings, and plugin state — and announces it in chat. Automation tokens are not part of a project and never travel with one, so publishing grants a teammate nothing on your instance — see [[Automation]].

Each published config is listed with its name, the project it came from, and who published it. **Load** writes a **new local project** and switches to it, keeping your own nickname. It will not overwrite an existing project of the same name; rename or remove yours first. Nothing is merged into the project you currently have open.

See [[Projects]] for how project files work locally.

## Collaboration requests

A collaboration request is the lightweight alternative to publishing a whole project. Send one with `/collab <note>` in chat. It shares only three things: your **Scope** rules, your **Match & Replace** rules, and your **Custom Data** items.

Recipients click the chip and get a diff of your rules against their own, category by category, then choose:

- **Merge into my current config** — add yours, keep theirs.
- **Save my project & load theirs** — save their work first, then take your rule sets.
- **Load theirs without saving** — take your rule sets, discard nothing else.
- **Keep my current configuration** — apply nothing.

A swap only ever touches those three rule sets. History, notes, highlights, and team settings are never modified.

## Chat and slash commands

Chat is a persistent server-side log. Joining replays the recent history in order, so context survives reloads and operators who join late still see what happened. Connect, disconnect, and nickname-change events are recorded server-side, so everyone sees the same log.

| Command | Behavior |
|---|---|
| `/help` | Show the command list. Local to you; nothing is sent to the team. |
| `/me <text>` | Send an action message, rendered as `* <you> <text>`. |
| `/slap <user>` | Slap someone with a large trout. |
| `/nick <name>` | Change your nickname. Rejected if the name is already in use. |
| `/flag <seq> [note]` | Flag the request with that History sequence number, with an optional note. |
| `/collab <note>` | Request collaboration, sharing your scope, Match & Replace, and Custom Data rules. |

## Presence

The **Active Users** widget lists connected operators. At the top, set your own status:

- **Online**
- **Away**
- **Do not disturb**
- **Appear offline** — hides you from the roster entirely

**Share project name** is off by default. Turn it on to show the name of your active project under your nickname on everyone else's roster, which is useful when the team is split across several engagements.

Presence is announced through the Team Chat widget. If that widget is not in your active dashboard layout, you are hidden from teammates and the status dropdown greys out to tell you so. See [[Dashboard]].

## Connection state

A coloured dot beside your nickname in the header shows the link to the team server: green connected, amber connecting, red disconnected, grey not configured. Hover for detail. Joro also raises a toast the moment an established connection drops, and the **Team Server** card in Settings carries a status row with the error text.

While the team server is unreachable, Joro skips its team polls rather than hanging on them, so the UI stays responsive and the rest of the proxy keeps working. It reconnects on its own when the server comes back.

## Changing your nickname

Update the **Nickname** field in Settings and save, or use `/nick`. Joro renames your entry in place; other operators see a "changed nickname" announcement rather than a disconnect/reconnect pair. If someone else already uses that nickname, the team server rejects the change and Joro restores your previous nickname.

## Disconnecting

Clear the team server fields in Settings and save to stop connecting. Your presence entry disappears from other operators within a couple of seconds.
