# Dashboard

The **Dashboard** is the landing tab when you open the Joro UI.

## Standalone use

In a plain proxy session (no team server connected), the Dashboard is a lightweight status page.

## With a team server

When your proxy is connected to a team server (see [[Team-Server]]), the Dashboard becomes a collaboration hub:

- **Network Graph**: a visual overview of active sessions and associations between systems.
- **Team Chat**: a shared chat channel visible to every connected operator. Messages stream in over WebSocket. The chat pane shows messages that arrive while you are connected; it does not fetch backlog on load, so long-lived context belongs in shared [[Notes]] rather than chat.
- **Active Users**: a sidebar listing every operator currently connected, keyed by nickname.

## Replaced by a plugin

A plugin of type `dashboard` can replace this page entirely with its own UI. See [[Plugins]].
