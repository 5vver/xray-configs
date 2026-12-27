# 1. Secure SSH and install Xray

Repeat on each fresh Ubuntu 24.04 server. Use the server IP for `[VPS_IP]` and its current SSH port for `[CURRENT_PORT]` (usually `22`). Choose an unused `[USER_NAME]`. Reserve `xray` for the service.

**Keep the first SSH window open** until the new login works. Have your provider's console ready. Fix errors before continuing.

## 1.1 Sign in · Laptop

```sh
ssh -p [CURRENT_PORT] root@[VPS_IP]
```

Verify the fingerprint in your provider's console before accepting it. If your provider uses `ubuntu`, sign in as that user and run `sudo -i`. If you have no SSH key and password login is disabled, use the provider's console.

## 1.2 Create your account · Server as root

If the provider forces a password change, do it at the prompt. Leave a locked root account locked.

```sh
# Update Ubuntu.
apt update && apt upgrade -y
apt install -y openssl sudo ufw unattended-upgrades curl ca-certificates unzip vim less certbot

# Choose a long, unique password for your account.
USER_NAME='[USER_NAME]'
adduser "$USER_NAME" && usermod -aG sudo "$USER_NAME"
```

## 1.3 Choose one login method

Run laptop commands from the repository folder in a second window.

### A. Password · No SSH key needed

**Laptop** — Enter the account password from step 1.2 when prompted.

```sh
scp -P [CURRENT_PORT] -o PubkeyAuthentication=no -r templates [USER_NAME]@[VPS_IP]:~/
ssh -p [CURRENT_PORT] -o PubkeyAuthentication=no [USER_NAME]@[VPS_IP]
```

**Server as your new user** — Select the password template, then go to step 1.4.

```sh
SSH_TEMPLATE=ssh-password.conf
```

[Password login disabled?](troubleshooting.md#password-login-is-disabled)

<details>
<summary>B. SSH key · Optional, recommended</summary>

**Laptop**

```sh
# Skip key generation if this key already exists.
ssh-keygen -t ed25519 -a 64 -f ~/.ssh/vps

# Copy the public key line.
cat ~/.ssh/vps.pub
```

**Server as root** — Use the window from step 1.2.

```sh
install -d -m 700 -o "$USER_NAME" -g "$(id -gn "$USER_NAME")" "/home/$USER_NAME/.ssh"
# Press i, paste the public key, then press Esc, type :wq and press Enter.
vim "/home/$USER_NAME/.ssh/authorized_keys"
```

```sh
chown "$USER_NAME:" "/home/$USER_NAME/.ssh/authorized_keys"
chmod 600 "/home/$USER_NAME/.ssh/authorized_keys"
```

**Laptop** — Test the key before disabling password login.

```sh
scp -P [CURRENT_PORT] -i ~/.ssh/vps -o IdentitiesOnly=yes -r templates [USER_NAME]@[VPS_IP]:~/
ssh -p [CURRENT_PORT] -i ~/.ssh/vps -o IdentitiesOnly=yes -o PreferredAuthentications=publickey [USER_NAME]@[VPS_IP]
```

**Server as your new user** — Select the key-only template.

```sh
SSH_TEMPLATE=domain.conf
```

</details>

## 1.4 Change the SSH port · Server as your new user

Pick a free port from 1024 to 65535. Skip 8080, 8081, the current port and any custom relay port. For a specific number, replace the `shuf` line with `SSH_PORT=[RANDOM_PORT]`.
```sh
# Expect your username, then root.
id -un
sudo whoami

CURRENT_PORT=[CURRENT_PORT]
SSH_PORT=$(shuf -i 20000-32000 -n 1)
echo "$SSH_PORT"
sudo ss -H -lnt "sport = :$SSH_PORT"
```

If `ss` shows a listener, pick again. Save the number as `[RANDOM_PORT]`. Allow it in the provider firewall, ideally only from your fixed IP. Keep the current port open.

```sh
# Allow both ports before switching SSH.
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow "${CURRENT_PORT:?}/tcp" && sudo ufw allow "${SSH_PORT:?}/tcp" && sudo ufw enable

# Fill in the port and current username.
sed -e "s/\[RANDOM_PORT\]/${SSH_PORT:?}/g" -e "s/\[USER_NAME\]/$(id -un)/g" \
  "$HOME/templates/${SSH_TEMPLATE:?}" > ~/00-admin.conf &&
sudo install -m 644 ~/00-admin.conf /etc/ssh/sshd_config.d/00-admin.conf

# Check before restarting.
sudo sshd -t && sudo sshd -T | grep -Ei '^(port|allowusers|permitrootlogin|authenticationmethods|passwordauthentication|kbdinteractiveauthentication) '
```

**Stop on errors.** Check that only your new port and username appear and `permitrootlogin` is `no`. [If multiple ports appear](troubleshooting.md#multiple-ssh-ports)

| Login | `authenticationmethods` | `passwordauthentication` |
| --- | --- | --- |
| A. Password | `password` | `yes` |
| B. SSH key | `publickey` | `no` |

```sh
# Apply the new port on Ubuntu 24.04.
sudo systemctl daemon-reload
if sudo systemctl is-active --quiet ssh.socket; then sudo systemctl restart ssh.socket; fi
sudo systemctl restart ssh.service
```

## 1.5 Test the new port · Laptop, fresh window

Replace `[RANDOM_PORT]` with the number you saved. Run only the command for your login method.

```sh
# A. Password
ssh -p [RANDOM_PORT] -o PubkeyAuthentication=no [USER_NAME]@[VPS_IP]
```

```sh
# B. SSH key
ssh -p [RANDOM_PORT] -i ~/.ssh/vps -o IdentitiesOnly=yes -o PreferredAuthentications=publickey [USER_NAME]@[VPS_IP]
```

**Server** — Run `sudo whoami`. Continue only if it prints `root`. [Can't connect?](troubleshooting.md#ssh-login-fails)

```sh
# Close the old port. Remove it in the provider firewall too.
sudo ufw delete allow [CURRENT_PORT]/tcp
sudo ufw status numbered
# Check for other rules allowing the old port, including OpenSSH.

# Choose Yes for automatic security updates.
sudo dpkg-reconfigure -plow unattended-upgrades
```

Once the new login and sudo work, rotate the temporary account password with `sudo passwd [TEMP_USER]` or remove only the temporary key from that account. Skip locked passwords.

## 1.6 Install Xray · Server

On GitHub, open `XTLS/Xray-install` → `install-release.sh` → **Raw**. Replace `[RAW_URL]` below with the HTTPS address.

```sh
# Download and review the installer. Press q to close.
cd ~
curl -fsSL '[RAW_URL]' -o install-release.sh
less install-release.sh
```

```sh
# Install the latest stable version. Start it after setup.
sudo bash install-release.sh install && sudo systemctl stop xray && xray version
```

These templates were tested with Xray 26.12.22. Older versions can ignore the blocking rules.

Use a separate terminal for each server. Keep both open.

**Next** → [2. Prepare the exit](exit.md)
