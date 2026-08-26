# 06 — Arbitrages assumés

**Version :** 1.4 — Août 2026

---

Cette section est délibérément mise en avant. Une infrastructure qui prétend n'avoir aucune
faiblesse n'a simplement pas été analysée.

Chaque écart par rapport à ce qui serait exigé en production est identifié, qualifié en risque, et
compensé par une mesure de repli. **La colonne « compensation » est ce qui distingue un compromis
maîtrisé d'une négligence.**

---

## 1. Écarts matériels

### 1.1 Mémoire sans correction d'erreur (non ECC)

| | |
|---|---|
| **Attendu en production** | Mémoire ECC |
| **Risque accepté** | Corruption silencieuse en mémoire, non détectée |
| **Pourquoi** | Le processeur et la carte mère de récupération ne supportent pas l'ECC enregistré. Changer de plateforme reviendrait à racheter l'ensemble. |
| **Compensation** | ZFS avec sommes de contrôle sur chaque bloc, vérification périodique des pools, sauvegardes multiples permettant de remonter à un état antérieur sain |

### 1.2 Disque système unique sur l'hyperviseur

| | |
|---|---|
| **Attendu en production** | Miroir de deux disques |
| **Risque accepté** | Indisponibilité de l'hyperviseur sur panne du support |
| **Pourquoi** | Un second NVMe n'a pas été budgété en phase de validation |
| **Compensation** | Sauvegarde quotidienne des VM sur machine séparée, procédure de réinstallation documentée, RTO visé à 4 h. **Le passage en miroir est chiffré et planifié** dès la phase de dimensionnement définitif. |

### 1.3 Alimentations non redondées

| | |
|---|---|
| **Attendu en production** | Double alimentation par machine |
| **Risque accepté** | Arrêt d'un hôte sur défaillance d'alimentation |
| **Compensation** | Onduleur à régulation de tension, arrêt ordonné piloté, alimentation de rechange conservée en stock |

### 1.4 Pare-feu unique

| | |
|---|---|
| **Attendu en production** | Deux pare-feux en haute disponibilité (CARP / pfsync) |
| **Risque accepté** | Coupure totale d'accès sur panne matérielle |
| **Compensation** | Configuration exportée et versionnée, matériel identique disponible, procédure de restauration écrite |
| **Note** | Un second boîtier reste **l'option la moins coûteuse d'amélioration** de la disponibilité globale. Elle est en tête de la liste d'évolution. |

---

## 2. Écarts organisationnels

### 2.1 Administration depuis un poste polyvalent

| | |
|---|---|
| **Attendu en production** | Poste d'administration dédié et durci, sans navigation Internet |
| **Risque accepté** | Compromission du poste ouvrant l'accès à l'administration |
| **Compensation** | Double authentification obligatoire, source d'administration restreinte par adresse, sessions journalisées, clés SSH protégées par phrase de passe |

### 2.2 Absence de site de secours

| | |
|---|---|
| **Attendu en production** | Site de reprise d'activité |
| **Risque accepté** | Perte totale du service sur sinistre du domicile |
| **Compensation** | Copie hors ligne physiquement séparée et copie distante chiffrée. **Les données survivent, le service est reconstruit** — arbitrage explicite entre continuité et intégrité. |

### 2.3 Administrateur unique

| | |
|---|---|
| **Attendu en production** | Astreinte, transfert de compétences, procédures rejouables par un tiers |
| **Risque accepté** | Dépendance à une personne |
| **Compensation** | Documentation rédigée **pour un tiers qui ne connaît pas l'infrastructure**, secrets déposés dans un coffre transmissible, procédures de reprise écrites pas à pas |

---

## 3. Écarts de périmètre

### 3.1 Vidéo non sauvegardée

Décision explicite. 216 Go par jour pour une donnée dont la durée de vie utile est de 8 jours n'a
pas de valeur de restauration. Les deux disques sont agrégés sans redondance et la panne de l'un
d'eux est acceptée comme telle : l'historique vidéo est perdu, aucun autre service n'est affecté.

### 3.2 Authentification centralisée écartée

Un fournisseur d'identité unique a été étudié puis écarté. Avec deux administrateurs et aucun
service exposé, il ajouterait une dépendance critique — plus de fournisseur d'identité, plus
d'accès à rien — pour un gain marginal.

**La décision est datée et consignée** : elle sera réexaminée si le nombre d'utilisateurs ou de
services publiés change. Documenter un refus vaut autant que documenter un déploiement.

### 3.3 Double NAT opérateur

| | |
|---|---|
| **Attendu en production** | Adresse publique routée ou box en mode pont |
| **Risque accepté** | Diagnostic réseau alourdi, aucun flux entrant IPv4 |
| **Compensation** | VPN en IPv6 sur préfixe délégué, relais externe en repli, demande de retour en IPv4 publique formulée auprès de l'opérateur |
| **Statut** | Dette technique identifiée, tracée, avec plan de résorption |

---

## 4. Principe de conception retenu

> À budget contraint, la priorité va systématiquement à ce qui protège les **données** plutôt qu'à
> ce qui protège la **disponibilité**.

Une indisponibilité de quatre heures est acceptable dans ce contexte ; une perte de données ne
l'est pas.

Tous les arbitrages ci-dessus découlent de cette hiérarchie, **posée avant les achats** — pas
justifiée après coup. C'est ce qui explique pourquoi le budget est allé vers un second serveur de
sauvegarde plutôt que vers un second pare-feu, et vers un onduleur à régulation de tension plutôt
que vers de la mémoire supplémentaire.

---

## 5. Ordre de résorption

Si le budget se libère, dans cet ordre :

1. **Onduleur line-interactive** — protège tout le reste, et les relevés SMART justifient l'urgence
2. **Second NVMe en miroir** sur l'hyperviseur — supprime le point de panne unique le plus probable
3. **Support hors ligne et dépôt distant** — complète réellement la règle 3-2-1
4. **Mémoire supplémentaire** — lève la contrainte de densité de services
5. **Second pare-feu en haute disponibilité** — dernière étape, la moins critique une fois les données protégées
