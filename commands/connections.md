---
description: Say which apps on this Mac are talking to the network right now
---

Answer from plaiiin Network Monitor: **$ARGUMENTS** (nothing given: an overview).

1. `status` first. If the filter is not ready (`readiness`) or the server does not answer, say what the skill says to do; do not guess at traffic.
2. `list_apps` for who is talking, `list_flows` (with a filter when an app, host or port was named) for the connections, `list_places` for where the servers are.
3. Answer in a short table: app, who signed it, servers, direction. Name anything unsigned or not readable, and any inbound connection.

Read only: do not change the window's filter or views unless the person asked for that.
