# Entry server

Complete [Ubuntu setup](ubuntu.md) on the entry and prepare the [exit](exit.md). Run these commands as `[USER_NAME]` on the entry. The entry hostname’s DNS A record must point directly to its public IPv4 address with CDN proxying disabled. Remove a stale AAAA record or configure IPv6 listeners and firewall rules first.

## Start the website

Open TCP 80 and 443 in the provider firewall. Keep 8080, 8081 and UDP 443 closed. [Nginx](../templates/nginx.conf) handles HTTP-01 challenges on port 80. For HTTPS, Xray terminates TLS and forwards HTTP/1.1 to Nginx on loopback. A fixed reverse proxy points to the [HTML page](../templates/index.html) served by the same Nginx instance on 8081.

Enter the entry hostname without a scheme or port. Keep this shell open through certificate activation. The substitution preserves Nginx variables such as `$request_uri`.

```sh
read -r -p 'Entry hostname: ' ENTRY_DOMAIN
sed "s/REPLACE_WITH_ENTRY_DOMAIN/${ENTRY_DOMAIN:?}/g" ~/templates/nginx.conf > ~/site.conf
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo apt install -y nginx
sudo install -d -m 755 /var/www/acme /var/www/site
sudo install -m 644 ~/templates/index.html /var/www/site/index.html
sudo install -m 644 ~/site.conf /etc/nginx/sites-available/site.conf
sudo unlink /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/site.conf /etc/nginx/sites-enabled/site.conf
sudo nginx -t && sudo systemctl enable --now nginx && sudo systemctl reload nginx
curl -fsS -H "Host: $ENTRY_DOMAIN" http://127.0.0.1:8080/
```

The commands assume the stock Ubuntu default site on a fresh machine. Expect the HTML page locally. Keep TCP 80 open for renewals. Certbot webroot leaves TCP 443 free for Xray. HTTPS works after Xray starts.

```sh
sudo certbot certonly --webroot -w /var/www/acme --cert-name "$ENTRY_DOMAIN" -d "$ENTRY_DOMAIN"
xray uuid
```

## Connect the cascade

Save the new **client UUID** privately. Edit a private copy of [entry.example.json](../templates/entry.example.json). Replace each full placeholder.

| Field | Value |
| --- | --- |
| Inbound user ID | Client UUID generated above |
| Cascade outbound ID | Relay UUID authorized on the exit |
| Both occurrences of `REPLACE_WITH_EXIT_DOMAIN` | Exit hostname matching the exit certificate |
| Cascade outbound port | Exit TCP port, default 443 |

```sh
install -m 600 ~/templates/entry.example.json ~/entry-private.json
nano ~/entry-private.json
CERT_HOST="$ENTRY_DOMAIN"
CONFIG="$HOME/entry-private.json"
```

[Install the certificate hook and activate Xray](activate.md) in the same shell. Check that Xray alone owns public TCP 443 and Nginx owns public 80 plus loopback 8080 and 8081. Then [test from your laptop](client.md).
