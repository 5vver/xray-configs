# Xray on Ubuntu 24.04

Your device → **Entry server** → **Exit server** → Internet

The entry server also shows a simple website to visitors. Both servers use VLESS over TCP with TLS.

| Step | Where |
| --- | --- |
| 1. [Secure SSH and install Xray](docs/ubuntu.md) | Each new server |
| 2. [Prepare the exit](docs/exit.md) | Exit server |
| 3. [Set up the website and connect to the exit](docs/entry.md) | Entry server |
| 4. [Start Xray and enable certificate renewal](docs/activate.md) | New exit first, then entry |
| 5. [Connect and test](docs/client.md) | Your device |

SSH keys are optional. [Choose a password or an SSH key](docs/ubuntu.md#13-choose-one-login-method) in step 1.3.

For agent-assisted setup, use [the Xray cascade skill](.agents/skills/setup-xray-cascade/SKILL.md).

Already have an exit? Run step 1 on the entry only, then use the existing server option in step 2.

Replace values in `[BRACKETS]` before running a command. Keep real domains, keys and passwords out of [templates](templates/).

[SSH recovery and troubleshooting](docs/troubleshooting.md)
