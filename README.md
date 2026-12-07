# plaiiin Network Monitor: Claude Code plugin

Ask Claude what your Mac is talking to. This plugin wires plaiiin Network Monitor into Claude Code, so an assistant
can answer from the running app: which apps connect to which servers, who connects in, and where those servers are.

```
/plugin marketplace add plaiiin-hq/AI-Plugin-NetworkMonitor
/plugin install plaiiin-network-monitor
```

Then: *"which apps are talking to the network right now?"*, *"what is connecting in?"*, *"where does Mail connect to?"*,
*"show only the unsigned apps"*.

## Codex

This repository is also a portable Codex plugin:

```
codex plugin marketplace add plaiiin-hq/AI-Plugin-NetworkMonitor
codex plugin add plaiiin-network-monitor@plaiiin-network-monitor
```

Codex uses the same `network-monitor` skill and local Unix-socket MCP connection as Claude Code.

## What you need

The app itself, plaiiin Network Monitor, running, and its assistant access turned on: menu bar ▸ **Assistant** ▸ Read only, or
Read and change. It is off until you turn it on, and off means the socket is not served at all.

## What it will not do

It observes. It cannot block, close or change a connection. With Read only it cannot change anything in the app
either. The app sends nothing anywhere: every answer comes from the app running on your Mac. What the assistant reads
from it (app names, addresses, host names) becomes part of your conversation with that assistant, like any file it reads.

## What it can do

| | |
|---|---|
| `list_apps`, `list_flows` | who is talking, to which address and port, in which direction |
| `list_places` | where the servers are, from an offline database |
| `list_networks`, `lan_rail` | your local networks and the devices on them |
| `route_tree` | the route to a server, when you turned tracing on |
| `set_filter`, `set_views` | narrow or rearrange the window, when you allowed changes |

Apache-2.0.
