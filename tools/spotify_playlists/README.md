# spotify_playlists

List your Spotify playlists or read playlist items.

## Install and configure

Copy this directory into your invokr toolbox root and enable Python toolbox execution.
See the kit README for runtime configuration. No pip packages are needed.
Create `.secrets.json` **inside this tool directory only** with `{"token":"YOUR_SCOPED_TOKEN"}`;
set mode `0600`. Provision a dedicated least-privilege token. Never place it in
arguments, environment variables, examples, git or another tool's directory.
Missing/expired credentials fail clearly; this tool does not refresh tokens.

Example arguments: `{"action": "list"}`.

The Hermes category supplies the tool intent; the linked Spotify reference supplies this adapter schema. Read-only. Private playlists require playlist-read-private; collaborative playlists may require playlist-read-collaborative. Uses the current /items endpoint, not deprecated /tracks. No playlist mutations.

## Permissions and limits

Network: HTTPS port 443 on `api.spotify.com` only. Public IPs only; DNS is validated then
pinned, TLS verified, redirects/proxies refused. No ambient credentials.
Approval is `ask`; workspace reads/writes disabled; no persistent scratch or state.
15-second invokr deadline, 12-second process alarm, 8-second socket timeout,
128 MiB declared memory, 64 KiB input, 2 MiB response and 30 KB serialized output cap.
Oversized responses fail; select a smaller page. No automatic pagination or retries.
Remote mutations are not retried after timeout because outcome may be unknown.
Runtime namespace and resource-limit caveats are documented in the kit README.

Returns only: playlist id, name and owner, or the name, uri, artists and album of each item.

Success: `{"result":"{\"data\":...}"}`; failure:
`{"error":"invalid_request: ..."}`. Provider errors omit response bodies.

## Source and scope

Hermes source: `toolsets.py:378-379 (Spotify tool names; provider plugin schemas are not present in the core tools directory)` at `56a41715dc3b8bf6f50a740ff9416c4036ef4259`.
Takes the named operation and its core argument intent; adapts it to a bounded,
stateless subprocess with explicit operator credentials. No Hermes runtime imports.
Primary API reference: https://developer.spotify.com/documentation/web-api/reference/get-playlists-items.
Invokr manifest reference: `3ffb0f91204d461706f79b7e448f51d5c4c9f24e`.

## Offline tests

`python3 -I -B test_main.py` tests wire requests, auth isolation, unsafe URLs,
private/mixed DNS, TLS pinning, response limits and protocol errors using mocks.
No installs or live provider calls. No claim of live-provider verification.
