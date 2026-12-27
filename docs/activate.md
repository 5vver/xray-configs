# 4. Start Xray

Start with the **new exit**. Repeat on the **entry**. If your exit was already running, do this only on the entry.

## 4.1 Check the domain and config

```sh
# Expect this server's domain, then no other output.
echo "$DOMAIN"
grep -oE 'REPLACE_WITH_[A-Z_]+' ~/xray.json
```

If the domain is missing, set `DOMAIN='[THIS_SERVER_DOMAIN]'` again. If any placeholders appear, fix them in `vim ~/xray.json`.

## 4.2 Enable automatic certificate renewal

```sh
# Give Xray a private copy of this server's certificate.
sudo install -d -m 755 /etc/xray
printf '/etc/letsencrypt/live/%s\n' "${DOMAIN:?}" | sudo tee /etc/xray/lineage
HOOK=/etc/letsencrypt/renewal-hooks/deploy/deploy-xray-cert
sudo install -m 750 ~/templates/deploy-xray-cert "$HOOK"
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
sudo mv "${XRAY_DIR:?}/candidate.json" "$XRAY_DIR/config.json"
sudo systemctl enable --now xray
sudo systemctl is-active xray
```

Expect **active** on both servers. [If a check fails](troubleshooting.md)

**Next** → [5. Connect your device](client.md)
