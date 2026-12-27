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

1. **Disconnect.** Open the entry domain over HTTPS. Expect the movie catalog with the site name from [step 3.2](entry.md#32-install-the-website). Find a working `.ru` site and a reachable Russian IP listed in `geoip:ru` for step 3.
2. **Connect.** Open an IP lookup site. Expect the exit's outbound public IP.
3. Try the same site and IP from step 1 through the proxy. Neither should return content. Use the same protocol and port as before.
4. Copy the client profile and change only its UUID to a new, unregistered one. The IP lookup through this profile must fail. Nginx can close an invalid VLESS request without showing the page.
5. Switch back to the original profile. Repeat step 2, then delete the test profile.

Use fresh requests and disable direct fallback in your app. If the direct requests or either valid IP lookup fail, the block test is inconclusive.

The block applies to destinations. If your entry domain ends in `.ru`, disconnect to view its website.

[Something wrong?](troubleshooting.md)
