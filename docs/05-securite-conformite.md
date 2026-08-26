# 05 — Sécurité et conformité

**Version :** 1.4 — Août 2026

---

## 1. Référentiels

Les mesures s'appuient sur le **guide d'hygiène informatique** et les **recommandations relatives à
l'administration sécurisée des systèmes d'information** de l'ANSSI, transposées à l'échelle d'une
infrastructure domestique, ainsi que sur le cadre **CNIL / RGPD** pour la vidéosurveillance et sur
les processus **ITIL** pour l'exploitation.

---

## 2. Mesures de durcissement

| Mesure | Mise en œuvre | Ce qu'elle empêche |
|---|---|---|
| **Comptes nominatifs** | Un compte `adm-<initiales>` par administrateur. `root` réservé au dépannage console. | Des journaux anonymes dans lesquels aucune action n'est imputable. |
| **Droits portés par groupe** | Le rôle est attaché à un groupe, jamais à un utilisateur. | Les droits résiduels lors d'un départ ou d'une réaffectation. |
| **Double authentification** | TOTP sur tous les comptes d'administration. Secrets stockés dans une application distincte du coffre de mots de passe. | La réutilisation d'un mot de passe compromis. Séparer coffre et TOTP évite le point de compromission unique. |
| **SSH par clé uniquement** | Clés ed25519, authentification par mot de passe désactivée, `MaxAuthTries 3`, `LoginGraceTime 30`. | Les attaques par force brute et par dictionnaire. |
| **Validation en session parallèle** | Toute modification d'un mécanisme d'authentification est testée sur une seconde session avant fermeture de la première. | Le verrouillage hors de sa propre machine — cause classique de déplacement physique en urgence. |
| **Refus par défaut** | Politique `deny all` sur toutes les interfaces, autorisations explicites uniquement. | Les flux latéraux non prévus entre équipements de niveaux de confiance différents. |
| **Alertes sur compte dédié** | Messagerie d'infrastructure séparée, mot de passe d'application, portée limitée à l'envoi. | L'exposition de la messagerie personnelle — le secret SMTP est stocké en clair côté serveur. |
| **Gestion des secrets** | Coffre dédié à l'infrastructure, cloisonné du coffre personnel, organisé par machine. | Le mélange des périmètres et la perte de traçabilité des accès. |
| **Surveillance matérielle** | Contrôle SMART automatisé avec alerte par messagerie sur seuil. | La découverte d'une panne disque au moment de la restauration. |
| **Minimisation des données** | Aucune donnée personnelle inutile dans les comptes techniques (nom, prénom laissés vides). | La collecte réflexe d'informations dont le système n'a pas besoin. |
| **Aucun service publié** | Un seul port ouvert sur Internet : WireGuard UDP. | L'exposition d'interfaces d'administration et de services applicatifs à l'analyse automatisée. |

### Note sur les mots de passe

Générés en 20 caractères alphanumériques, sans caractères spéciaux. Le choix est délibéré : les
symboles provoquent des échecs d'échappement dans les scripts shell et les fichiers de
configuration. À longueur équivalente, l'entropie d'un mot de passe alphanumérique de 20 caractères
reste largement au-dessus des seuils recommandés, et il ne casse rien.

---

## 3. Conformité CNIL / RGPD — vidéosurveillance

Un dispositif installé par un particulier à son domicile relève de l'**exception domestique** du
RGPD, à condition de ne filmer que sa propriété.

| Exigence | Mise en œuvre |
|---|---|
| Ne pas filmer la voie publique | Champ de vision des caméras extérieures réglé pour l'exclure |
| Ne pas filmer les propriétés voisines | Masquage de zones activé lorsque le cadrage ne peut être ajusté autrement |
| Durée de conservation limitée | 8 jours, bornée par le dimensionnement du stockage — un tampon circulaire, pas une conservation indéfinie |
| Accès restreint | Accès nominatif aux enregistrements, journalisé |
| Information des personnes | Signalisation à l'entrée de la propriété |

Si un jour un employé de maison ou un prestataire régulier devait être filmé, le régime change :
l'exception domestique ne s'applique plus et une information individuelle formelle devient
obligatoire. Le point est identifié.

---

## 4. Processus ITIL appliqués

| Processus | Mise en œuvre concrète |
|---|---|
| **Gestion des changements** | Aucune modification sans consignation : date, motif, action, résultat, retour arrière possible |
| **Gestion des incidents** | Registre avec symptôme, cause réelle et résolution — pas seulement le contournement |
| **Gestion de la configuration** | Inventaire matériel et logiciel tenu à jour, y compris les relevés SMART de référence |
| **Gestion des mises en production** | Chaque jalon clôturé par une recette documentée avant passage au suivant |
| **Documentation d'exploitation** | Rédigée pour un tiers qui ne connaît pas l'infrastructure — critère de relecture explicite |

---

## 5. Ce qui reste à durcir

Identifié, tracé, non encore fait :

- Mot de passe BIOS sur les trois machines physiques
- Restriction de l'accès à l'interface web de l'hyperviseur au seul VLAN 10 *(nécessite J3)*
- Activation du pare-feu applicatif de Proxmox *(nécessite J3)*
- Chiffrement au repos du dépôt de sauvegardes hors ligne
- Analyse périodique des journaux de refus du pare-feu, automatisée

Cette liste fait partie du dossier au même titre que les mesures en place. Un point de durcissement
non fait mais identifié est un risque géré ; un point non identifié est un risque subi.
