# 1. Secure SSH and install Xray

Repeat on each fresh Ubuntu 24.04 server. Replace `[VPS_IP]` and `[USER_NAME]` with the server IP and your chosen username. Remove the brackets.

**Keep the first SSH window open** until the new login works. Have your provider's console ready.

## 1.1 Sign in · Laptop

```sh
ssh root@[VPS_IP]
```

Check the fingerprint in your provider's console. If your provider uses `ubuntu`, sign in as that user and run `sudo -i`. If you have no SSH key and password login is disabled, use the provider's console.

## 1.2 Create your account · Server as root

If you received a temporary password, change it with `passwd root` or `passwd ubuntu`. Leave a locked root account locked.

```sh
# Update Ubuntu.
apt update && apt upgrade -y
apt install -y sudo ufw unattended-upgrades curl ca-certificates unzip vim less certbot

# Choose a long, unique password for your account.
USER_NAME='[USER_NAME]'
adduser "$USER_NAME"
usermod -aG sudo "$USER_NAME"
```

## 1.3 Choose one login method

Run laptop commands from the repository folder in a second window.

### A. Password · No SSH key needed

**Laptop** — Enter the account password from step 1.2 when prompted.

```sh
scp -o PubkeyAuthentication=no -r templates [USER_NAME]@[VPS_IP]:~/
ssh -o PubkeyAuthentication=no [USER_NAME]@[VPS_IP]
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
scp -i ~/.ssh/vps -r templates [USER_NAME]@[VPS_IP]:~/
ssh -i ~/.ssh/vps -o IdentitiesOnly=yes -o PreferredAuthentications=publickey [USER_NAME]@[VPS_IP]
```

**Server as your new user** — Select the key-only template.

```sh
SSH_TEMPLATE=domain.conf
```

</details>

## 1.4 Change the SSH port · Server as your new user

```sh
# Expect your username, then root.
id -un
sudo whoami

# Save this number as [RANDOM_PORT] for this server.
SSH_PORT=$(shuf -i 20000-32000 -n 1)
echo "$SSH_PORT"
sudo ss -H -lnt "sport = :$SSH_PORT"
```

If the last command shows a listener, pick again. Allow the chosen TCP port in your provider's firewall. If your IP is fixed, allow only that IP. Keep port 22 open for now.

```sh
# Allow both ports before switching SSH.
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow "$SSH_PORT/tcp"
sudo ufw enable

# Fill in the port and current username.
sed -e "s/\[RANDOM_PORT\]/${SSH_PORT:?}/g" -e "s/\[USER_NAME\]/$(id -un)/g" \
  "$HOME/templates/${SSH_TEMPLATE:?}" > ~/00-admin.conf
sudo install -m 644 ~/00-admin.conf /etc/ssh/sshd_config.d/00-admin.conf

# Check before restarting.
sudo sshd -t && sudo sshd -T | grep -Ei '^(port|allowusers|permitrootlogin|authenticationmethods|passwordauthentication|kbdinteractiveauthentication) '
```

**Stop on errors.** Check that only your port and username appear and `permitrootlogin` is `no`.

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
ssh -p [RANDOM_PORT] -i ~/.ssh/vps -o PreferredAuthentications=publickey [USER_NAME]@[VPS_IP]
```

**Server** — Run `sudo whoami`. Continue only if it prints `root`. [Can't connect?](troubleshooting.md#ssh-login-fails)

```sh
# Close the old port. Remove it in the provider firewall too.
sudo ufw delete allow 22/tcp
sudo ufw status numbered
# Check that no rule still allows port 22 or OpenSSH.

# Choose Yes for automatic security updates.
sudo dpkg-reconfigure -plow unattended-upgrades
```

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
sudo bash install-release.sh install
sudo systemctl stop xray
xray version
```

These templates were tested with Xray 26.12.22. Older versions can ignore the blocking rules.

Use a separate terminal for each server. Keep both open.

**Next** → [2. Prepare the exit](exit.md)
