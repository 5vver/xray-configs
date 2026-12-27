# Prepare a fresh Ubuntu 24.04 VPS

Run this once per fresh host. For an existing managed exit, skip to [exit compatibility](exit.md). These instructions assume IPv4, a fresh UFW ruleset and initial SSH on port 22. Replace `VPS_IP` with the current host's address. Stop at any failed check.

## Create the administrator

**Laptop** — Enable provider MFA, open the recovery console and verify the host fingerprint there. Keep the original SSH session open until a new connection succeeds. Choose a key passphrase and skip generation if the key already exists.

```sh
ssh-keygen -t ed25519 -a 64 -f ~/.ssh/vps
cat ~/.ssh/vps.pub
ssh root@VPS_IP
```

**Initial VPS shell** — For a provider-created `ubuntu` user, log in as that user and run `sudo -i`. Rotate any temporary password with `passwd root` or `passwd ubuntu` as applicable. Leave a locked root password locked. Give `deploy` a unique sudo password. If using another administrator, substitute the name throughout, including in [AllowUsers](../templates/domain.conf).

```sh
apt update && apt upgrade -y
apt install -y sudo ufw unattended-upgrades curl ca-certificates unzip nano less certbot
adduser deploy
usermod -aG sudo deploy
install -d -m 700 -o deploy -g deploy /home/deploy/.ssh
nano /home/deploy/.ssh/authorized_keys
```

Paste just the laptop's public key line, save and set ownership.

```sh
chown deploy:deploy /home/deploy/.ssh/authorized_keys
chmod 600 /home/deploy/.ssh/authorized_keys
```

**Laptop, new terminal** — From the repository root, copy only the public templates. The following SSH command must authenticate by key.

```sh
scp -i ~/.ssh/vps -o IdentitiesOnly=yes -r templates deploy@VPS_IP:~/
ssh -i ~/.ssh/vps -o IdentitiesOnly=yes -o PreferredAuthentications=publickey deploy@VPS_IP
```

## Restrict SSH

**VPS as deploy** — Pick one random port per host. The commands below replace `[RANDOM_PORT]` in the SSH template with that number.

```sh
sudo whoami
SSH_PORT=$(shuf -i 20000-32000 -n 1)
printf 'SSH port: %s\n' "$SSH_PORT"
sudo ss -lntp "sport = :$SSH_PORT"
```

Confirm `sudo whoami` prints `root`. If the port has a listener, repeat the selection and check. Record the number and allow it over TCP in the provider firewall, preferably from your fixed admin IP. Keep 22 temporarily. Continue in the same shell.

```sh
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow "$SSH_PORT/tcp"
sudo ufw enable
sed "s/\[RANDOM_PORT\]/${SSH_PORT:?}/g" ~/templates/domain.conf > ~/00-admin.conf
cat ~/00-admin.conf
sudo install -m 644 ~/00-admin.conf /etc/ssh/sshd_config.d/00-admin.conf
sudo sshd -t && sudo sshd -T | grep -E '^(port|allowusers|permitrootlogin|authenticationmethods|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication) '
```

Proceed only if the syntax check passes, the recorded number is the only SSH port, only `deploy` is allowed, public-key authentication is required, and root, password and keyboard-interactive logins are disabled. Resolve conflicting directives before restarting. Ubuntu 24.04 can use SSH socket activation.

```sh
sudo systemctl daemon-reload
if sudo systemctl is-active --quiet ssh.socket; then sudo systemctl restart ssh.socket; fi
sudo systemctl restart ssh.service
sudo ss -lntp | grep -E ":(22|$SSH_PORT) "
```

**Laptop, fresh terminal** — Replace `[RANDOM_PORT]` (including brackets) with the recorded number. The first command must print `root` after your sudo password. The second must be denied. Reconnect with the third.

```sh
ssh -t -p [RANDOM_PORT] -i ~/.ssh/vps deploy@VPS_IP 'sudo whoami'
ssh -p [RANDOM_PORT] -i ~/.ssh/vps root@VPS_IP
ssh -p [RANDOM_PORT] -i ~/.ssh/vps deploy@VPS_IP
```

**VPS** — Remove the temporary 22 rule in both firewalls and check for other OpenSSH rules. Choose Yes for automatic security updates.

```sh
sudo ufw delete allow 22/tcp
sudo ufw status numbered
sudo dpkg-reconfigure -plow unattended-upgrades
```

**Recovery** — From the console or a surviving session, reopen TCP 22 in the provider firewall and run `sudo ufw allow 22/tcp`. Move the new snippet out with `sudo mv /etc/ssh/sshd_config.d/00-admin.conf /root/`. After `sudo sshd -t` succeeds, repeat the daemon reload and SSH restarts above. Retest before closing the session.

## Install Xray

Open the official `XTLS/Xray-install` repository on GitHub and copy the raw HTTPS URL for `install-release.sh`. The installer selects the latest stable release. Review the script before running as root. These commands stop the fresh service until the role-specific configuration is ready.

```sh
cd ~
read -r -p 'Official installer URL: ' INSTALLER_URL
curl --proto '=https' --proto-redir '=https' -fsSL "$INSTALLER_URL" -o install-release.sh
less install-release.sh
sudo bash install-release.sh install
sudo systemctl stop xray
/usr/local/bin/xray version
systemctl show xray -p User -p Group
```

Expect user and group `xray`. Continue with the [exit](exit.md) first, then the [entry](entry.md).
