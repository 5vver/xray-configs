# 5. Connect your device

## 5.1 Add a connection

In your app, create a **VLESS** connection. Use the **client UUID** from step 3.3. Keep the relay UUID on the servers.

| Setting | Value |
| --- | --- |
| Address and SNI | Entry domain |
| Port | `443` |
| UUID | Client UUID |
| Transport | TCP / RAW |
| TLS | On, verify certificate |
| ALPN | `http/1.1` |
| VLESS encryption | `none` |
| Flow | Leave empty |

<details>
<summary>Using Xray from a terminal instead?</summary>

**Laptop** — Run from the repo folder.

```sh
install -m 600 templates/client.example.json ~/xray-client.json
# Press i to edit.
vim ~/xray-client.json
```

Replace `REPLACE_WITH_ENTRY_DOMAIN` twice and `REPLACE_WITH_A_UNIQUE_PRIVATE_CLIENT_UUID` once. Press **Esc**, type `:wq` and press **Enter**. Then start Xray.

```sh
xray run -config ~/xray-client.json
```

Set your browser's SOCKS5 proxy to `127.0.0.1`, port `1080`. Enable DNS through SOCKS. Only apps using this proxy send traffic through Xray.

</details>

## 5.2 Check the result

1. **Disconnect** and open the entry domain in a browser. Expect **Welcome** over HTTPS.
2. **Connect** and open an IP lookup site. Expect the exit server's public IP.
3. **Stay connected** and try a working `.ru` site. It should fail.

The block applies to destinations. If your entry domain ends in `.ru`, disconnect to view its website.

[Something wrong?](troubleshooting.md)
