# Zapret for Umbrel

A community app store for [Umbrel](https://umbrel.com) that runs
[zapret2](https://github.com/bol-van/zapret2) (DPI bypass) together with a
Shadowsocks proxy, so devices on your local Wi-Fi/LAN can route traffic through it.

The strategy is derived from
[Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube)
`general.bat`, converted to zapret2 Linux syntax.

## Add the store

In umbrelOS open **App Store -> ... -> Community App Stores** and add this
repository URL:

```
https://github.com/Lorbert14/zapret-for-umbrel
```

Then install **Zapret for Umbrel** from it.

## Use the proxy

- Server: this Umbrel's LAN IP address
- Port: `8388` (TCP and UDP)
- Method: `chacha20-ietf-poly1305` (must match exactly)
- Password: shown on the app's status page with a Copy button (it is a generated hex string; paste it whole)

Only Shadowsocks is published to the LAN. The SOCKS5 listener inside the
container is intentionally not exposed because it has no authentication. Do not
forward port 8388 to the internet.

## How it works

- `zapretforum-zapret/docker-compose.yml` runs two containers:
  - `web` - a small static status page behind Umbrel's `app_proxy`.
  - `zapret` - `vernette/ss-zapret2`, which runs `nfqws2` plus `ss-server`/`ss-local`.
- `zapretforum-zapret/config.template` is the zapret2 config, rendered by umbrelOS.
- `zapretforum-zapret/data/` holds the Lua loader, fake TLS/QUIC blobs and host/ip
  lists used by the strategy. These are persisted under app data.

`cap_add: NET_ADMIN` is required for `nfqws2` to install iptables/NFQUEUE rules.
The rules live only in the container's own network namespace; the host network
stack and other apps are not modified.

## Layout

```
umbrel-app-store.yml
zapretforum-zapret/
  umbrel-app.yml
  docker-compose.yml
  config.template
  icon.svg
  data/
    web/index.html
    lua/blobs.lua
    bin/*.bin
    lists/*.txt
```

## Updating the strategy

Edit `zapretforum-zapret/config.template` (the `NFQWS2_OPT` block), bump
`version` in `umbrel-app.yml`, commit and push. Users get the update from the store.

## Credits

- zapret2 by bol-van
- ss-zapret2 by vernette
- strategies by Flowseal
