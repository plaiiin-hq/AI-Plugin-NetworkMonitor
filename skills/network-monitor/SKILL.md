---
name: network-monitor
description: Use when the question is about the network traffic of the Mac you are working on: which apps connect to which servers, who connects in, where a server is, what is on the local network, the route to a server, who signed an app, or why an app shows as "Not readable". Also when the network-monitor server does not answer, or answers that the filter is not ready. Covers the tools of plaiiin Network Monitor, the access setting that decides what they may do, and what the app cannot do (it observes, it does not block).
---

# The network traffic of the Mac you are working on

plaiiin Network Monitor shows which apps connect to which servers, and who connects in, across the whole Mac. This
plugin reaches the running app over MCP on a Unix socket. The app answers from the person's own Mac and sends nothing
anywhere itself; what a tool returns (app names, addresses, host names, program paths) goes into this conversation like
anything else you read.

**It observes only.** No tool blocks, closes or changes a connection.

## Before anything else

| check | how | when it fails |
|---|---|---|
| the server answers | any call | the person turns access on: menu bar ▸ **Assistant** ▸ Read only, or Read and change. Off means no socket at all |
| traffic can arrive | `status` ▸ `readiness` | not `ready` (`readinessMessage` says why): the app's window shows the setup steps. Approving the network extension is a click in System Settings that only the person can make |
| a change is allowed | `status` ▸ `assistantAccess` (`read` or `full`) | Read only refuses every change and names the setting. Ask the person; do not work around it |

The app must be running. If nothing answers although access is on, ask the person to open plaiiin Network Monitor.

## Reading the traffic

| tool | gives |
|---|---|
| `status` | readiness, access, counts, whether routes are traced |
| `list_apps` | every app with connections, who signed it, its group |
| `list_flows` | the connections: app, remote address and port, host name, direction, bytes, open or closed |
| `list_places` | where the servers are (city, country), from an offline database |
| `list_networks`, `lan_rail` | this Mac's local networks and the devices on them |
| `route_tree` | the traced routes from this Mac to the servers (only when the person turned tracing on) |
| `lane_graph_summary` | the picture the window draws: apps, addresses, hosts, domains and their lines |
| `get_details` | everything the app knows about one app, host, place or hop |
| `list_watched_regions` | the countries the person wants to be warned about, and which of them are connected now |
| `list_access` | the apps whose signature could not be read, and every other app of the session with who signed it |

## Changing what the window shows (Read and change only)

| tool | does |
|---|---|
| `set_filter`, `clear_filter`, `get_filter` | narrow the window to apps, signers, ports, hosts, a direction |
| `set_views`, `set_view_mode`, `get_views` | globe, log, lanes, list, route on or off; acts on the frontmost window or on `window` |
| `set_focus`, `show_details` | light one app, host or place and open its details |
| `set_map`, `set_appearance`, `set_theme` | the globe's view, dark or light, the colour theme |
| `set_watched_regions` | tick or untick watched countries |
| `open_settings`, `show_access` | open Settings on a tab; `show_access` opens Apps with one app marked |

These change the person's own window while they may be looking at it. Do it when they asked for it, say what you
changed, and put a filter back when you are done.

## "Not readable" apps

macOS does not let the app look at programs in the person's home folder, so it cannot say who signed them. The cure is
a grant: Settings ▸ Apps ▸ **Grant…** on the app's row opens the system's open dialog at the app's folder. The pick in
that dialog is the person's; no tool can make it. `show_access` brings them to the right place.

## What it refuses, and what that means

- No answer at all: access is Off, the app is not running or not installed, or it is an older version than this plugin needs (the person updates the app).
- "Read only": the person allowed reading, not changes.
- A wrong value for `direction`, `where` or `protocol`: the refusal lists the allowed ones. A field the tool does not know is ignored, so read the returned filter to see what was set.
- A place for an address: the country and city come from an offline database. A VPN or a content network can show another place than the real one. Say so when it matters.
