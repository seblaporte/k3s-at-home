# Réseau : outillage du routeur et d'UniFi

Configuration versionnée du routeur OpenWRT et du contrôleur UniFi. Rien ici n'est appliqué
par Flux : les scripts se lancent à la main depuis le Mac, étape par étape.

L'architecture du réseau (VLAN, câblage, Wi-Fi, pare-feu, DNS, mDNS), les recettes et les
pièges sont décrits dans le site de documentation du hub privé (section Réseau).

| Fichier                                 | Rôle                                                                       |
| --------------------------------------- | -------------------------------------------------------------------------- |
| `plan.yaml`                             | VLAN, zones, transferts et règles de pare-feu (non sensible)               |
| `devices.example.yaml`                  | Modèle de `devices.sops.yaml` (MAC fictives)                               |
| `devices.sops.yaml`                     | Appareils : MAC, VLAN, réservations DHCP, exceptions RADIUS (chiffré)      |
| `openwrt/vlan.sh`                       | Routeur : `steps`, `show`, `plan`, `apply` (retour automatique), `status`, `backup` |
| `openwrt/generate.py`                   | Plan + appareils → script uci d'une étape (appelé par `vlan.sh`)           |
| `openwrt/guard.sh`                      | Sur le routeur : applique, attend la confirmation, sinon restaure          |
| `unifi/unifi.py`                        | Contrôleur UniFi : réseaux, profil RADIUS, MAC Auth, VLAN des SSID, `kick` |
| `cluster/apps/networking/radius-probe/` | Sonde du port RADIUS (CronJob + alerte `RadiusDown`)                       |

## Prérequis

- SSH vers le routeur par clé : hôte `openwrt` dans `~/.ssh/config`.
- `sops` avec la clé GPG du dépôt, `python3` avec PyYAML, `dig`, `task` (`brew install go-task`).
- Trousseau macOS : `openwrt-radius` (secret RADIUS partagé) et `unifi-local` (mot de passe
  du compte local UniFi `claude-automation`). Autres noms : variables `RADIUS_KEYCHAIN` et
  `UNIFI_KEYCHAIN`.

## Routeur : `vlan.sh` et `task network:*`

| Commande                         | Effet                                                  |
| -------------------------------- | ------------------------------------------------------ |
| `task network:steps`             | Liste des étapes                                       |
| `task network:plan STEP=<étape>` | Modifications prévues, rien n'est appliqué             |
| `task network:apply STEP=<étape>` | Sauvegarde, confirmation, retour automatique          |
| `task network:dhcp`              | Réapplique les réservations de `devices.sops.yaml`     |
| `task network:status`            | Sections `vlan_*`, FreeRADIUS, Avahi                   |
| `task network:backup`            | Sauvegarde `sysupgrade -b` vers `~/Backups/openwrt`    |

Sans `task` : `network/openwrt/vlan.sh <commande> <étape>`.

- `plan` avant chaque `apply`.
- `apply` demande deux confirmations au clavier : le lancer dans un vrai terminal, pas avec le
  préfixe `!` de Claude Code. Sans confirmation dans les 180 s (`CONFIRM_TIMEOUT`), ou si le
  routeur ne répond plus, la configuration précédente est restaurée seule.
- La sauvegarde `sysupgrade -b` reste hors du dépôt : elle contient les clés WireGuard.
- `vlan.sh show` affiche le script généré avec les MAC : ne pas coller sa sortie ailleurs.
- Les étapes sont rejouables : chacune supprime puis recrée ses propres sections (`vlan_*`, `dns_*` pour l'étape `dns`).

Test hors ligne, sans le vrai fichier d'appareils :

```bash
DEVICES=network/devices.example.yaml DEVICES_PLAIN=1 \
  network/openwrt/vlan.sh show vlans
```

## UniFi : `unifi.py`

Rien n'est envoyé sans `--apply` : la commande affiche ce qui changerait.

```bash
network/unifi/unifi.py status
network/unifi/unifi.py networks [--apply]
network/unifi/unifi.py radius-profile [--apply]
network/unifi/unifi.py mac-auth "<SSID>" on|off [--apply]
network/unifi/unifi.py ssid-vlan "<SSID>" <VLAN> [--apply]
network/unifi/unifi.py kick <MAC>
```

## `devices.sops.yaml`

Modifié par l'utilisateur seul : `sops network/devices.sops.yaml`. Les champs sont décrits
dans `devices.example.yaml`. `generate.py` refuse un nom ou une MAC en double, une IP hors de
son VLAN et un appareil à la fois `wired` et `radius`.
