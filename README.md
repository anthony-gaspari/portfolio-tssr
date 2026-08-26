# Infrastructure 10.42

**Dossier d'architecture technique — infrastructure segmentée, virtualisée et sauvegardée, conçue avec les exigences d'un environnement de production.**

Anthony Gaspari — Technicien supérieur systèmes & réseaux (BTS TSSR)
Version 1.4 — Août 2026

> **Dossier en ligne, mise en page complète : https://anthony-gaspari.github.io/portfolio-tssr/**
>
> Procédure de mise à jour du site : [MISE-EN-LIGNE.md](MISE-EN-LIGNE.md)

---

## En bref

| | |
|---|---|
| **Réseaux segmentés** | 6 VLAN 802.1Q, plan d'adressage `10.42.0.0/16` |
| **Machines physiques** | 3 (pare-feu, hyperviseur, sauvegarde) + 12 services virtualisés |
| **Flux entrants depuis Internet** | 1 seul — WireGuard (port non publié) |
| **Objectifs de reprise** | RPO 24 h / RTO 4 h |
| **Coût d'exploitation** | ≈ 307 € / an |

Un réseau domestique classique est un unique domaine de diffusion où une caméra à firmware opaque,
un ordinateur portable et un serveur de fichiers se parlent librement et sortent tous sur Internet
sans contrôle. Ce projet reconstruit ce réseau selon les principes appliqués en production —
**segmentation, moindre privilège, journalisation, sauvegarde testée** — sur du matériel de
récupération, dans un environnement non dédié, derrière une ligne opérateur en CG-NAT.

---

## Sommaire de la documentation

| Document | Contenu |
|---|---|
| [00 — Présentation du projet](docs/00-presentation.md) | Objectifs, contraintes, matériel, plan par jalons |
| [01 — J1 · Socle de virtualisation](docs/01-j1-socle-virtualisation.md) | Installation et durcissement de l'hyperviseur, procès-verbal de recette |
| [02 — Architecture réseau](docs/02-architecture-reseau.md) | Segmentation, plan d'adressage, conventions de nommage |
| [03 — Matrice de flux](docs/03-matrice-flux.md) | Politique de filtrage en liste blanche, détail des autorisations |
| [04 — Sauvegarde et reprise](docs/04-sauvegarde-reprise.md) | Stratégie 3-2-1, RPO/RTO, accès distant |
| [05 — Sécurité et conformité](docs/05-securite-conformite.md) | Durcissement, référentiels ANSSI, CNIL/RGPD, ITIL |
| [06 — Arbitrages assumés](docs/06-arbitrages-assumes.md) | Ce qui n'est pas redondé, pourquoi, et comment c'est compensé |

---

## Architecture réseau

Le plan d'adressage utilise `10.42.0.0/16` avec une règle de lecture immédiate :
**le troisième octet est le numéro de VLAN**. Une adresse suffit à identifier le domaine de
confiance de la machine, sans consulter la documentation.

| VLAN | Nom | Sous-réseau | Contenu | Sortie Internet |
|---|---|---|---|---|
| 10 | Administration | `10.42.10.0/24` | fw01, hyp01, bck01, switch, borne Wi-Fi | Restreinte |
| 20 | Serveurs | `10.42.20.0/24` | VM et conteneurs applicatifs | Liste blanche |
| 30 | Postes | `10.42.30.0/24` | Ordinateurs, téléphones, téléviseurs | Autorisée |
| 40 | Objets connectés | `10.42.40.0/24` | Capteurs, sondes, assistants vocaux | Bloquée |
| 50 | Caméras | `10.42.50.0/24` | cam01 à cam08 | Bloquée |
| 60 | Invités | `10.42.60.0/24` | Équipements tiers, visiteurs | Autorisée |

```
                          Internet
                              |
                    Box opérateur (CG-NAT)
                              |                 <--- WireGuard UDP/IPv6
                    fw01 — pfSense                    (seul flux entrant)
                    Intel i350-T4
                              |  trunk 802.1Q
                    swc01 — switch cœur managé
                              |
   +----------+----------+----+-----+----------+----------+
   |          |          |          |          |          |
 VLAN 10   VLAN 20    VLAN 30    VLAN 40    VLAN 50    VLAN 60
  Admin    Serveurs    Postes     Objets    Caméras    Invités
              |                              |
           hyp01                     fibre OS2 (~50 m)
        Proxmox VE                          |
                                     swp01 — switch PoE
                                            |
                                     cam01 ... cam08
```

Le pare-feu est le seul point de routage entre domaines : aucun flux inter-VLAN ne peut contourner
sa politique.

---

## Matériel

| Hôte | Rôle | Configuration | Système |
|---|---|---|---|
| `hyp01` | Hyperviseur | ASUS STRIX X99 · Xeon E5-2650 v3 · 32 Go DDR4 · NVMe 256 Go · GTX 1050 Ti | Proxmox VE 9 sur ZFS |
| `fw01` | Pare-feu | Core i5-3330 · 8 Go DDR3 · Intel i350-T4 (4 ports) | pfSense CE sur ZFS |
| `bck01` | Sauvegarde | Core i5-3330 · 8 Go DDR3 · 250 Go système + 1 To données | Proxmox Backup Server |
| `swc01` | Switch cœur | 24 ports gigabit managé · 2 SFP · sans ventilateur | Firmware constructeur |

**Le pare-feu n'est pas virtualisé.** Toute opération de maintenance sur l'hyperviseur couperait
l'accès Internet des utilisateurs et, accessoirement, l'accès distant qui permettrait de réparer.

---

## Catalogue de services

Machine virtuelle lorsque l'isolation ou un accès matériel direct est nécessaire, conteneur lorsque
le service est léger et sans état. Aucun service n'est publié sur Internet.

| Hôte | Service | Type |
|---|---|---|
| `dns01` | Résolveur interne + filtrage | Conteneur |
| `rpx01` | Reverse proxy, TLS via ACME DNS-01 | Conteneur |
| `vms01` | Frigate — vidéosurveillance, GPU en passage direct | VM |
| `dom01` | Home Assistant | VM |
| `mqt01` | Mosquitto (MQTT) | Conteneur |
| `zig01` | Zigbee2MQTT | Conteneur |
| `cld01` | Nextcloud | VM |
| `aut01` | n8n — automatisations | VM |
| `sup01` | Zabbix — supervision | VM |
| `log01` | Journalisation centralisée | VM |
| `doc01` | Wiki.js — documentation | Conteneur |
| `ia01` | Ollama — conditionnel | VM |

---

## Avancement

| Jalon | Contenu | État |
|---|---|---|
| **J1** | Socle de virtualisation — installation et durcissement de `hyp01` | Réalisé |
| **J2** | Stockage — qualification SMART, création des pools | Réalisé |
| **J3** | Pare-feu et segmentation — VLAN, matrice de flux | En cours |
| **J4** | Sauvegarde et restauration — dépôt PBS, premier test | En cours |
| **J5** | Services techniques — DNS, reverse proxy, supervision | Planifié |
| **J6** | Vidéosurveillance — Frigate, caméras | Planifié |
| **J7** | Domotique — Home Assistant, Zigbee, capteurs | Planifié |
| **J8** | Services utilisateurs — Nextcloud, automatisations | Planifié |

**Règle de gouvernance :** aucune donnée de production n'est saisie dans un service tant qu'une
restauration complète n'a pas été réalisée et vérifiée. Le jalon sauvegarde précède donc le
déploiement des applications.

---

## Compétences mises en œuvre

**Réseau** — VLAN 802.1Q, trunk/accès, routage inter-VLAN, pfSense, filtrage en liste blanche,
NAT et double NAT, DHCP/DNS, WireGuard, IPv6 et préfixe délégué, plan d'adressage, fibre monomode
et SFP, PoE.

**Systèmes & virtualisation** — Proxmox VE, KVM/LXC, ZFS, IOMMU/VFIO, passage direct GPU et USB,
Debian, SSH durci, systemd, smartctl/nvme-cli, reverse proxy et TLS.

**Sécurité** — segmentation réseau, moindre privilège, authentification forte, gestion des secrets,
journalisation centralisée, durcissement, référentiels ANSSI, RGPD/CNIL, analyse de risque.

**Exploitation & méthode** — supervision Zabbix, sauvegarde PBS, RPO/RTO, test de restauration,
gestion des changements, gestion des incidents, documentation ITIL, découpage en jalons,
chiffrage et arbitrage.

---

## Note sur ce dépôt

Ce dépôt contient la documentation d'architecture, pas la configuration en production.
Aucun secret, aucune clé, aucune adresse publique ni sauvegarde de configuration brute n'y figure —
c'est une contrainte de sécurité, pas un oubli de contenu.

**Version publique anonymisée.** Publier la documentation d'une infrastructure est en soi une
exposition : un dossier trop précis devient une carte pour qui cherche un point d'entrée. Ont été
retirés de cette version : identité et localisation, description du site et de ses occupants,
marques des équipements terminaux, numéros de version exacts, adresses unitaires des hôtes et
numéro du port VPN. Les principes d'architecture, les arbitrages et les chiffres de dimensionnement
sont conservés intégralement — ce sont eux qui portent la démonstration.

Le tri entre ce qui se publie et ce qui ne se publie pas fait partie du travail documentaire.

---

## Contact

Anthony Gaspari — antho.gspr@gmail.com
Technicien supérieur systèmes & réseaux (BTS TSSR)
