# 00 — Présentation du projet

**Auteur :** Anthony Gaspari — Technicien supérieur systèmes & réseaux (BTS TSSR)
**Version :** 1.4 — Août 2026

---

## 1. Objectif

Mettre en place une infrastructure informatique domestique complète : réseau segmenté,
virtualisation, vidéosurveillance, domotique et sauvegardes, avec les exigences d'un environnement
de production.

---

## 2. Ce que le projet doit permettre

| Objectif | Résultat attendu |
|---|---|
| Réseau segmenté et filtré | Tout le trafic passe par un pare-feu. Chaque catégorie d'équipement dans son propre réseau |
| Vidéosurveillance | 8 caméras, enregistrement continu, une semaine d'historique |
| Domotique | Pilotage local de la maison, assistants vocaux sans cloud |
| Protection des données | Trois copies, deux supports, une hors du domicile. Restaurations testées |
| Accès distant | VPN chiffré, aucun service exposé sur Internet |

---

## 3. Contraintes

| Contrainte | Conséquence |
|---|---|
| Aucun local technique dédié | Matériel silencieux, sans ventilateur quand c'est possible |
| Utilisateurs non techniques | Internet ne doit pas dépendre du redémarrage d'un serveur |
| Budget limité | Matériel de récupération en phase de validation |
| Ligne opérateur en CG-NAT | Aucun flux entrant possible en IPv4 |
| Réseau électrique instable | Onduleur avec régulation de tension requis |

---

## 4. Matériel

### 4.1 Approche

L'infrastructure est d'abord montée avec du matériel de récupération, afin de valider l'architecture
et de mesurer les besoins réels en volumétrie. Le dimensionnement définitif interviendra ensuite,
sur la base de mesures — pas d'estimations.

### 4.2 Machines

| Nom | Configuration | Rôle |
|---|---|---|
| `hyp01` | ASUS STRIX X99, Xeon E5-2650 v3, 32 Go, NVMe 256 Go, GTX 1050 Ti | Hyperviseur Proxmox VE |
| `fw01` | Core i5-3330, 8 Go, carte Intel i350-T4 (4 ports) | Pare-feu pfSense |
| `bck01` | Core i5-3330, 8 Go, 250 Go + 1 To | Serveur de sauvegarde |

### 4.3 Disques — qualifiés au SMART avant mise en service

| Modèle | Capacité | Heures | Technologie | Affectation |
|---|---|---|---|---|
| NVMe A8P | 256 Go | 4 364 | NVMe sans cache DRAM | Système `hyp01` |
| WD10EZEX (×2) | 1 To chacun | 22 613 / 17 526 | CMR 7200 tr | Vidéosurveillance |
| WD10SPZX | 1 To | 6 763 | SMR 5400 tr | Sauvegardes |
| Samsung ST1000LM024 | 1 To | 31 068 | CMR 5400 tr | Stockage de fichiers |
| Hitachi 7K320 (×2) | 250 Go | — | CMR 7200 tr | Systèmes `fw01` et `bck01` |

Tous les disques 1 To ont passé un test de surface complet sans erreur. Les relevés sont conservés
comme référence : c'est la seule façon de distinguer plus tard une dérive d'un défaut préexistant.

### 4.4 À acquérir

| Poste | Priorité |
|---|---|
| Onduleur line-interactive 700 VA | 1 |
| Switch cœur managé 24 ports + SFP, sans ventilateur | 2 |
| Borne Wi-Fi multi-SSID avec VLAN par SSID | 3 |
| Switch PoE, caméras, capteurs | 4 |

---

## 5. Plan par jalons

| Jalon | Contenu | État |
|---|---|---|
| **J1** | Socle de virtualisation — installation et sécurisation de `hyp01` | Réalisé |
| **J2** | Stockage — qualification et organisation des disques | Réalisé |
| **J3** | Réseau — pare-feu, switch, VLAN | En cours |
| **J4** | Sauvegardes — dépôt PBS et test de restauration | En cours |
| **J5** | Services techniques — DNS, reverse proxy, supervision | Planifié |
| **J6** | Vidéosurveillance — Frigate et caméras | Planifié |
| **J7** | Domotique — Home Assistant, capteurs | Planifié |
| **J8** | Services utilisateurs — Nextcloud, automatisations | Planifié |

**Les sauvegardes (J4) précèdent la mise en service des applications.** Aucune donnée de production
ne sera saisie avant qu'une restauration ait été testée.

---

## 6. Points ouverts

| Sujet | Situation |
|---|---|
| CG-NAT opérateur | Aucun flux entrant en IPv4. Demande de retour en IPv4 publique formulée. Repli : VPN en IPv6 sur préfixe délégué, ou relais externe |
| Mode pont sur la box | Non disponible sur ce firmware. Fonctionnement en routeur cascade avec double NAT |
| Liaison vers le point le plus éloigné de la propriété | Fibre monomode vers un local intermédiaire, puis cuivre PoE vers les caméras |

---

## 7. Coût d'exploitation

Environ **307 € par an**, électricité comprise, hors amortissement du matériel. Le poste est suivi
comme un coût de service : il conditionne les arbitrages d'extension.
