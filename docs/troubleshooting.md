# Troubleshooting

## Password login is disabled

If step 1.3A fails before you can copy the templates, use your provider's console or your open root session.

```sh
# Switch to the account you created.
su - [USER_NAME]
```

```sh
# Copy the password template by hand.
mkdir -p ~/templates
vim ~/templates/ssh-password.conf
```

Press `i`, paste the entire [password template](../templates/ssh-password.conf), then press **Esc**, type `:wq` and press **Enter**. Keep the placeholders unchanged.

```sh
SSH_TEMPLATE=ssh-password.conf
```

Continue with [step 1.4](ubuntu.md#14-change-the-ssh-port--server-as-your-new-user). Once the new login works, copy the remaining files from your laptop using the new port.

```sh
scp -P [RANDOM_PORT] -r templates [USER_NAME]@[VPS_IP]:~/
```

## Multiple SSH ports

Before restarting SSH, check where the old port is set.

```sh
sudo grep -niE '^[[:space:]]*Port[[:space:]]' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf
```

Back up the file outside the config directory. Use `sudo vim` to comment out the old `Port` line. Repeat the checks in step 1.4.

## SSH login fails

Use your first SSH window or the provider console. Reopen the original `[CURRENT_PORT]` in the provider firewall. Restore any original `Port` line you changed.

```sh
# Undo the custom SSH settings.
sudo ufw allow [CURRENT_PORT]/tcp
sudo mv /etc/ssh/sshd_config.d/00-admin.conf /root/
sudo sshd -t
```

If the check passes, apply the old settings.

```sh
sudo systemctl daemon-reload
if sudo systemctl is-active --quiet ssh.socket; then sudo systemctl restart ssh.socket; fi
sudo systemctl restart ssh.service
```

[Retest your chosen login method](ubuntu.md) before closing the original port again.

## Certificate fails

- Check the domain points to the right server. Remove an incorrect IPv6 record if you only use IPv4.
- Check TCP 80 is open in both firewalls. Nginx needs it on the entry. Certbot needs it free on the exit.
- Run `sudo certbot certificates`. The folder containing `fullchain.pem` should match `cat /etc/xray/lineage` after step 4.2.

## Website or connection fails

```sh
# Both servers
sudo journalctl -u xray -n 30 --no-pager
sudo ss -lntp
sudo ufw status numbered

# Entry only
sudo nginx -t
```

- **No website** — Xray should listen on 443. Nginx should listen on 80 and on local ports 8080 and 8081.
- **Website works, proxy fails** — Check the client UUID on your device and entry. Check the relay UUID on the entry and exit. Allow the entry's outbound IP through the exit firewall.
- **Exit is offline** — The website still works. Proxy traffic stops until the exit returns.

## Update the block lists

The templates block private IPs, Russian IP ranges and domain lists including `.ru`, `.su` and `.рф`. Lists can be incomplete. Both servers check destinations because they may get different IPs for one name.

```sh
# On each new server, refresh the lists and check the config.
sudo bash ~/install-release.sh update-geodata
sudo -u xray /usr/local/bin/xray run -test -config /usr/local/etc/xray/config.json
```

After **Configuration OK**, run `sudo systemctl restart xray`. Restarting briefly disconnects clients.
