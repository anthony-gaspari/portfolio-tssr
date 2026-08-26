# 02 — Architecture réseau

**Version :** 1.4 — Août 2026

---

## 1. Principe de segmentation

Le réseau est découpé en six domaines de confiance. Un équipement n'appartient pas à un VLAN selon
sa nature technique, mais selon **le niveau de confiance qu'on lui accorde** et **ce à quoi il a
légitimement besoin de parler**.

Plan d'adressage : `10.42.0.0/16`, le **troisième octet reprend l'identifiant 802.1Q**.
Une adresse suffit à identifier le domaine de confiance de la machine, sans consulter la
documentation — un détail qui compte à 3 h du matin devant des journaux.

| VLAN | Nom | Sous-réseau | Contenu | Sortie Internet |
|---|---|---|---|---|
| 10 | Administration | `10.42.10.0/24` | fw01, hyp01, bck01, switch, borne Wi-Fi | Restreinte |
| 20 | Serveurs | `10.42.20.0/24` | VM et conteneurs applicatifs | Liste blanche |
| 30 | Postes | `10.42.30.0/24` | Ordinateurs, téléphones, téléviseurs | Autorisée |
| 40 | Objets connectés | `10.42.40.0/24` | Capteurs, sondes, assistants vocaux | Bloquée |
| 50 | Caméras | `10.42.50.0/24` | cam01 à cam08 | Bloquée |
| 60 | Invités | `10.42.60.0/24` | Équipements tiers, visiteurs | Autorisée |

Les adresses des hôtes sont attribuées par réservation statique, hors de la plage dynamique du
DHCP. Le détail des adresses unitaires n'est pas publié dans cette version du document.

---

## 2. Topologie

```
                          Internet
                              |
                    Box opérateur (CG-NAT, double NAT)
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
           hyp01                     fibre monomode OS2 (~50 m)
        Proxmox VE                          |
                                     swp01 — switch PoE (baie 6U déportée)
                                            |
                                     cam01 ... cam08 (Cat6 extérieur, PoE)
```

Le pare-feu est le **seul point de routage entre domaines**. Aucun flux inter-VLAN ne peut
contourner sa politique : le switch transporte les VLAN en trunk mais ne route rien.

---

## 3. Choix d'équipements

### 3.1 Pare-feu physique, non virtualisé

Héberger pfSense sur l'hyperviseur aurait économisé une machine. C'est un anti-pattern en
production : toute opération de maintenance sur l'hyperviseur — mise à jour, redémarrage, incident
de stockage — coupe l'accès Internet des utilisateurs **et** l'accès distant qui permettrait de réparer.

Le pare-feu est donc une machine physique séparée, avec sa configuration exportée et une procédure
de remise en service documentée.

### 3.2 Carte réseau

Une Intel i350-T4 (4 ports) équipe `fw01`. Le choix d'une carte serveur Intel plutôt que de cartes
grand public tient au support natif du marquage 802.1Q, à la stabilité des pilotes et à la
répartition des interruptions sur plusieurs files.

L'interface Realtek intégrée est réservée au WAN, où le débit est plafonné par la ligne de toute
façon.

### 3.3 Switch cœur

Sélectionné sur trois critères, dans cet ordre :

1. **Bruit** — aucun local technique dédié. Modèle sans ventilateur, 0 dBA.
2. **Fonctionnalités** — 802.1Q, SNMP, listes de contrôle d'accès, inspection ARP.
3. **Coût** — matériel d'occasion professionnel plutôt que neuf grand public.

L'inspection ARP est retenue parce qu'elle bloque l'empoisonnement de cache ARP, qui reste le moyen
le plus simple d'intercepter du trafic à l'intérieur d'un VLAN.

---

## 4. Résolution de noms

Tout le trafic DNS sortant est intercepté par une **redirection transparente** vers `dns01`.

Un équipement configuré en dur sur un résolveur public — pratique courante des objets connectés et
des téléviseurs — se retrouve malgré lui filtré et journalisé. Les points d'accès DoH connus sont
bloqués au niveau du pare-feu afin que le contournement ne soit pas trivial.

---

## 5. Conventions de nommage

Format : `<rôle><numéro>.internal`

`hyp01`, `fw01`, `bck01`, `swc01`, `swp01`, `apw01`, `cam01`…`cam08`, `dom01`, `vms01`, `cld01`,
`aut01`, `dns01`, `rpx01`, `sup01`, `log01`, `doc01`, `mqt01`, `zig01`.

Le domaine `.internal` est réservé par l'ICANN pour les réseaux privés. Contrairement à `.local`,
il n'entre pas en conflit avec la découverte mDNS massivement utilisée par les équipements
domotiques.

Comptes d'administration : `adm-<initiales>`, distincts des comptes de service. Les champs nom et
prénom sont laissés vides — aucune donnée personnelle inutile.

---

## 6. Extension extérieure

Propriété étendue, local intermédiaire à mi-parcours, électricité déjà présente.

| Segment | Support | Justification |
|---|---|---|
| Bâtiment principal → local (~50 m) | Fibre monomode OS2 pré-connectorisée, 4 brins, gaine extérieure enterrée | Supprime tout risque de différence de potentiel entre deux bâtiments. Un parafoudre ne protège pas contre ce que le cuivre transporte sur 50 m. |
| Local → caméras (courte distance) | Cuivre Cat6 extérieur, PoE direct | Distance courte, alimentation par le switch PoE, pas de bloc secteur à l'extérieur. |

Trois fourreaux sont posés : fibre, électricité, et un fourreau vide de réserve — rouvrir une
tranchée coûte plus cher que le fourreau.
