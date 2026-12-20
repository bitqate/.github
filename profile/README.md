<p align="center">
  <img src="./banner.png" alt="BitQate: Deployments you can trust." width="100%">
</p>

<p align="center">
  Hosting for apps, databases, game servers, mail and VPSes, on our own hardware in Montréal.<br>
  Paid per resource, from a prepaid balance. No plan tiers.
</p>

<p align="center">
  <a href="https://www.bitqate.com">Website</a> ·
  <a href="https://portal.bitqate.com/register">Portal</a> ·
  <a href="https://www.bitqate.com/docs">Docs</a> ·
  <a href="https://www.bitqate.com/cli">CLI</a> ·
  <a href="https://www.bitqate.com/news">News</a> ·
  <a href="https://status.bitqate.com">Status</a>
</p>

---

### Deploy from your terminal

```sh
npm i -g @bitqate/cli     # or: uv tool install bitqate
bitqate deploy
```

The CLI also reads an existing `fly.toml`, `render.yaml`, Railway config or Compose file.

### Security

Connections to BitQate and its nodes use post-quantum `X25519MLKEM768` key exchange.
Container backups are encrypted with AES-256 on the node, with keys sealed by ML-KEM-1024 + X25519.
Read [what is and isn't post-quantum yet](https://www.bitqate.com/news/post-quantum-by-default).

### Open source

| Repository | |
| --- | --- |
| [**cli**](https://github.com/bitqate/cli) | The `bitqate` command-line tool |
| [**bast**](https://github.com/bitqate/bast) | Browse SSH hosts, sync cloud VMs, manage keys and connect from the terminal |

---

<p align="center">
  <sub>
    Something down? Check <a href="https://status.bitqate.com">status.bitqate.com</a>.
    Need help? Open a ticket in the <a href="https://portal.bitqate.com/tickets">portal</a> or write to <a href="mailto:support@bitqate.com">support@bitqate.com</a>.
  </sub>
</p>
