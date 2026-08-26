# 03 — Matrice de flux

**Version :** 1.4 — Août 2026

---

## 1. Principe

Le pare-feu applique un **refus par défaut** (`deny all`) sur toutes les interfaces. Chaque
autorisation est une règle explicite, nommée et journalisée. Une règle sans nom est une règle que
personne ne saura supprimer dans six mois.

Légende : `●` autorisé — `◐` restreint (ports et machines nommés) — `✕` bloqué

---

## 2. Matrice

Lecture **ligne → colonne**.

| Source ↓ / Destination → | 10 Admin | 20 Serveurs | 30 Postes | 40 Objets | 50 Caméras | 60 Invités | Internet |
|---|---|---|---|---|---|---|---|
| **10 · Administration** | — | ● | ✕ | ◐ | ◐ | ✕ | ◐ |
| **20 · Serveurs** | ◐ | — | ✕ | ◐ | ◐ | ✕ | ◐ |
| **30 · Postes** | ✕ | ◐ | — | ◐ | ✕ | ✕ | ● |
| **40 · Objets connectés** | ✕ | ◐ | ✕ | — | ✕ | ✕ | ✕ |
| **50 · Caméras** | ◐ | ✕ | ✕ | ✕ | — | ✕ | ✕ |
| **60 · Invités** | ✕ | ✕ | ✕ | ✕ | ✕ | — | ● |
| **Internet** | ◐ | ✕ | ✕ | ✕ | ✕ | ✕ | — |

---

## 3. Détail des autorisations restreintes

| Flux | Protocole / port | Justification |
|---|---|---|
| Poste d'administration → VLAN 10 | TCP 22, 443, 8006 | Administration de l'hyperviseur, du pare-feu et du switch. Source restreinte à une adresse réservée, sessions journalisées. |
| `vms01` → VLAN 50 | TCP 554, 80 · UDP 3702 | Seule machine autorisée à joindre les caméras : flux RTSP et découverte ONVIF. Aucune autre source du VLAN 20 n'y accède. |
| VLAN 50 → `fw01` | UDP 123 | Synchronisation horaire — indispensable à l'horodatage des enregistrements. Unique flux sortant du réseau caméras. |
| VLAN 40 → `mqt01` | TCP 1883 / 8883 | Publication des capteurs vers le courtier MQTT. Les objets ne joignent aucune autre machine du VLAN 20. |
| VLAN 30 → `rpx01` | TCP 443 | Les services ne sont joignables que par le reverse proxy, en TLS, jamais en direct sur leur port applicatif. |
| VLAN 20 → Internet | TCP 443 · UDP 123 | Liste blanche : dépôts de paquets, validation ACME DNS-01, horloge. Toute autre destination est refusée et journalisée. |
| Internet → `fw01` | UDP · port non standard | WireGuard. Unique port ouvert de l'infrastructure — le numéro réel n'est pas publié. |

---

## 4. Conséquence assumée sur les caméras

Le blocage total du VLAN 50 vers Internet **rend inopérante l'application mobile du constructeur**.
C'est le résultat recherché.

Ces caméras établissent par défaut un tunnel sortant vers une infrastructure tierce hors Union
européenne, ce qui revient à confier un flux vidéo intérieur à un opérateur sur lequel on n'a aucun
contrôle, aucune visibilité et aucun recours.

L'accès aux images se fait exclusivement via Frigate, en local ou à travers le VPN.

**Effet de bord accepté :** la mise à jour du firmware des caméras devient manuelle. Elle est
inscrite au plan de maintenance semestriel, câble en main, plutôt que laissée à un mécanisme
automatique qui suppose un accès sortant permanent.

---

## 5. Ce que la matrice protège concrètement

| Scénario | Sans segmentation | Avec cette matrice |
|---|---|---|
| Caméra compromise par un firmware vulnérable | Accès à tout le réseau local et à Internet | Ne peut joindre que l'horloge du pare-feu. Aucun rebond possible. |
| Objet connecté rappelant un serveur tiers | Sortie libre, télémétrie non maîtrisée | Sortie bloquée par défaut, liste blanche documentée si un usage l'exige |
| Poste utilisateur infecté | Accès aux interfaces d'administration | Aucun accès au VLAN 10. Services applicatifs uniquement via le reverse proxy en TLS. |
| Appareil d'un visiteur | Visibilité sur tout le réseau | Internet uniquement, isolation entre clients du même VLAN |
| Serveur applicatif compromis | Rebond vers les postes et l'administration | Sortie en liste blanche, aucun accès aux postes, accès à l'administration limité à la supervision |
