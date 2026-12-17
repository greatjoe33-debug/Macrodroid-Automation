# Macrodroid-Automation
Claude and Joe AutoProduction
# Inventaire matériel et logiciel

> Note de sécurité : aucun identifiant sensible (IMEI, EID, clés, mots de passe) n'est consigné ici.

## Téléphones Android

### Google Pixel 9 Pro (Appareil principal)
- **OS :** Android 17 (build `CP4A.261205.008.B2`)[span_0](start_span)[span_0](end_span)
- **Batterie :** ~95 % de la capacité originale
- **Réseau :** SIM 1 Videotron ; Tailscale actif[span_1](start_span)[span_1](end_span)
- **Root & modules :** Root actif avec Magisk `31.1 (31100)`, Zygisk activé, Ramdisk activé[span_2](start_span)[span_2](end_span)
  - Modules listés : `JamesDSP Manager` (v6.6), `Systemless Hosts` (1.0), `Vector` (v2.2 JingMatrix, framework Xposed Android 8.1–17)[span_3](start_span)[span_3](end_span)
- **Outils d'automatisation & système :** MacroDroid, Key Mapper, Shizuku, Termux, Termux:API, Termux:Boot, Canta, JamesDSP, Solid Explorer[span_4](start_span)[span_4](end_span)

### Samsung Galaxy S23 (Appareil secondaire)
- **OS :** Android 17 / One UI 9
- **Rôle :** Appareil secondaire

## Machines et homelab (Debian / Tailscale)

### `nexus` (ex `rick-docker` / `Rick`)
- **Matériel :** Ciara Astro SN-6310, i5-7500T, 16 Go RAM, SSD Micron 1 To (~1 % utilisé)
- **Système :** Debian 13, noyau `6.12.121`, Docker `29.10.1`, Compose `5.8.1`, Tailscale `1.106.4`
- **Réseau :** `enp3s0` = `192.168.2.34`, Tailscale = `100.89.56.15`
- **Services :** SSH, Tailscale, Docker, `unattended-upgrades` actifs ; aucun service en échec

### `interlinked` (ex `the-nexus`, renommée le 13 déc 2026)
- **Rôle :** Cloud et centrale (migration progressive vers `nexus` engagée en déc 2026)
- **Matériel :** HP Pavilion p7-1519c, i5-3330 (4 cœurs), 8 Go RAM, Radeon HD 7870 ; disque système 220 Go (~37 % utilisé) et disque de données 916 Go monté sur `/srv/nexus-data` (~4 % utilisé ; se fier à la taille plutôt qu'aux lettres `sda`/`sdb`)
- **Système :** Debian 13, noyau `6.12.121`, Tailscale `1.106.4` (réinstallé et vérifié le 14 déc 2026)
- **Réseau :** `enp4s0` = `192.168.2.106` (peut changer), Tailscale = `100.64.20.27` (accès depuis `nexus` via `ssh interlinked`)
- **État Docker / services (relevé déc 2026) :** Docker retiré via `apt` dans le journal ; vérifier l'état réel des services avant toute dépendance réseau. Services/conteneurs précédemment relevés : Nextcloud 32 + MariaDB 11.4 (Tailscale Serve 443 vers `127.0.0.1:8081`), AdGuard Home (DNS 53, web `100.64.20.27:3000`), Syncthing 2.1.7 (`100.64.20.27:22000`, web `127.0.0.1:8384`), Uptime Kuma 2 (`:3001`, volume `uptime-kuma` à préserver), Netdata (`:19999`), `joe-portal` (`100.64.20.27:8080`), Questix (`127.0.0.1:8090`). Homarr et RomM arrêtés (`/srv/nexus-data/romm` encore présent).
- **Hors Docker :** Ollama (`127.0.0.1:11434`, projet abandonné, service encore actif), `wolfenwire-web` (`100.64.20.27:8088`, actif ; timer `wolfenwire-poll` désactivé, ne pas réactiver sans accord), Cockpit (`:9090`).
