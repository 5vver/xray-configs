---
name: setup-xray-cascade
description: Set up and test an Xray cascade server on Ubuntu 24.04 over SSH. Use when asked to deploy an entry relay, connect it to an existing VLESS exit, or configure both nodes.
---

# Set up an Xray cascade

Follow the [xray-configs guide](https://github.com/5vver/xray-configs#readme). Use `README.md`, `docs/` and `templates/` from the same checkout.

## Ask only for missing details

- Which nodes should I configure? Get the entry domain and outbound IP, plus the exit domain, port and outbound IP. If the user manages the exit, ask them to confirm the settings in `docs/exit.md`. Leave it untouched.
- When creating or restyling the entry website, ask once if the palette is unknown. “What colors would you like for the site? For example, dark blue with cyan accents, charcoal with orange, or a light theme. You can also give me a favorite color or a hex code.” Accept free-form preferences. Keep the existing palette for unrelated updates. Skip this question for exit-only work.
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

Generate a coordinated palette from the user's preference. A single color or mood is enough. Default to dark if no brightness is specified. If the user has no preference, keep the current palette or use the template's charcoal and orange for a new site.

In a deployment copy, set the first `:root` palette in `templates/index.html`. Choose a base and related surface, contrasting text and muted text, then a matching accent, button, hover, button text and rating color. For dark blue, try navy backgrounds, cool white text and a cyan accent. Match `color-scheme` to the theme. Use CSS color values only. Check normal text and both button states for at least 4.5:1 contrast, then preview the hero, navigation, movie cards and dialogs on desktop and mobile. Pass the themed copy as `SITE_TEMPLATE` in step 3.2 so the name substitution preserves the colors.

In step 3.2 of `docs/entry.md`, render a copy of this checkout's `templates/index.html`. Replace every `Framebay` with the domain's name alone. Never include `.ru`, `.com`, `.co.uk` or any other domain suffix in a site label. For example, `example.ru`, `example.com` and `www.example.co.uk` all display `example`. For an entry on a subdomain, set `SITE_DOMAIN` to the base domain before rendering. Keep `Framebay` if no domain is supplied.

Keep the full entry hostname for Nginx, TLS and the Host header. Install the rendered file at `/var/www/site/index.html` and verify the short label in the title, header, footer and account dialog through Nginx on 127.0.0.1:8080 and public HTTPS. Leave the repository template unchanged.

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
