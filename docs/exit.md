# 2. Prepare the exit

The exit connects to the internet. The entry uses a private ID called the **relay UUID** to sign in.

## Already have an exit?

If someone else manages the exit, have them verify the settings below. Leave their server unchanged. Get the domain, port, outbound public IP and relay UUID securely.

1. Check for VLESS over TCP with TLS, a valid certificate, `decryption: none` and an empty flow.
2. Use a relay UUID already authorized for this entry. If needed, generate one with `xray uuid` in a private terminal and add it to the allowed users.
3. Check the [exit blocking rules](../templates/exit.example.json). On a shared exit, scope the rules and outbound settings to this relay. Copying the full template would affect other users.
4. Test any changes before restarting Xray. Limit a dedicated relay port to the entry's outbound IP.

**Skip to** → [3. Set up the entry](entry.md)

## New exit server

### 2.1 Open the required ports

Use only a DNS A record pointing directly to the exit IPv4 address. These templates listen on IPv4. In the provider firewall, allow TCP 80 for certificate renewal and TCP 443 **only from the entry's public IP**.

**Exit server** — Use the IP the entry connects from. Enter the domain without `https://`.

```sh
DOMAIN='[EXIT_DOMAIN]'
ENTRY_IP='[ENTRY_PUBLIC_IP]'

# Match the provider firewall.
sudo ufw allow 80/tcp
sudo ufw allow from "$ENTRY_IP" to any port 443 proto tcp
sudo ufw status numbered
```

### 2.2 Get a certificate and create the relay UUID

```sh
# Keep port 80 free for Certbot.
sudo certbot certonly --standalone --cert-name "$DOMAIN" -d "$DOMAIN"

# Skip if you already have a relay UUID. Save it privately for both servers.
xray uuid
```

### 2.3 Fill in the exit config

```sh
# Edit a private copy.
install -m 600 ~/templates/exit.example.json ~/xray.json
# Press i to edit.
vim ~/xray.json
```

Replace `REPLACE_WITH_A_UNIQUE_PRIVATE_RELAY_UUID` with the ID you saved. Note the exit's outbound public IP for step 5. Press **Esc**, type `:wq` and press **Enter**. Leave this terminal open for step 4.

**Next** → [3. Set up the entry](entry.md)
