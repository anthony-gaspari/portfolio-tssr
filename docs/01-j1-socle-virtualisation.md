# 01 — J1 · Socle de virtualisation `hyp01`

**Machine :** ASUS STRIX X99, Xeon E5-2650 v3, 32 Go DDR4, NVMe 256 Go, GTX 1050 Ti
**Système :** Proxmox VE 9
**État :** Réalisé — recette validée
**Version :** 1.4 — Août 2026

---

## 1. Objectif du jalon

Installer et sécuriser l'hyperviseur **avant** qu'il n'héberge le moindre service.

---

## 2. Installation

### 2.1 Prérequis BIOS

| Réglage | Valeur | Motif |
|---|---|---|
| Intel VT-x | Activé | Virtualisation |
| Intel VT-d (IOMMU) | Activé | Affectation du GPU à une machine virtuelle |
| Above 4G Decoding | Activé | Requis pour l'affectation du GPU |
| CSM / Legacy Boot | Désactivé | Démarrage UEFI |
| Secure Boot | Désactivé | Évite les blocages de modules |
| Restore on AC Power Loss | Power On | Redémarrage automatique après coupure |

> La pile de la carte mère a été remplacée : elle ne conservait plus les réglages, ce qui aurait
> fait perdre l'IOMMU à chaque coupure de courant — et rendu le passage direct du GPU défaillant
> de façon apparemment aléatoire.

### 2.2 Paramètres retenus

| Champ | Valeur | Motif |
|---|---|---|
| Système de fichiers | `zfs` | Contrôle d'intégrité des données et instantanés |
| Disque cible | NVMe uniquement | Les disques de données sont débranchés pendant l'installation |
| `ashift` | 12 | Alignement sur secteurs de 4 Ko — non rattrapable sans réinstallation |
| `compress` | `lz4` | Compression transparente, coût processeur négligeable |
| `hdsize` | 225 Go | 10 % non partitionné : réserve de blocs pour le nivellement d'usure |
| Cache ZFS (ARC) | 3200 Mo | Laisse la mémoire aux machines virtuelles |
| Nom d'hôte | `hyp01.internal` | Convention de nommage |
| Pin network interface name | Activé | L'ajout d'une carte PCIe ne renomme pas les interfaces existantes |

### 2.3 Après installation

**Dépôts logiciels** — les deux dépôts `enterprise` sont désactivés, le dépôt `no-subscription`
ajouté. Sans cette correction, aucune mise à jour n'est possible.

**Paramètres de démarrage** — ajout dans `/etc/kernel/cmdline` :

```
intel_iommu=on iommu=pt
```

```bash
proxmox-boot-tool refresh && reboot
```

---

## 3. Vérification matérielle

### 3.1 IOMMU

```bash
cat /proc/cmdline
```

→ `intel_iommu=on iommu=pt` présent.

### 3.2 Isolation du GPU

```bash
for d in /sys/kernel/iommu_groups/*/devices/*; do
  n=${d#*/iommu_groups/*}; n=${n%%/*}
  printf 'IOMMU group %s ' "$n"
  lspci -nns "${d##*/}"
done | sort -h -k3 | grep -i nvidia
```

**Résultat :**

```
IOMMU group 32  01:00.0  NVIDIA GP107 [GeForce GTX 1050 Ti]
IOMMU group 32  01:00.1  NVIDIA GP107GL High Definition Audio Controller
```

La carte graphique et sa fonction audio constituent un groupe à elles seules.
**L'affectation directe à une machine virtuelle est possible sans mesure de contournement.**

### 3.3 Constats sur le disque système

| Indicateur | Valeur | Lecture |
|---|---|---|
| Heures de fonctionnement | 4 364 | Disque non neuf |
| Usure des cellules | 1 % | Faible |
| Erreurs d'intégrité | 0 | Aucune |
| **Arrêts non propres** | **1 185** | Anormalement élevé |

Le compteur a été contre-vérifié avec un second outil, puis validé empiriquement : un arrêt propre
incrémente les cycles d'alimentation sans faire bouger les arrêts non propres. **Le compteur est
fiable et la valeur est réelle**, héritée d'un usage antérieur — le disque avait été vendu comme
neuf.

Le disque est conservé mais placé sous seuil de supervision. Si le compteur repart, c'est le disque
qu'il faut remplacer, pas l'alimentation.

---

## 4. Sécurisation

> **Règle appliquée :** toute modification d'un mécanisme d'authentification est validée sur une
> session parallèle avant fermeture de la session en cours.

### 4.1 Double authentification

TOTP activé sur `root@pam` et sur le compte d'administration nommé. Clés secrètes conservées dans
le coffre de mots de passe, application d'authentification distincte du coffre.

**Procédure de secours**, depuis la console physique :

```bash
pveum user tfa delete root@pam
```

### 4.2 Compte d'administration nommé

Un compte `adm-<initiales>` est créé pour l'usage quotidien. `root` est réservé au dépannage.

**Motif :** les journaux permettent d'identifier qui a effectué quelle action. Avec un usage
exclusif de `root`, toute trace est anonyme.

Les droits sont portés par un **groupe** `administrateurs`, pas par l'utilisateur : ajouter ou
retirer un administrateur ne demande qu'une modification d'appartenance.

Les champs nom et prénom sont laissés vides — aucune donnée personnelle inutile.

### 4.3 Accès SSH

Clé ed25519 déposée depuis le poste d'administration, testée, puis authentification par mot de
passe désactivée.

`/etc/ssh/sshd_config.d/99-durcissement.conf` :

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
```

**Validation :**

| Test | Résultat attendu | Obtenu |
|---|---|---|
| Connexion par clé | Accès accordé | Conforme |
| Connexion sans clé | `Permission denied (publickey)` | Conforme |

### 4.4 Notifications

Les alertes système sont acheminées par un compte de messagerie dédié à l'infrastructure, distinct
de la messagerie personnelle.

| Paramètre | Valeur |
|---|---|
| Serveur | SMTP en TLS, port 465 |
| Authentification | Mot de passe d'application, non le mot de passe du compte |
| Destinataire | Adresse personnelle de l'administrateur |
| Routage | Règle par défaut modifiée pour utiliser cette cible |

**Motif du compte dédié :** le mot de passe est stocké en clair dans la configuration du serveur.
En cas de compromission, seul ce compte est exposé — et il ne permet que l'envoi de courrier.

Le routage doit être modifié explicitement : sans cela, la cible existe mais aucune alerte ne
l'utilise. Test d'envoi réalisé et reçu.

### 4.5 Surveillance des disques

```bash
systemctl is-enabled smartd && systemctl is-active smartd
```

→ actif.

---

## 5. Incidents rencontrés

| Symptôme | Cause | Résolution |
|---|---|---|
| Échec de connexion SSH après réinstallation | Empreinte du serveur modifiée — protection contre l'usurpation, fonctionnement normal | `ssh-keygen -R <adresse>` puis revalidation de l'empreinte |
| Erreur « caractère de contrôle inattendu » à l'enregistrement d'une configuration | Caractère invisible introduit par un copier-coller depuis un navigateur | Saisie manuelle du champ |
| BIOS perdant ses réglages à chaque coupure | Pile de carte mère épuisée | Remplacement |
| Interruption d'un test SMART long | Micro-coupure secteur | Test relancé ; incident versé au dossier justifiant l'onduleur |

> **Enseignement :** se méfier du copier-coller dans les champs de configuration. Un caractère
> invisible ne se voit pas à l'écran mais fait échouer l'enregistrement.

---

## 6. Recette du jalon

| Élément | État |
|---|---|
| Proxmox VE sur ZFS | Conforme |
| Dépôts corrigés, système à jour | Conforme |
| IOMMU actif, GPU isolé dans son propre groupe | Conforme |
| Double authentification | Conforme |
| Compte nommé, droits par groupe | Conforme |
| SSH par clé uniquement | Conforme |
| Notifications testées et routées | Conforme |
| Surveillance disques active | Conforme |
| Pools de stockage créés et déclarés | Conforme |

**Reste à faire, tracé :** mot de passe BIOS, restriction de l'accès à l'interface web au VLAN 10
et activation du pare-feu applicatif — ces deux derniers points nécessitent le réseau segmenté (J3).

---

## 7. Organisation du stockage à l'issue du jalon

| Pool | Support | Capacité | Usage |
|---|---|---|---|
| `rpool` | NVMe 256 Go | 212 Go | Hyperviseur et disques système des VM |
| `data-vms` | 2 × WD10EZEX agrégés | 1,76 To | Enregistrements vidéo |
| `data-cld` | Samsung 1 To | 899 Go | Stockage de fichiers |
