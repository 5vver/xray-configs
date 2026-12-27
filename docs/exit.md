# 2. Prepare the exit

The exit connects to the internet. The entry uses a private ID called the **relay UUID** to sign in.

## Already have an exit?

1. Check that it accepts VLESS over TCP with TLS, a valid certificate and an empty flow.
2. Run `xray uuid` and add that ID to the exit's allowed users. Save it as the **relay UUID**.
3. Apply the [exit template's blocking rules](../templates/exit.example.json) to this connection. Keep existing users and settings. Test and reload the configuration.
4. Save the exit domain and port. If this port is dedicated to the entry, allow only the entry's public IP.

**Skip to** → [3. Set up the entry](entry.md)

## New exit server

### 2.1 Open the required ports

Point the exit domain's DNS A record to the exit IPv4 address. In the provider firewall, allow TCP 80 for certificate renewal and TCP 443 **only from the entry's public IP**.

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

# Save this ID for both servers.
xray uuid
```

### 2.3 Fill in the exit config

```sh
# Edit a private copy.
install -m 600 ~/templates/exit.example.json ~/xray.json
# Press i to edit.
vim ~/xray.json
```

Replace `REPLACE_WITH_A_UNIQUE_PRIVATE_RELAY_UUID` with the ID you saved. Press **Esc**, type `:wq` and press **Enter**. Leave this terminal open for step 4.

**Next** → [3. Set up the entry](entry.md)
