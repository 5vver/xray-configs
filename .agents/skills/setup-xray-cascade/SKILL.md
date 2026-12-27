---
name: setup-xray-cascade
description: Set up and test an Xray cascade server on Ubuntu 24.04 over SSH. Use when asked to deploy an entry relay, connect it to an existing VLESS exit, or configure both nodes.
---

# Set up an Xray cascade

Follow the [xray-configs guide](https://github.com/5vver/xray-configs#readme). Use `README.md`, `docs/` and `templates/` from the same checkout.

## Ask only for missing details

- Which nodes should I configure? Get the entry domain and outbound IP, plus the exit domain, port and outbound IP. If the user manages the exit, ask them to confirm the settings in `docs/exit.md`. Leave it untouched.
- Before connecting, ask for temporary SSH credentials for each managed host. Get its IP, current port, username and either a temporary key loaded in the user's SSH agent or a password entered at a secure prompt.
- For each fresh host, ask for a non-root username and SSH login method. Offer password only or key only. For keys, ask for the public key. Ask whether to use a specific port or pick a free one at random from 20000 to 32000.
- Ask who will generate any missing UUIDs. For existing IDs, request the authorized relay UUID and separate client UUID through private files or secure prompts. If asked to generate IDs, write them directly to private files. Keep secrets out of Git, chat, command arguments and logs.

## Configure the nodes

1. Verify the SSH fingerprint against the provider console. Check sudo, DNS, listeners and firewalls. Back up files before editing. Ask before replacing existing services.
2. Follow `docs/ubuntu.md` on fresh hosts. Use `ssh-password.conf` for passwords or `domain.conf` for keys. Keep the first session open. Use the actual starting port for `[CURRENT_PORT]`. Allow both SSH ports in UFW and the provider firewall.
3. Run `sshd -t`. Check `sshd -T` for the chosen port, user, login method and disabled root login. Apply the settings. Verify a fresh login and `sudo whoami`. Only then close the old port and rotate the temporary password or remove the temporary key.
4. Follow `docs/exit.md` and `docs/entry.md` for the requested roles. Keep the `deny` rules, unrelated users and existing routes. On the entry, Xray owns TCP 443. Nginx listens on 80 and keeps 8080 and 8081 on loopback.
5. Use `docs/activate.md` to test configs and renewal. Start a new exit before the entry. Verify services and listeners. From the entry, check the exit's TLS certificate using its domain and port.

On failure, use `docs/troubleshooting.md`. Restore access first. If permissions block you, give the user the host, exact command or console setting and expected result. Recheck before continuing.

## Install the entry website

In step 3.2 of `docs/entry.md`, use this checkout's `templates/index.html`. It is a standalone movie catalog with local demo dialogs. In the deployed copy, replace every occurrence of `Framebay` with the supplied site domain (normally the entry hostname). Use the bare hostname without a scheme, port or path. If no domain is supplied for the page, keep `Framebay`. The real entry domain is still required for Nginx and TLS.

Install the rendered file at `/var/www/site/index.html`. Verify the page title through Nginx on 127.0.0.1:8080 with the entry Host header. Leave the repository template unchanged.

## Test from the client

Follow `docs/client.md` with TLS verification and short timeouts.

| Test                                                                     | Expected result                                                 |
| ------------------------------------------------------------------------ | --------------------------------------------------------------- |
| Direct HTTPS to the entry domain                                         | HTTP 200 with the expected site name and movie catalog          |
| Valid client UUID, IP lookup through SOCKS5 with remote DNS              | Exit public IP                                                  |
| Same lookup with a fresh, unregistered UUID                              | No tunnel. Nginx may close the fallback connection without HTML |
| Valid UUID, reachable `.ru` site and a reachable IP listed in `geoip:ru` | Both blocked, no destination content                            |

Check the blocked targets directly first, then repeat the allowed lookup after testing. Mark inconclusive results as unverified.

Stop the test client and remove its temporary files. Report the new SSH command, temporary credential status, test results, skipped checks and remaining user actions. Omit secrets.
