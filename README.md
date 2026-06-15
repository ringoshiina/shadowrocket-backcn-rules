# Shadowrocket Back-to-China Rules

Shadowrocket config for users outside mainland China who only want China traffic to use the selected proxy node.

This repository contains rules only. It does not contain proxy nodes, UUIDs, passwords, server IPs, or private keys.

## Shadowrocket URL

```text
https://raw.githubusercontent.com/ringoshiina/shadowrocket-backcn-rules/main/shadowrocket-backcn.conf
```

## Usage

1. Import your proxy node in Shadowrocket.
2. Select that node on the Shadowrocket home screen.
3. Go to Config.
4. Add the URL above.
5. Set Global Routing to Config.
6. Turn on Shadowrocket.

## Routing Behavior

- Local and private traffic: `DIRECT`
- Common China media domains: `PROXY`
- Maintained China/China-media rule sets: `PROXY`
- `.cn` domains and `GEOIP,CN`: `PROXY`
- Everything else: `DIRECT`

This keeps non-China traffic off the proxy node and reduces load on the home-broadband exit.

## Sources

The policy direction follows Johnshall's back-to-China rule idea: foreign sites direct, China sites proxy.

The maintained Shadowrocket rule sets are from `blackmatrix7/ios_rule_script`.

