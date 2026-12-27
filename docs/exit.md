# Exit server

The entry needs a VLESS inbound on the exit with raw TCP, TLS, a publicly trusted certificate for its own hostname, empty flow and `decryption: none`. A REALITY, Vision, WebSocket or plaintext endpoint requires different settings.

## Existing exit

Generate a dedicated **relay UUID** with `xray uuid` and add it to the inbound's users. Keep other users and services intact. Review the [exit example](../templates/exit.example.json) and apply equivalent destination and IP checks to this relay. Validate the existing configuration and restart through the server's usual management tool. Restrict a dedicated relay port to the entry's public egress IP. Continue to the [entry guide](entry.md) with the hostname, port and relay UUID.

## Fresh dedicated exit

Complete [Ubuntu setup](ubuntu.md) on the exit first. Run these commands there as `[USER_NAME]`. Set the exit's DNS A record directly to this server and check for stale AAAA records. Enter the exit hostname without a scheme or port. Use the entry's actual outbound IPv4 address, which may differ from its public inbound IP.

```sh
read -r -p 'Exit hostname: ' EXIT_DOMAIN
read -r -p 'Entry egress IPv4 address: ' ENTRY_IP
```

In the provider firewall, allow public TCP 80 for certificate validation. Allow TCP 443 **only from the entry IP**. Mirror those rules in UFW. Check that no existing rule opens 443 more broadly and that TCP 80 is unused. Certbot standalone needs that port free during issuance and renewals.

```sh
sudo ufw allow 80/tcp
sudo ufw allow from "$ENTRY_IP" to any port 443 proto tcp
sudo ufw status numbered
sudo ss -lntp 'sport = :80'
sudo certbot certonly --standalone --cert-name "$EXIT_DOMAIN" -d "$EXIT_DOMAIN"
xray uuid
```

Save the output of the last command privately as the relay UUID. Replace the entire `REPLACE_WITH_A_UNIQUE_PRIVATE_RELAY_UUID` value in the private copy. If you choose another relay port, change the inbound port, both firewalls and the entry's cascade port together.

```sh
install -m 600 ~/templates/exit.example.json ~/exit-private.json
nano ~/exit-private.json
CERT_HOST="$EXIT_DOMAIN"
CONFIG="$HOME/exit-private.json"
```

[Install the certificate hook and activate Xray](activate.md) in this same shell. Once the exit is running, continue on the [entry VPS](entry.md).
