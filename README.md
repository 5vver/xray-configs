# xray-configs

Ubuntu 24.04 LTS templates for a two-server VLESS relay and a public website. Xray terminates TLS on TCP 443. Both VLESS hops use raw TCP with TLS and an empty flow.

```text
ENTRY_DOMAIN:443 → Xray entry
  ├─ Authenticated VLESS → destination checks → Xray exit → internet
  ├─ Blocked destination → drop
  └─ HTTPS fallback → Nginx 127.0.0.1:8080 → static page 127.0.0.1:8081
ENTRY_DOMAIN:80  → Nginx → ACME challenge or HTTPS redirect
```

## Setup order

1. [Secure Ubuntu and install Xray](docs/ubuntu.md) on each fresh VPS. Keep console access until key-only SSH works on port `[RANDOM_PORT]`.
2. [Prepare the exit](docs/exit.md) or register a relay UUID on an existing compatible server.
3. [Set up the entry](docs/entry.md) with Nginx, Let's Encrypt and the cascade.
4. [Configure a client and test](docs/client.md) from your laptop.

Use Xray 26.12.22 or verify compatibility with the current release. Older cores can ignore the firewall settings.

## Values to replace

Keep [the templates](templates/) free of secrets. Edit private copies outside the checkout. The UUID placeholders are deliberately invalid. Generate two different values with `xray uuid`.

| Placeholder | Private copies that need it |
| --- | --- |
| `[USER_NAME]` | Non-root administrator for this host. Use the same name for SSH, SCP and `AllowUsers`. |
| `[RANDOM_PORT]` | [SSH template](templates/domain.conf), both firewalls and laptop SSH commands. Pick once per host. |
| `REPLACE_WITH_A_UNIQUE_PRIVATE_CLIENT_UUID` | [Entry](templates/entry.example.json) inbound and [client](templates/client.example.json) outbound |
| `REPLACE_WITH_A_UNIQUE_PRIVATE_RELAY_UUID` | Entry outbound and [exit](templates/exit.example.json) inbound only |
| `REPLACE_WITH_ENTRY_DOMAIN` | [Nginx](templates/nginx.conf) and both client fields (address and TLS server name). Use the entry certificate hostname. |
| `REPLACE_WITH_EXIT_DOMAIN` | Entry outbound address and TLS server name. Use the exit's certificate hostname. |

Use bare DNS names without a scheme, port or path. The guides use `ENTRY_DOMAIN` and `EXIT_DOMAIN` as shell variables. Keep your real hostnames in the private copies on each machine. The JSON templates require literal substitution before use.

## Traffic policy

- VLESS fallback also receives failed authentication. Only the fixed local website is available there. Invalid clients cannot use the relay. Nginx has no public 443 listener.
- Both servers block proxied destinations matching `.ru`, `.su`, `.рф`, the Russian domain lists, Russian GeoIP ranges or private IP ranges. Client location does not affect access. The public website remains available directly.
- Routing uses visible domains and may resolve destinations on the entry. Hidden names, shared hosting and outdated geodata limit coverage. The exit repeats the checks and applies its outbound firewall to the resolved IP.
- The first outbound denies unmatched traffic. It rewrites denied targets to a loopback literal to avoid resolving their names in that outbound, then blocks TCP and UDP before dialing. Loss of the exit leaves no direct internet route for clients.
