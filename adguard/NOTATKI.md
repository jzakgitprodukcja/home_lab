# AdGuard Home: notatki

## Jak działa
AdGuard Home to serwer DNS z blokowaniem reklam i śledzenia.
Urządzenia pytają go o adresy stron, a on odrzuca zapytania
do domen z list blokad.

## Instalacja
- Zainstalowany jako usługa systemowa (systemd), nie w Dockerze
- Katalog programu: /opt/AdGuardHome
- Nazwa usługi: AdGuardHome.service
- Sposób instalacji: skrypt oficjalnej strony AdGuardHome
- Panel webowy: port [..] (tylko w sieci lokalnej i przez Tailscale)

## Ustawienia
- Upstream DNS: Cloudflare i Quad9
- Tryb: parallel requests (odporność na timeouty łącza LTE kosztem
  tego, że oba serwery upstream widzą wszystkie zapytania)
- Listy blokad: AdGuard DNS filter (ok. 208 tys. reguł): główna lista reklam i śledzenia, robi większość roboty.
AdAway Default Blocklist: częściowo pokrywa się z powyższą, ale jest mała, więc nie przeszkadza.
CERT Polska (lista złośliwych domen): phishing i malware, ważne dla ochrony domowników przed oszustwami, zwłaszcza polskimi.
Polish filters for Pi-hole: dodatek pod polskie serwisy.
- DHCP: wyłączone (rozdaje router)
- Rate limit: domyslny

## Przydatne komendy
sudo systemctl status AdGuardHome     # stan usługi
sudo systemctl restart AdGuardHome    # restart
sudo journalctl -u AdGuardHome -n 50  # ostatnie logi

## Dostęp spoza domu
Tailscale kieruje zapytania DNS z moich urządzeń na ten serwer
(global nameserver), więc blokowanie działa także na danych mobilnych.

## Problemy i rozwiązania
- Router zawieszał się przy DHCP z AdGuarda. Rozwiązanie: DNS ustawiony
  ręcznie na urządzeniach, DHCP zostaje na routerze.
- W logach pojawiają się sporadyczne błędy dnsproxy (timeouty upstream).
  Przyczyna prawdopodobnie niestabilne łącze LTE.

## Do zrobienia
- Przeanalizować logi z poprzedniego rozruchu (journalctl -b -1)
- Przetestować rate limit

## Czego tu nie ma
Plik AdGuardHome.yaml (hasło administratora i lista klientów)
nie jest w repozytorium
