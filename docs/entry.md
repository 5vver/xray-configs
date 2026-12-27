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

The [movie catalog](../templates/index.html) is a single HTML file with built-in CSS and JavaScript. Posters and backdrops load from JustWatch. The demo dialogs do not create accounts or send codes. Only the watchlist is saved locally.

For custom colors, copy `~/templates/index.html` to `~/site-theme.html` on the entry server. Edit the palette at the top of `:root` in that copy, then set `SITE_TEMPLATE="$HOME/site-theme.html"` before running the commands below. Leave it unset for the default dark charcoal and orange theme.

The page uses just the domain name without its suffix. For example, `example.ru`, `example.com` and `www.example.co.uk` all display **example**. The command drops a leading `www.` and takes the first remaining label. For another subdomain such as `watch.example.com`, set `SITE_DOMAIN=example.com` first. With no domain, the page keeps **Framebay**. Keep the full entry hostname in `DOMAIN` for Nginx and TLS.

```sh
# Render a copy. Stop if the hostname check or installation fails.
SITE_HOST=${SITE_DOMAIN:-${DOMAIN:-Framebay}}
SITE_NAME=${SITE_HOST#[Ww][Ww][Ww].}
SITE_NAME=${SITE_NAME%%.*}
case "$SITE_HOST" in
  .*|*..*|*[!A-Za-z0-9.-]*|[Ww][Ww][Ww].) echo "Expected a bare hostname" >&2; false ;;
  *) page=$(mktemp) &&
     sed "s/Framebay/$SITE_NAME/g" "${SITE_TEMPLATE:-$HOME/templates/index.html}" > "$page" &&
     sudo install -D -m 644 "$page" /var/www/site/index.html &&
     rm -- "$page" ;;
esac

# Configure Nginx with the entry domain.
sudo install -d -m 755 /var/www/acme
sed "s/REPLACE_WITH_ENTRY_DOMAIN/${DOMAIN:?}/g" ~/templates/nginx.conf > ~/site.conf

# Replace the default Ubuntu site.
sudo install -m 644 ~/site.conf /etc/nginx/sites-available/site.conf
sudo unlink /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/site.conf /etc/nginx/sites-enabled/site.conf
sudo nginx -t && sudo systemctl enable --now nginx && sudo systemctl reload nginx

# Check the exact label in the header and compare all served HTML with the rendered template.
grep -F "<span>$SITE_NAME</span>" /var/www/site/index.html &&
curl -fsS -H "Host: $DOMAIN" http://127.0.0.1:8080/ | cmp - /var/www/site/index.html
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
