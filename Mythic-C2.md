# Mythic C2

The [[Execute]] tab can connect to a [Mythic](https://github.com/MythicMeta/Mythic) server and drive its callbacks from the Joro UI, as an alternative to deployed web shells or [[Sliver-C2]].

Tested against Mythic 3.3 and later. Mythic's GraphQL schema changes between major versions, so older or newer servers may behave differently.

## Connecting

Open the [[Execute]] tab and switch to Mythic mode. Fill in:

- **Server URL**: the Mythic web interface, for example `https://10.0.0.5:7443`.
- Either an **API Token** from your Mythic operator settings, or a **Username** and **Password**.

An API token takes precedence when both are supplied. Joro accepts Mythic's self-signed certificate, which is the default for a stock deployment.

Credentials are held in memory for the life of the connection and wiped on disconnect. Nothing is written to a configuration file, and there are no command-line flags for any of this.

## Selecting a callback

Run `callbacks` to list active callbacks with their ID, payload type, user, host, OS, and IP. Then `use <id>` to select one — the prompt changes to show the payload type and host you are driving.

New callbacks appear in the UI as they check in, and are drawn in the **Network Graph** widget on the [[Dashboard]].

## What you can do

These commands are handled by Joro:

| Command | Behavior |
|---|---|
| `callbacks`, `sessions` | List active callbacks. |
| `use <id>` | Select a callback to drive. |
| `background`, `bg` | Deselect the current callback. |
| `tasks` | Show recent tasks for the selected callback with their status. |
| `download <path>` | Task the agent to fetch a file, then stream it to your browser. |
| `upload <path>` | Pick a local file and push it to the target. |
| `help` | List these commands plus the agent's own loaded commands. |
| `clear` | Clear the terminal. |
| `exit`, `quit` | Disconnect. |

**Anything else you type is issued as a Mythic task against the selected callback**, and its output is returned to the terminal. Joro does not maintain a list of supported agent commands, so whatever the agent supports works — an Apollo callback takes Apollo commands, a Poseidon callback takes Poseidon commands. `help` reflects this: it queries the selected callback for its actual loaded commands rather than printing a fixed list.

Payload generation and agent installation are not exposed here. Those are server-side `mythic-cli` operations — build your payloads in Mythic, then drive the resulting callbacks from Joro.

## Disconnecting

Click disconnect to drop the connection and clear the stored credentials. Callbacks are unaffected and keep checking in to Mythic; reconnect whenever you want to pick them up again.
