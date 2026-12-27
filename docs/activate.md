# Activate a fresh Xray server

Run on each **fresh** server after completing its [exit](exit.md) or [entry](entry.md) steps. Stay in the same shell so `CERT_HOST` and `CONFIG` still refer to that machine. Check that the host and file match the intended role. Stop if the placeholder check prints anything or a command fails.

```sh
printf '%s\n' "${CERT_HOST:?Set CERT_HOST first}" "${CONFIG:?Set CONFIG first}"
grep -Eo 'REPLACE_WITH_[A-Z_]+' "$CONFIG" || true
sudo certbot certificates
```

The [deploy hook](../templates/deploy-xray-cert) reads a root-owned file naming this server's certificate directory. Confirm it matches Certbot's certificate path. Only that certificate and key are copied into a directory readable by Xray. Successful renewal restarts an active Xray instance, briefly interrupting connections.

```sh
sudo install -d -o root -g root -m 755 /etc/xray
printf '/etc/letsencrypt/live/%s\n' "$CERT_HOST" | sudo tee /etc/xray/lineage
sudo install -m 750 ~/templates/deploy-xray-cert /etc/letsencrypt/renewal-hooks/deploy/deploy-xray-cert
sudo env RENEWED_LINEAGE="/etc/letsencrypt/live/$CERT_HOST" /etc/letsencrypt/renewal-hooks/deploy/deploy-xray-cert
sudo systemctl enable --now certbot.timer
sudo certbot renew --dry-run --cert-name "$CERT_HOST"
```

Validate a candidate under the service account before replacing the active file. Only proceed on `Configuration OK`.

```sh
sudo install -o root -g xray -m 640 "$CONFIG" /usr/local/etc/xray/candidate.json
sudo -u xray /usr/local/bin/xray run -test -config /usr/local/etc/xray/candidate.json
```

```sh
sudo mv /usr/local/etc/xray/candidate.json /usr/local/etc/xray/config.json
sudo systemctl enable --now xray
sudo systemctl is-active xray
sudo ss -lntp
sudo ufw status verbose
```

If startup fails, check `sudo journalctl -u xray -n 50 --no-pager`, file permissions and conflicting listeners. Protect or remove the extra private copy after verification. Continue from the exit to the [entry](entry.md), or from the entry to the [client tests](client.md).

## Maintenance

Keep Ubuntu and Xray patched. Monitor certificate expiry and `systemctl list-timers certbot.timer`. On each node, use the reviewed installer with `sudo bash ~/install-release.sh update-geodata` to refresh the routing lists. Validate the active config before restarting Xray and repeat the client tests after updates.

```sh
sudo -u xray /usr/local/bin/xray run -test -config /usr/local/etc/xray/config.json && sudo systemctl restart xray
```
