# 04 — Sauvegarde et reprise d'activité

**Version :** 1.4 — Août 2026

---

## 1. Règle appliquée

> Une sauvegarde non testée n'est pas une sauvegarde.

**Aucune donnée de production n'est saisie dans un service tant qu'une restauration complète n'a
pas été réalisée et vérifiée.** Concrètement, le jalon sauvegarde (J4) précède le déploiement des
applications (J5 à J8) — l'ordre inverse, pourtant le plus courant, revient à découvrir que la
sauvegarde ne fonctionne pas le jour où on en a besoin.

---

## 2. Stratégie 3-2-1

Trois copies des données, sur deux types de support, dont une hors du domicile.

| Copie | Support | Localisation | Protège contre |
|---|---|---|---|
| 1 | Production sur `hyp01` (ZFS) | Baie principale | Corruption de bloc, erreur applicative — via instantanés |
| 2 | Dépôt PBS sur `bck01` | Machine physique séparée | Panne de l'hyperviseur, perte d'un pool |
| 3 | Disque USB chiffré, hors ligne | Hors baie, déconnecté | Rançongiciel, effacement propagé, surtension |
| 4 | Dépôt distant chiffré | Hors du domicile | Incendie, dégât des eaux, vol |

**Le serveur de sauvegarde est une machine physique distincte de l'hyperviseur.** Une sauvegarde
hébergée sur le système qu'elle protège ne protège de rien.

La copie 3 est **hors ligne par conception** : c'est la seule protection réelle contre un
rançongiciel qui chiffrerait tout ce qui est atteignable depuis le réseau, dépôt de sauvegarde
compris.

---

## 3. Objectifs de service

| Indicateur | Cible | Mise en œuvre |
|---|---|---|
| **RPO** — perte de données maximale acceptée | 24 h | Sauvegarde quotidienne planifiée hors des heures d'usage |
| **RTO** — délai de remise en service | 4 h | Procédure de restauration écrite et chronométrée |
| **Rétention** | 7 / 4 / 6 | Sept quotidiennes, quatre hebdomadaires, six mensuelles |

Sauvegarde incrémentale permanente avec déduplication : seuls les blocs modifiés transitent, et la
restauration reste ponctuelle sur n'importe quel instantané.

---

## 4. Périmètre

| Élément | Sauvegardé | Motif |
|---|---|---|
| Hyperviseur et disques système des VM | Oui | Cœur de la reconstruction |
| Stockage de fichiers (`cld01`) | Oui | Donnée de production irremplaçable |
| Configuration du pare-feu | Oui | Export XML versionné, hors du dépôt public |
| Configuration domotique | Oui | Des mois de réglages non reproductibles automatiquement |
| **Enregistrements vidéo** | **Non — décision explicite** | 216 Go/jour pour une donnée à durée de vie de 8 jours. Le stockage vidéo est un tampon circulaire, pas une donnée de production. |

L'exclusion de la vidéo est **documentée comme une décision**, pas laissée à l'interprétation.
C'est la différence entre un périmètre défini et un oubli.

---

## 5. Vérification

| Contrôle | Fréquence | Déclencheur d'alerte |
|---|---|---|
| Résultat des tâches de sauvegarde | Quotidienne | Alerte si aucune sauvegarde **réussie** depuis 26 h |
| Vérification d'intégrité du dépôt | Hebdomadaire | Toute erreur de somme de contrôle |
| **Test de restauration complet** | Trimestrielle | Restauration d'une VM sur un environnement isolé, chronométrée et consignée |
| Rotation du support hors ligne | Mensuelle | Consignée au registre d'exploitation |

La supervision porte sur le **succès** de la sauvegarde, pas sur son exécution. Une tâche qui se
lance tous les jours et échoue tous les jours produit exactement les mêmes journaux qu'une tâche
qui fonctionne, si on ne regarde que le déclenchement.

---

## 6. Accès distant

Un seul point d'entrée : un tunnel **WireGuard**, en UDP, arrivant sur le pare-feu.
Aucune interface d'administration, aucun service applicatif n'est publié sur Internet.

### Contrainte opérateur

La ligne est en **CG-NAT** : l'adresse WAN affichée par la box est une adresse privée, aucun flux
entrant IPv4 n'est possible, et le menu de redirection de ports a disparu de l'interface. Le mode
pont n'existe pas sur ce firmware.

| Piste | État |
|---|---|
| Demande de retour en IPv4 publique auprès de l'opérateur (support niveau 2, gratuit) | Formulée |
| WireGuard sur le préfixe IPv6 délégué | Solution retenue — préfixe distinct confirmé côté DMZ |
| Relais WireGuard sur serveur externe (4-5 €/mois) | Repli documenté |

Le VPN débouche dans un réseau restreint, pas au cœur de l'administration : un poste distant
compromis n'obtient pas les droits d'administration par le seul fait d'être dans le tunnel.

---

## 7. Procédure de reprise — résumé

1. Remise sous tension du matériel (redémarrage automatique configuré au BIOS).
2. Restauration de la configuration du pare-feu depuis l'export XML → le réseau et le filtrage sont rétablis.
3. Réinstallation de l'hyperviseur si nécessaire, avec les paramètres ZFS consignés au J1.
4. Restauration des VM depuis le dépôt PBS, par ordre de priorité : `dns01`, `rpx01`, puis les services utilisateurs.
5. Vérification fonctionnelle service par service, consignée.

Cible : **4 heures**. La procédure détaillée est maintenue dans la documentation d'exploitation
et rejouée à chaque test trimestriel.
