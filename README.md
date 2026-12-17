# VPN Torrent Store (Umbrel)

Community App Store with **qBittorrent** behind **Gluetun**, with a kill switch.

## 🇬🇧 English

### How the kill switch works (2 layers)
1. `network_mode: "service:gluetun"` — qBittorrent has **no network of its own**; it only uses Gluetun's network stack. If Gluetun stops, the client has no network.
2. Gluetun firewall (`FIREWALL_ENABLED_DISABLING_IT_SHOOTS_YOU_IN_YOUR_FOOT=on`) — blocks any traffic that does not go through the VPN tunnel. If the tunnel drops, nothing leaves. Only the WebUI port and Umbrel's Docker network (`${NETWORK_IP}/16`) are open.

### Installation
1. On Umbrel: **App Store → ⋯ → Community App Stores → Add** and paste `https://github.com/maurorcn/umbrel-app-store-vpn`.
2. Install **qBittorrent (VPN)**.
3. Open the app settings on Umbrel (**⋯ → Settings**) and configure the VPN:
   - `VPN_SERVICE_PROVIDER` (required, e.g. `airvpn`, `mullvad`, `protonvpn`)
   - `VPN_TYPE` (`wireguard` or `openvpn`)
   - Provider keys/credentials (`WIREGUARD_PRIVATE_KEY`, `WIREGUARD_ADDRESSES`, ...)
   - Server filters (`SERVER_COUNTRIES`, `SERVER_CITIES`, `SERVER_NAMES`)
   - Port forwarding (`VPN_PORT_FORWARDING` or `FIREWALL_VPN_INPUT_PORTS`)
4. Save the settings; Umbrel restarts the app with the new configuration.

Gluetun is always enabled (kill switch); what you can turn on/off in the settings is VPN port forwarding. Without `VPN_SERVICE_PROVIDER`, Gluetun does not connect and qBittorrent has no network (by design).

### Credentials
Username: `umbrel`. The password is generated once per installation (`APP_PASSWORD`) and shown in Umbrel's app credentials popup. Container startup writes that password's hash into `qBittorrent.conf`, so there is no temporary password in the logs.

### Verify over SSH (optional)
```bash
# Gluetun logs — should show "Public IP address is x.x.x.x (...)"
docker logs vpn-qbittorrent_gluetun_1 --tail 30

# IP seen from inside the torrent container (must be the VPN IP)
docker exec vpn-qbittorrent_gluetun_1 wget -qO- https://ipinfo.io

# Gluetun healthcheck
docker inspect --format='{{.State.Health.Status}}' vpn-qbittorrent_gluetun_1
```

### Test the kill switch
```bash
docker stop vpn-qbittorrent_gluetun_1          # qBittorrent loses network
# or block the VPN without stopping the container:
docker exec vpn-qbittorrent_gluetun_1 wget -T5 -qO- https://ipinfo.io   # must fail if the tunnel is down
```
You can also use an IP-check torrent (e.g. ipleak.net) — only the VPN IP should appear.

### Notes
- **Layout (same as official apps)**: `${APP_DATA_DIR}/data/config` (qBittorrent config), `${APP_DATA_DIR}/data/gluetun` (Gluetun state).
- **Ports**: the internal WebUI is served on `8080` by the Gluetun container and exposed by `app_proxy` on Umbrel port `8097` (free in the official App Store; `8095` belongs to AdGuard Home).
- **Peer ports**: no port is published on the host, because traffic must leave only through the VPN. Use the provider's port forwarding (`VPN_PORT_FORWARDING=on` or `FIREWALL_VPN_INPUT_PORTS=<port>`) and set the same port in qBittorrent.
- **Pinned images**: qBittorrent (`ghcr.io/hotio/qbittorrent`, the same as the official package) and Gluetun with multi-arch tag + digest (`amd64`/`arm64`).
- **No direct LAN access**: the WebUI always goes through Umbrel's `app_proxy`.

---

## 🇵🇹 Português

### Como o kill switch funciona (2 camadas)
1. `network_mode: "service:gluetun"` — o qBittorrent **não tem rede própria**; usa só a stack do Gluetun. Se o Gluetun parar, o cliente fica sem rede.
2. Firewall do Gluetun (`FIREWALL_ENABLED_DISABLING_IT_SHOOTS_YOU_IN_YOUR_FOOT=on`) — bloqueia qualquer tráfego que não saia pelo túnel VPN. Se o túnel cair, nada sai. Só a porta do WebUI e a rede docker do Umbrel (`${NETWORK_IP}/16`) estão abertas.

### Instalação
1. No Umbrel: **App Store → ⋯ → Community App Stores → Add** e cola `https://github.com/maurorcn/umbrel-app-store-vpn`.
2. Instala **qBittorrent (VPN)**.
3. Abre as definições da app no Umbrel (**⋯ → Settings**) e configura a VPN:
   - `VPN_SERVICE_PROVIDER` (obrigatório, ex.: `airvpn`, `mullvad`, `protonvpn`)
   - `VPN_TYPE` (`wireguard` ou `openvpn`)
   - Chaves/credenciais do fornecedor (`WIREGUARD_PRIVATE_KEY`, `WIREGUARD_ADDRESSES`, ...)
   - Filtros de servidor (`SERVER_COUNTRIES`, `SERVER_CITIES`, `SERVER_NAMES`)
   - Port forwarding (`VPN_PORT_FORWARDING` ou `FIREWALL_VPN_INPUT_PORTS`)
4. Guarda as definições; o Umbrel reinicia a app com a configuração nova.

O Gluetun está sempre ligado (kill switch); o que se ativa/desativa nas definições é o port forwarding da VPN. Sem `VPN_SERVICE_PROVIDER` o Gluetun não liga e o qBittorrent fica sem rede (por design).

### Credenciais
Utilizador: `umbrel`. A password é gerada uma vez por instalação (`APP_PASSWORD`) e aparece na popup de credenciais da app no Umbrel. O arranque do contentor escreve o hash dessa password em `qBittorrent.conf`, por isso não há password temporária nos logs.

### Verificar por SSH (opcional)
```bash
# logs do Gluetun — deve mostrar "Public IP address is x.x.x.x (...)"
docker logs vpn-qbittorrent_gluetun_1 --tail 30

# IP visto de dentro do contentor torrent (tem de ser o da VPN)
docker exec vpn-qbittorrent_gluetun_1 wget -qO- https://ipinfo.io

# healthcheck do Gluetun
docker inspect --format='{{.State.Health.Status}}' vpn-qbittorrent_gluetun_1
```

### Testar o kill switch
```bash
docker stop vpn-qbittorrent_gluetun_1          # o qBittorrent fica sem rede
# ou bloquear a VPN sem parar o contentor:
docker exec vpn-qbittorrent_gluetun_1 wget -T5 -qO- https://ipinfo.io   # deve falhar se o túnel estiver em baixo
```
Também podes usar um torrent de teste de IP (ex.: ipleak.net) — só deve aparecer o IP da VPN.

### Notas
- **Estrutura (igual às apps oficiais)**: `${APP_DATA_DIR}/data/config` (config do qBittorrent), `${APP_DATA_DIR}/data/gluetun` (estado do Gluetun).
- **Portas**: o WebUI interno é servido em `8080` pelo contentor do Gluetun e exposto pelo `app_proxy` no port `8097` do Umbrel (livre no App Store oficial; `8095` pertence ao AdGuard Home).
- **Portas de peers**: não se publica nenhuma porta no host, porque o tráfego tem de sair só pela VPN. Usa port forwarding do fornecedor (`VPN_PORT_FORWARDING=on` ou `FIREWALL_VPN_INPUT_PORTS=<porta>`) e define a mesma porta no qBittorrent.
- **Imagens pinadas**: qBittorrent (`ghcr.io/hotio/qbittorrent`, a mesma do pacote oficial) e Gluetun com tag + digest multi-arch (`amd64`/`arm64`).
- **Sem acesso direto pela LAN**: o WebUI passa sempre pelo `app_proxy` do Umbrel.
