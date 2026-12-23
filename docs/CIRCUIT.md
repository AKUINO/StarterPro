# Architecture et Nomenclature du Circuit — AKUINO StarterPro

Ce document détaille le parcours hydraulique et thermique du pasteurisateur continu **StarterPro** de l'entrée jusqu'à la sortie, afin de servir de base à l'assemblage, à la maintenance et aux calculs de pertes de charge et d'échanges thermiques.

> **Note de version :** La nomenclature des vannes et évents (`Vent.*`, `Vider.*`, `Régu`) reprend la convention établie dans le manuel d'utilisation d'avril. Les éléments signalés par `*(à vérifier)*` concernent l'architecture avant simplification/compactage et devront être confirmés selon la version finale du châssis.

---

## 1. Schéma de principe du parcours (Entrée → Sortie)

```mermaid
flowchart LR
    T1["T1: Alimentation gravitaire<br/>Bidon tampon (3-5 m / 0,4 bar)"] --> T2["T2: Échangeur coaxial (côté froid)<br/>Espace annulaire PEX-A / Inox (25 m)"]
    T2 -->|"Vent.A / Vider.A / Vider.B"| T3["T3: Cuve de chauffe (bain-marie)<br/>Serpentin Inox (18 m)<br/>Consigne = T_cible + 5 °C"]
    T3 --> T4["T4: Tube de maintien (chambrage)<br/>LLDPE isolé en zone sèche (15 s)"]
    T4 --> T5["T5: Échangeur coaxial (côté chaud)<br/>Tube Inox continu int. (25 m)"]
    T5 -->|"Vider.C / Vider.D / Vent.C"| T6["T6: Sortie OUT & Conditionnement<br/>Pince de Mohr / Vanne de rejet"]
```

---

## 2. Découpage par tronçons homogènes (Base pour calculs)

Chaque tronçon correspond à une géométrie et un matériau homogènes pour faciliter le calcul des volumes morts, des vitesses d'écoulement, des pertes de charge et des transferts thermiques.

| Tronçon | Sous-ensemble | Matériau & Dimensions connues | Longueur | Rôle & Notes d'assemblage |
| :--- | :--- | :--- | :--- | :--- |
| **T1** | Alimentation gravitaire | Bidon tampon + tuyau souple LLDPE (`Ø 16 x 13 mm` env.) | `[à compléter]` | Placé à 3–5 m de hauteur (0,4 bar constant). Limite la mousse et supprime la régulation électronique de débit. |
| **T2** | Échangeur de récupération (côté froid) | Espace annulaire entre gaine externe **PEX-A** (`26 x 20 mm`) et tube inox interne (`12,5 mm` ext.) | **25 m** | Préchauffage du lait cru par le lait pasteurisé (sortie vers ~65 °C selon T° entrée). |
| **T3** | Serpentin de chauffe (bain-marie) | Tube **Inox continu** sans soudure interne (`Ø 12,5 mm` ext., ép. `0,5 mm`, `Ø 11,5 mm` int.) | **18 m** | Immergé dans une cuve chauffée à **+5 °C au-dessus de la consigne** (ex. 80 °C pour lait à 75 °C, 90 °C pour yaourt à 85 °C). **Espacement recommandé : 5 à 10 mm entre spires.** |
| **T4** | Tube de maintien (chambrage) | **LLDPE / Parker Liquifit** (`Ø 13 mm` int. env.), isolé thermiquement | Min. **11,3 m** (pour 15 s) | **Doit rester en « zone sèche »** (hors de la cuve bain-marie) pour éviter le ramollissement du plastique et l'inversion du gradient thermique (encrassement). |
| **T5** | Échangeur de récupération (côté chaud) | Tube **Inox continu** sans soudure interne (`Ø 12,5 mm` ext., ép. `0,5 mm`, `Ø 11,5 mm` int.) | **25 m** | Refroidissement du produit pasteurisé vers ~15–40 °C (écart d'environ 10 °C au-dessus de la T° d'entrée). |
| **T6** | Sortie `OUT`, rejet & purge | Tuyau souple + pince d'arrêt (pince de Mohr) + vannes de vidange | `[à compléter]` | Sortie vers conditionnement puis passage immédiat en chambre froide (< 6 °C) si lait frais. |

---

## 3. Nomenclature des organes de commande, évents et vidanges

Cette convention d'étiquetage physique (colliers/étiquettes directement fixés sur la machine) permet à l'opérateur d'exécuter les purges, la récupération de fin de lot et le nettoyage sans erreur.

| Repère | Type | Localisation / Raccordement | Fonction opérationnelle |
| :--- | :--- | :--- | :--- |
| **`Entrée`** | Raccord rapide | Entrée principale du circuit (base échangeur / jonction tuyau pompe) | Connexion du tuyau d'alimentation lait cru ou de la pompe NEP (type Gardena pour le kit de rinçage). |
| **`OUT`** | Sortie | Extrémité finale du circuit (avec **pince de Mohr**) | Écoulement du produit pasteurisé ou retour vers le seau de collecte en mode nettoyage/rinçage. |
| **`Vent.A`** | Évent | Sortie du circuit extérieur de l'échangeur (point haut) | Permet de vider le circuit extérieur de l'échangeur vers l'entrée de la cuve de chauffe (en combinaison avec `Vider.A`) afin de pasteuriser le lait résiduel. |
| **`Vent.B`** | Évent | Sommet du pasteurisateur | À ouvrir en premier (sens antihoraire) lors de la vidange complète pour libérer la colonne de liquide. |
| **`Vent.C`** | Évent | Zone de sortie / point bas *(à vérifier)* | **Ne pas ouvrir en cours d'écoulement.** À ouvrir uniquement lorsque l'écoulement s'arrête pour finir de casser le vide. |
| **`Vider.A`** | Vanne | Liaison échangeur → cuve de chauffe | Utilisée avec `Vent.A` pour pousser/vidanger le lait vers la cuve de chauffe. |
| **`Vider.B`** | Vanne | Juste avant l'entrée du serpentin de la cuve de chauffe | Permet d'évacuer le peu de lait qui n'a plus assez de pression gravitaire pour être pasteurisé. |
| **`Vider.C`** | Vanne (bleue) | Niveau de l'échangeur | Vidange partielle de l'échangeur lors du cycle de nettoyage/vidange. |
| **`Vider.D`** | Vanne | Sortie / contrôle d'écoulement | Vanne principale pour contrôler l'écoulement et récupérer le lait déjà pasteurisé en fin de cycle. |
| **`Régu`** | Robinet (bleu) *(à vérifier)* | Dérivation vers le seau de régulation | Permet d'envoyer de l'eau ou du détergent pour rincer le seau de régulation et ses tuyaux. |

---

## 4. Équipements périphériques et instrumentation

* **Pompe de nettoyage (NEP) :** Pompe centrifuge alimentaire réversible type **Rover Pompe** (interrupteur à bascule à l'arrière permettant l'inversion du sens de rotation). Débit de lavage visé : ~75 cm/s dans l'inox (environ 280 L/h).
* **Contrôleur de température :** Boîtier **Inkbird** (doubles afficheurs PV/SV, ex. 21,5 °C / 75,0 °C) couplé à une sonde immergée dans la cuve de chauffe et une colonne lumineuse d'alerte (verte/rouge). Le thermostat intégré à la cuve suffit pour les rinçages/nettoyages, mais pas pour la précision requise en pasteurisation.
* **Capteur « MIN » *(à vérifier)* :** Sécurité de niveau sur le circuit de régulation (en cas de blocage de la pompe au démarrage, déconnecter puis reconnecter le capteur).
* **Banque d'images recommandée (`docs/images/`) :**
  * `inkbird_colonne.jpg` — Contrôleur et voyant rouge/vert
  * `entree_raccord.jpg` — Étiquette `Entrée` sur té rapide
  * `robinet_regu.jpg` — Robinet bleu `Régu` et dérivation
  * `pince_mohr.jpg` — Pince d'arrêt sur tuyau de sortie
  * `rover_pompe_switch.jpg` — Interrupteur inverseur de la pompe

---

## 5. Règles d'assemblage et vigilance sanitaire

1. **Interdiction absolue du chlore :** L'inox 304 subit une corrosion par piqûres (*pitting*) au contact du chlore / de l'eau de Javel.
2. **Pas de raccords à sertir restrictifs en petit diamètre :** Les raccords multicouches 16 mm étranglent la section de passage jusqu'à 66 %, provoquant cisaillement/barattage du lait et zones d'ombre impossibles à nettoyer. Privilégier les raccords à passage intégral ou le cintrage.
3. **Spires espacées :** Dans la cuve de chauffe, maintenir un espace de **5 à 10 mm** entre chaque spire du serpentin inox pour permettre la convection thermique.
4. **Données à compléter pour le simulateur (`circuit.csv`) :** Longueurs exactes des flexibles de liaison (`T1`, `T6`), altitudes précises des points d'entrée/sortie et des vannes, épaisseur exacte de l'isolant du tube de maintien (`T4`).