# Connect and verify

Use the **client UUID** from the [entry](entry.md). Keep the relay UUID on the two servers. For another device, create a unique client UUID and add a user to the entry's `settings.users`, then validate and restart Xray.

| Client setting | Value |
| --- | --- |
| Protocol and transport | VLESS over raw TCP |
| Address and TLS SNI | Your entry hostname |
| Port | 443 |
| TLS | Enabled, verify certificates |
| ALPN | `http/1.1` |
| VLESS encryption | `none` (TLS protects each hop) |
| Flow | Leave empty |

For a local Xray client, run from the repo root on your laptop. In the private copy, replace both occurrences of `REPLACE_WITH_ENTRY_DOMAIN` with the entry hostname and `REPLACE_WITH_A_UNIQUE_PRIVATE_CLIENT_UUID` with your client UUID.

```sh
install -m 600 templates/client.example.json ~/xray-client.json
nano ~/xray-client.json
xray run -config ~/xray-client.json
```

The SOCKS listener is local to your computer. Only applications configured to use it send traffic through the relay. For whole-device routing, configure your client's VPN/TUN mode, DNS and UDP routing.

## Test in a second terminal

Enter the same entry hostname, the HTTPS URL of a trusted public IP lookup service and a working HTTPS URL under a blocked suffix such as `.ru`. Use a lookup service outside the blocked ranges.

```sh
printf 'Entry hostname: '
read -r ENTRY_DOMAIN
printf 'IP lookup URL: '
read -r IP_CHECK_URL
printf 'Blocked destination URL: '
read -r BLOCKED_URL
curl -I --noproxy '*' "http://$ENTRY_DOMAIN/"
curl -fsS --noproxy '*' "https://$ENTRY_DOMAIN/"
curl -fsS --noproxy '' --socks5-hostname 127.0.0.1:1080 "$IP_CHECK_URL"
curl -Iv --max-time 8 --noproxy '' --socks5-hostname 127.0.0.1:1080 "$BLOCKED_URL"
```

1. HTTP redirects to HTTPS.
2. Direct HTTPS returns the public HTML page.
3. Proxied traffic shows the exit's public IP. Run `curl -fsS "$IP_CHECK_URL"` on the exit with the same URL and compare the results.
4. The proxied request to the blocked destination fails regardless of the entry hostname. Run these tests with system-wide tunneling off.

An incorrect client UUID must fail to fetch through SOCKS. During a maintenance window, confirm loss of the exit breaks relay traffic while the public website remains available. Check `sudo nginx -t` and `sudo journalctl -u xray -n 50 --no-pager` on the relevant server if results differ.
