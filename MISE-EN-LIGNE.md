# Remplacer le contenu du site

Objectif : effacer intégralement l'ancienne version du portfolio et la remplacer par ce dossier,
en conservant l'URL publique `https://anthony-gaspari.github.io/portfolio-tssr/`.

Durée : environ 10 minutes, entièrement depuis le navigateur.

---

## Pourquoi supprimer le dépôt plutôt que le vider

Vider un dépôt de ses fichiers ne supprime pas son **historique Git** : chaque version poussée
reste consultable dans l'onglet *Commits*, et l'ancienne page resterait récupérable par n'importe
qui. Pour que l'ancienne version disparaisse réellement, il faut supprimer le dépôt lui-même.

Le nom `portfolio-tssr` est immédiatement réutilisable, donc **l'URL publique et le QR code restent
identiques**.

---

## 1. Supprimer l'ancien dépôt

1. Aller sur le dépôt → onglet **Settings**
2. Descendre tout en bas jusqu'à **Danger Zone**
3. **Delete this repository** → GitHub demande de recopier `anthony-gaspari/portfolio-tssr`
4. Confirmer

> L'opération est irréversible. Si tu veux garder une trace des anciennes captures d'écran
> (`img/Proxmox-vms.jpeg`, `pfsense.jpeg`, `pfsense-rules.jpeg`, `MacG5.jpeg`), **télécharge-les
> avant** : elles sont dans le dossier `img/` du dépôt, et ce sont des preuves visuelles réutilisables
> plus tard, une fois le jalon J3 clôturé.

---

## 2. Recréer le dépôt sous le même nom

1. [github.com/new](https://github.com/new)
2. **Repository name** : `portfolio-tssr` — exactement, minuscules et tiret
3. **Public**
4. Ne cocher **aucune** case (pas de README, pas de .gitignore, pas de licence)
5. **Create repository**

---

## 3. Envoyer les fichiers

Sur la page du dépôt vide, cliquer sur **« uploading an existing file »**.

Glisser-déposer **le contenu** du dossier `depot-github` (pas le dossier lui-même) :

```
index.html
README.md
MISE-EN-LIGNE.md
.gitignore
docs/          (le dossier entier, avec ses 7 fichiers)
```

Le glisser-déposer conserve l'arborescence : le dossier `docs/` est envoyé tel quel.

> Si `.gitignore` n'apparaît pas dans le sélecteur de fichiers (les fichiers commençant par un point
> sont masqués par défaut), glisse-le depuis l'explorateur, ou passe-t'en : il ne sert qu'à te
> protéger de futurs envois accidentels.

Message de commit : `Dossier d'architecture technique v1.4` → **Commit changes**.

---

## 4. Réactiver GitHub Pages

La suppression du dépôt a désactivé Pages. Il faut le réactiver :

1. **Settings** → menu de gauche → **Pages**
2. **Source** : `Deploy from a branch`
3. **Branch** : `main`, dossier `/ (root)` → **Save**
4. Attendre une à deux minutes, recharger : l'URL s'affiche en haut

Vérifier ensuite sur `https://anthony-gaspari.github.io/portfolio-tssr/` que la page affiche bien
**« Infrastructure 10.42 »** et non l'ancien portfolio. Si l'ancienne version s'affiche encore,
c'est le cache du navigateur : recharge avec `Ctrl+Maj+R`, ou ouvre le lien en navigation privée.

---

## 5. Finitions sur la page du dépôt

Roue dentée **About**, en haut à droite de l'onglet Code :

- **Description** : `Dossier d'architecture technique — infrastructure segmentée, virtualisée et sauvegardée`
- **Website** : `https://anthony-gaspari.github.io/portfolio-tssr/`
- **Topics** : `homelab` `pfsense` `proxmox` `vlan` `zfs` `reseau` `documentation` `cybersecurite`

Ces trois champs sont ce qu'un recruteur voit en premier en arrivant sur le dépôt.

---

## 6. Placer le lien

**Sur le CV**, dans le bloc contact ou une rubrique « Projets » :

> **Infrastructure 10.42** — dossier d'architecture technique
> `anthony-gaspari.github.io/portfolio-tssr`

Écrire l'URL sans `https://` : plus court, et tout aussi cliquable dans un PDF. Vérifier que le lien
est bien actif dans le PDF exporté — beaucoup d'exports le cassent.

**En lettre de motivation**, une phrase suffit :

> *« J'ai conçu et documenté une infrastructure complète — segmentation en six VLAN, virtualisation,
> sauvegarde 3-2-1 avec restauration testée — dans les conditions d'un environnement de production.
> Le dossier d'architecture est consultable ici : anthony-gaspari.github.io/portfolio-tssr »*

Le QR code fourni pointe déjà sur cette URL : il reste valable après la suppression et la
recréation du dépôt, puisque le nom ne change pas.

---

## 7. Règles à tenir pour la suite

- **Rien ne vient jamais des machines réelles** : pas d'export XML pfSense, pas de `/etc/`, pas de
  capture non floutée. Le `.gitignore` aide, la discipline fait le reste.
- **L'historique Git est définitif.** Si un secret est poussé par erreur, le supprimer au commit
  suivant ne l'efface pas de l'historique : il faut supprimer le dépôt et le recréer.
- **Mettre à jour le § 12 (Avancement) à chaque jalon clôturé.** C'est la section qui doit rester
  vraie — un recruteur peut revenir sur la page après l'entretien.
- **Ajouter des captures d'écran une fois J3 à J5 recettés.** Une capture de la matrice de flux
  appliquée sur pfSense vaut trois paragraphes de description.
