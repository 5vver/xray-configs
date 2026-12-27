# 1. Secure SSH and install Xray

Repeat on each fresh Ubuntu 24.04 server. Replace `[VPS_IP]` and `[USER_NAME]` with the server IP and your chosen username. Remove the brackets.

**Keep the first SSH window open** until the new login works. Have your provider's console ready.

## 1.1 Make a key · Laptop

```sh
# Run once. Skip if you already use this key.
ssh-keygen -t ed25519 -a 64 -f ~/.ssh/vps

# Copy the public key line.
cat ~/.ssh/vps.pub
ssh root@[VPS_IP]
```

Check the server fingerprint in your provider's console. If your provider uses `ubuntu`, log in as that user and run `sudo -i`.

## 1.2 Create your account · Server as root

If you received a temporary password, change it with `passwd root` or `passwd ubuntu`. Leave a locked root account locked.

```sh
# Update Ubuntu.
apt update && apt upgrade -y
apt install -y sudo ufw unattended-upgrades curl ca-certificates unzip vim less certbot

# Choose a password for sudo.
USER_NAME='[USER_NAME]'
adduser "$USER_NAME"
usermod -aG sudo "$USER_NAME"

# In Vim, press i and paste the public key. Press Esc, type :wq and press Enter.
install -d -m 700 -o "$USER_NAME" -g "$(id -gn "$USER_NAME")" "/home/$USER_NAME/.ssh"
vim "/home/$USER_NAME/.ssh/authorized_keys"
```

```sh
# Let only this user read the key file.
chown "$USER_NAME:" "/home/$USER_NAME/.ssh/authorized_keys"
chmod 600 "/home/$USER_NAME/.ssh/authorized_keys"
```

## 1.3 Test your key · Laptop, second window

Run from the repository folder.

```sh
# Copy the templates and sign in with your key.
scp -i ~/.ssh/vps -r templates [USER_NAME]@[VPS_IP]:~/
ssh -i ~/.ssh/vps -o IdentitiesOnly=yes -o PreferredAuthentications=publickey [USER_NAME]@[VPS_IP]
```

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

If the last command shows a listener, pick again. Allow the chosen TCP port in your provider's firewall. Keep port 22 open for now.

```sh
# Allow both ports before switching SSH.
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow "$SSH_PORT/tcp"
sudo ufw enable

# Fill in the port and current username.
sed -e "s/\[RANDOM_PORT\]/${SSH_PORT:?}/g" -e "s/\[USER_NAME\]/$(id -un)/g" \
  ~/templates/domain.conf > ~/00-admin.conf
sudo install -m 644 ~/00-admin.conf /etc/ssh/sshd_config.d/00-admin.conf

# Check before restarting.
sudo sshd -t && sudo sshd -T | grep -E '^(port|allowusers|permitrootlogin|authenticationmethods|passwordauthentication|kbdinteractiveauthentication) '
```

**Stop on errors.** Check for your port only, your username only, `publickey` authentication and `no` for root, password and keyboard-interactive login.

```sh
# Apply the new port on Ubuntu 24.04.
sudo systemctl daemon-reload
if sudo systemctl is-active --quiet ssh.socket; then sudo systemctl restart ssh.socket; fi
sudo systemctl restart ssh.service
```

## 1.5 Test the new port · Laptop, fresh window

```sh
# Replace [RANDOM_PORT] with the number you saved.
ssh -p [RANDOM_PORT] -i ~/.ssh/vps [USER_NAME]@[VPS_IP]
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
