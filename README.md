# home_lab

Domowy serwer, na którym uczę się administracji Linuksem, sieci i Dockera.

## Sprzęt
- Lenovo IdeaPad 100-15IBD, 8 GB RAM (DDR3L)
- SSD 256 GB (system), NVMe 256 GB w zewnętrznej obudowie USB (dane)

## System i usługi
- Ubuntu Server
- Docker + Docker Compose
- AdGuard Home (DNS, blokowanie reklam)
- Tailscale (VPN, działa za CGNAT, sieć domowa z karty SIM)
- Immich (zdjęcia i filmy domowników)

## Plany
- Kopie zapasowe 3-2-1 (restic)
- Monitoring (Uptime Kuma, Grafana)
- Automatyzacja (Bash, Ansible)

## Struktura repozytorium
- `immich/`: konfiguracja Immicha
- `adguard/`: konfiguracja AdGuard Home
