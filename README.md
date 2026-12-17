# VPN Torrent Store (Umbrel)

Community App Store com **qBittorrent** atrás do **Gluetun**, com kill switch.

## Como o kill switch funciona (2 camadas)
1. `network_mode: "service:gluetun"` — o qBittorrent **não tem rede própria**; usa só a stack do Gluetun. Se o Gluetun parar, o cliente fica sem rede.
2. Firewall do Gluetun (`FIREWALL_ENABLED_DISABLING_IT_SHOOTS_YOU_IN_YOUR_FOOT=on`) — bloqueia qualquer tráfego que não saia pelo túnel VPN. Se o túnel cair, nada sai. Só a porta do WebUI e a rede docker do Umbrel (`${NETWORK_IP}/16`) estão abertas.

## Instalação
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

## Credenciais
Utilizador: `umbrel`. A password é gerada uma vez por instalação (`APP_PASSWORD`) e aparece na popup de credenciais da app no Umbrel. O arranque do contentor escreve o hash dessa password em `qBittorrent.conf`, por isso não há password temporária nos logs.

## Verificar por SSH (opcional)
```bash
# logs do Gluetun — deve mostrar "Public IP address is x.x.x.x (...)"
docker logs vpn-qbittorrent_gluetun_1 --tail 30

# IP visto de dentro do contentor torrent (tem de ser o da VPN)
docker exec vpn-qbittorrent_gluetun_1 wget -qO- https://ipinfo.io

# healthcheck do Gluetun
docker inspect --format='{{.State.Health.Status}}' vpn-qbittorrent_gluetun_1
```

## Testar o kill switch
```bash
docker stop vpn-qbittorrent_gluetun_1          # o qBittorrent fica sem rede
# ou bloquear a VPN sem parar o contentor:
docker exec vpn-qbittorrent_gluetun_1 wget -T5 -qO- https://ipinfo.io   # deve falhar se o túnel estiver em baixo
```
Também podes usar um torrent de teste de IP (ex.: ipleak.net) — só deve aparecer o IP da VPN.

## Notas
- **Estrutura (igual às apps oficiais)**: `${APP_DATA_DIR}/data/config` (config do qBittorrent), `${APP_DATA_DIR}/data/gluetun` (estado do Gluetun).
- **Portas**: o WebUI interno é servido em `8080` pelo contentor do Gluetun e exposto pelo `app_proxy` no port `8097` do Umbrel (livre no App Store oficial; `8095` pertence ao AdGuard Home).
- **Portas de peers**: não se publica nenhuma porta no host, porque o tráfego tem de sair só pela VPN. Usa port forwarding do fornecedor (`VPN_PORT_FORWARDING=on` ou `FIREWALL_VPN_INPUT_PORTS=<porta>`) e define a mesma porta no qBittorrent.
- **Imagens pinadas**: qBittorrent (`ghcr.io/hotio/qbittorrent`, a mesma do pacote oficial) e Gluetun com tag + digest multi-arch (`amd64`/`arm64`).
- **Sem acesso direto pela LAN**: o WebUI passa sempre pelo `app_proxy` do Umbrel.
