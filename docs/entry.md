# 3. Set up the entry

Run these commands on the **entry server**. Xray takes port 443. Visitors see the website through Nginx. Your device connects to the exit through Xray.

## 3.1 Point your domain to this server

- Use only a DNS A record pointing directly to the entry IPv4 address. Turn off CDN proxying.
- Allow TCP 80 and 443 in the provider firewall. Keep 8080 and 8081 private.

```sh
# Use the domain without https:// or a path.
DOMAIN='[ENTRY_DOMAIN]'
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo apt install -y nginx
```

## 3.2 Install the website

```sh
# Copy the page and fill in the domain.
sudo install -d -m 755 /var/www/acme /var/www/site
sudo install -m 644 ~/templates/index.html /var/www/site/index.html
sed "s/REPLACE_WITH_ENTRY_DOMAIN/${DOMAIN:?}/g" ~/templates/nginx.conf > ~/site.conf

# Replace the default Ubuntu site.
sudo install -m 644 ~/site.conf /etc/nginx/sites-available/site.conf
sudo unlink /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/site.conf /etc/nginx/sites-enabled/site.conf
sudo nginx -t && sudo systemctl enable --now nginx && sudo systemctl reload nginx

# Expect HTML containing Welcome.
curl -fsS -H "Host: $DOMAIN" http://127.0.0.1:8080/
```

## 3.3 Get a certificate and create the client UUID

```sh
# Leave port 443 for Xray.
sudo certbot certonly --webroot -w /var/www/acme --cert-name "$DOMAIN" -d "$DOMAIN"

# Skip if you have a client UUID. Use a different ID from the relay UUID.
xray uuid
```

## 3.4 Connect the two servers

```sh
install -m 600 ~/templates/entry.example.json ~/xray.json
vim ~/xray.json
```

Replace the full text in each field.

| Find                                        | Paste                    |
| ------------------------------------------- | ------------------------ |
| `REPLACE_WITH_A_UNIQUE_PRIVATE_CLIENT_UUID` | Client UUID from 3.3     |
| `REPLACE_WITH_A_UNIQUE_PRIVATE_RELAY_UUID`  | Relay UUID from step 2   |
| `REPLACE_WITH_EXIT_DOMAIN` (twice)          | Exit domain              |

If the exit uses another port, change only the port under `cascade`. Press **Esc**, type `:wq` and press **Enter** to save and quit.

**Next** → [4. Start Xray](activate.md)
