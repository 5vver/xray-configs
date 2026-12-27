# 4. Start Xray

Start with the **new exit**. Repeat on the **entry**. If your exit was already running, do this only on the entry.

## 4.1 Check the domain and config

```sh
# Expect this server's domain, then no other output.
echo "$DOMAIN"
awk '/REPLACE_WITH_/ {print "Fix placeholder on line " NR; exit 1}' ~/xray.json
```

If the domain is missing, set `DOMAIN='[THIS_SERVER_DOMAIN]'` again. If the check reports a line, edit it in `vim ~/xray.json` and repeat the check.

## 4.2 Enable automatic certificate renewal

```sh
# Give Xray a private copy of this server's certificate.
sudo install -d -m 755 /etc/xray
printf '/etc/letsencrypt/live/%s\n' "${DOMAIN:?}" | sudo tee /etc/xray/lineage
HOOK=/etc/letsencrypt/renewal-hooks/deploy/deploy-xray-cert
sudo install -D -m 750 ~/templates/deploy-xray-cert "$HOOK"
sudo env RENEWED_LINEAGE="/etc/letsencrypt/live/$DOMAIN" "$HOOK"

# Test renewal. Keep TCP 80 open.
sudo systemctl enable --now certbot.timer
sudo certbot renew --dry-run --cert-name "$DOMAIN"
```

## 4.3 Test the config before starting

```sh
XRAY_DIR=/usr/local/etc/xray
sudo install -o root -g xray -m 640 ~/xray.json "$XRAY_DIR/candidate.json"
sudo -u xray /usr/local/bin/xray run -test -config "$XRAY_DIR/candidate.json"
```

Wait for **Configuration OK** before continuing.

```sh
sudo mv "${XRAY_DIR:?}/candidate.json" "$XRAY_DIR/config.json" &&
sudo systemctl enable xray && sudo systemctl restart xray && sudo systemctl is-active xray
```

Expect **active** on each server you configured.

## 4.4 Check the exit from the entry

Run on the **entry**. Use the exit's relay port, usually `443`.

```sh
EXIT_DOMAIN='[EXIT_DOMAIN]'
timeout 10 openssl s_client -connect "$EXIT_DOMAIN:[EXIT_PORT]" -servername "$EXIT_DOMAIN" \
  -verify_hostname "$EXIT_DOMAIN" -verify_return_error -brief </dev/null
```

Look for **Verification: OK**. [If a check fails](troubleshooting.md)

**Next** → [5. Connect your device](client.md)
