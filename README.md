[English](README.en.md) | [Nederlands](README.nl.md) | Français

# AKUINO / StarterPro — Pasteurisateur en Circuit Continu "Low Tech" (120 à 180 L/h)

Équipement *open hardware* pour la pasteurisation en flux continu (75 °C pendant 15 s — norme sénégalaise — ou 72 à 88 °C selon les produits), conçu pour la transformation laitière et fruitière (jus) artisanale et semi-artisanale en Afrique de l'Ouest (contexte Sénégal : lait frais pasteurisé, *Sow*, yaourt à boire).

> **Statut du projet & Politique de tarification :** L'architecture hydraulique, le modèle mathématique thermique, la nomenclature des pièces et le protocole de nettoyage (NEP) sont en cours de structuration ouverte ci-dessous. L'investissement (CAPEX) est divisé par plus de 4 par rapport aux pasteurisateurs continus industriels importés (~3 500 € départ Europe contre ~15 000 € pour l'équivalent industriel). La marque de commerce AKUINO est négociable sous licence.

---

## 1. Mise en contexte : Utilisateurs et Écosystème de Fabrication

### 1.1 Profil des utilisateurs finaux

- **Cible :** Petites unités de transformation laitière (UTL), coopératives villageoises, groupements d'intérêt économique (GIE) et entrepreneurs ruraux traitant des lots de 100 à 1 000 litres/jour.
- **Production dominante :** Lait frais pasteurisé embouteillé/ensaché, jus de fruits, et laits fermentés (yaourts à boire, *Sow*), où un traitement en continu fermé évite la contamination post-pasteurisation (air, insectes) et limite le « goût de cuit ».
- **Contraintes d'exploitation :**
  - Coût élevé ou instabilité du réseau électrique : cuve de chauffe compatible électricité (2 200 W), chauffe-eau à gaz butane local ou solaire thermique.
  - Absence d'électronique de régulation fragile : le débit de production est régulé par simple **écoulement gravitaire** depuis un bidon tampon en hauteur.
  - Entretien et réparation de premier niveau assurables localement sans outillage propriétaire.

### 1.2 Capacités et contraintes des fabricants locaux

La conception hybride privilégie ce qui est disponible localement (notamment autour de Dakar en Afrique de l'Ouest) et limite l'importation aux composants stratégiques :

- **Approvisionnement local :**
  - **Tubes et chaudronnerie :** Tubes inox 304L/316L droits, tôlerie acier noir/galvanisé pour le châssis, cuves en aluminium fondu ou bacs PEHD rotomoulés pour le stockage.
  - **Plomberie courante :** Tube **PEX-A** (26 x 20 mm) en couronne pour la gaine externe de l'échangeur, isolants (laine de roche, jaquette aluminium) et chauffe-eau instantanés à gaz butane.
- **Composants à importer (forte valeur ajoutée, légers) :**
  - **Pompe alimentaire** centrifuge en acier inoxydable (dédiée au nettoyage NEP et au remplissage du bidon tampon).
  - **Robinetterie et raccords sanitaires** (vannes démontables, raccords rapides, joints silicone/EPDM) et tubes techniques **Parker Liquifit / LLDPE** haute température (jusqu'à 95 °C).
  - **Instrumentation :** Sondes de température (PT100), contrôleur simple et débitmètre (optionnels pour le suivi d'encrassement).

---

## 2. Besoins des utilisateurs, Compromis techniques et Solutions

Chaque choix d'architecture du **StarterPro** résulte d'un arbitrage explicite entre coût d'investissement, performance thermique, sécurité sanitaire et réparabilité :

| Besoin opérationnel | Contrainte / Compromis d'ingénierie | Solution retenue dans `AKUINO/StarterPro` |
| :--- | :--- | :--- |
| **1. Pasteurisation hygiénique sans régulation complexe** | Les pompes volumétriques/péristaltiques et les automates PID coûtent cher et tombent en panne. La mousse générée par la pression et le barattage complique l'ensachage. | **Écoulement gravitaire** depuis un bidon tampon situé à 3–5 m de hauteur (0,4 bar constant) : débit calme et laminaire de 120 à 180 L/h, sans mousse ni régulation électronique. |
| **2. Efficacité énergétique et coût d'exploitation (OPEX)** | Chauffer 100 L de lait en cuve consomme beaucoup d'énergie (gaz ou électricité). Le lait sort chaud et doit être refroidi rapidement. | **Échangeur coaxial « tube dans un tube » (25 m)** : tube inox continu sans soudure interne (Ø 12,5 mm ext., ép. 0,5 mm) inséré dans une gaine PEX-A (26 x 20 mm) cintré en serpentin. Consommation réduite à **< 2 kWh / 100 L**. |
| **3. Tenue mécanique et encrassement du tube de maintien** | Immerger le tube de maintien en LLDPE dans le bain-marie à 85 °C inverse le gradient thermique (précipitation de la lactoglobuline) et ramollit le plastique. | **Tube de maintien (15 s) en « zone sèche » isolée** hors de la cuve de chauffe, permettant un maintien thermique propre en utilisant du **Parker Liquifit / LLDPE** résistant jusqu'à 95 °C. |
| **4. Nettoyage en place (NEP) sans « boîte noire »** | La basse pression en production (laminaire) ne permet pas de décoller le biofilm. Le chlore corrode l'inox 304 par piqûres. | **Boucle NEP dédiée** avec une pompe centrifuge inox (non régulée, flux turbulent à ~75 cm/s, inversion de flux possible 15 min / 15 min) + exclusion stricte du chlore. |

---

## 3. Architecture Hydraulique et Thermique du Système

```mermaid
flowchart LR
    subgraph PREP ["1. Alimentation Gravitaire"]
        BIDON["Bidon tampon en hauteur\n(3 à 5 m / ~0,4 bar)\nLait cru (4 °C ou 30 °C)"]
    end

    subgraph RECUP_F ["2. Récupération (Côté Froid)"]
        ECH_EXT["Échangeur coaxial (25 m)\nEspace annulaire PEX-A 26x20 /\nInox 12,5 mm (sortie ~65 °C)"]
    end

    subgraph PAST ["3. Chauffe et Maintien"]
        CUVE["Cuve bain-marie (2200 W / Gaz / Solaire)\nSerpentin Inox 18 m\n(+5 °C vs consigne)"]
        CHAMBR["Tube de maintien isolé\n(Zone sèche / LLDPE 13 mm int.)\n15 secondes à 75–85 °C"]
        CUVE --> CHAMBR
    end

    subgraph RECUP_C ["4. Récupération (Côté Chaud)"]
        ECH_INT["Échangeur coaxial (25 m)\nTube Inox intérieur continu\nRefroidissement vers 15–40 °C"]
    end

    subgraph OUT ["5. Sortie et Conditionnement"]
        VALVE["Vanne de rejet / Purge\net Vidange séparée"]
        PACK["Embouteillage / Ensachage\n(puis chambre froide < 6 °C)"]
        VALVE --> PACK
    end

    BIDON ==>|"120 à 180 L/h"| ECH_EXT
    ECH_EXT ==> CUVE
    CHAMBR ==> ECH_INT
    ECH_INT ==> VALVE
```

### Résumé des tronçons du circuit (base pour calculs de charge et thermiques)

| Tronçon | Sous-ensemble | Matériau / Spécifications connues | Rôle / Observations |
| :--- | :--- | :--- | :--- |
| **T1** | Alimentation gravitaire | Bidon tampon (3 à 5 m) + tuyau LLDPE | Pression constante (0,4 bar), limite la mousse. |
| **T2** | Échangeur (côté froid) | Espace annulaire PEX-A (26 x 20 mm) / Inox (12,5 mm ext.), 25 m | Préchauffe du lait cru de ~4–30 °C vers ~65 °C. |
| **T3** | Chauffe (Pasteurisation) | Serpentin Inox (18 m) dans bain-marie (2 200 W / gaz / solaire) | Montée à la température cible (75 °C ou 80–85 °C). |
| **T4** | Tube de maintien (Chambrage) | LLDPE / Parker Liquifit (Ø 13 mm int.) isolé en **zone sèche** | Maintien 15 s (min. 11,3 m requis pour 15 s au centre de la veine laminaire à 3 L/min). |
| **T5** | Échangeur (côté chaud) | Tube Inox continu sans soudure (25 m, Ø 12,5 mm ext., ép. 0,5 mm) | Refroidissement du lait pasteurisé (écart ~10 °C vs entrée). |
| **T6** | Sortie, Purge & Vidange | Évents, vannes de vidange et vanne de rejet | Récupération maximale du lait pasteurisé lors de la pousse à l'eau. |

---

## 4. Structure du Dépôt (Prévue)

Pour permettre à la fois une documentation pédagogique sur GitHub et des calculs hydrauliques/thermiques automatisés :

- **`README.md`** : Présentation générale du StarterPro, architecture et protocoles.
- **`docs/CIRCUIT.md`** : Description détaillée tronçon par tronçon (`T1` à `T6`), nomenclature des pièces et notes d'assemblage.
- **`docs/PROTOCOLE_NEP.md`** : Protocole de nettoyage et de désinfection.
- **`circuit.csv` / `circuit.yaml`** : Données paramétriques (longueurs, diamètres int./ext., matériaux, hauteurs, isolation) servant de source unique de vérité pour les calculs.
- **`schema_circuit.drawio.svg`** : Schéma P&ID vectoriel et modifiable dans Draw.io.
- **`calculs/`** : Scripts / Notebooks Python (pertes de charge, transferts thermiques, encrassement et temps de séjour).

---

## 5. Protocole d'Exploitation Rapide

1. **Préchauffage et amorçage :** Faire circuler de l'eau claire via la pompe centrifuge jusqu'à ce que la cuve de chauffe atteigne +5 °C au-dessus de la consigne de pasteurisation (ex. 80 °C pour une cible à 75 °C).
2. **Passage en production (gravité) :** Basculer sur le circuit régulé alimenté par le bidon en hauteur (3–5 m / 0,4 bar). Le lait entre en continu (120 à 180 L/h) et ressort refroidi (environ 10 °C au-dessus de sa température d'entrée).
3. **Surveillance :** Vérifier la température de sortie du serpentin. Si la température chute (alarme / lampe rouge), ouvrir manuellement la vanne de rejet et réduire le débit.
4. **Pousse à l'eau et vidange :** En fin de lot, pousser le lait restant à l'eau et utiliser les évents et vannes de vidange pour récupérer le produit pasteurisé séparément du lait non traité.
5. **Nettoyage En Place (NEP) :**
   - *Phase alcaline (ou enzymatique en alternance) :* Circulation réversible (15 min dans un sens, 15 min dans l'autre) avec la pompe centrifuge inox entre 45 °C et 60 °C.
   - *Phase acide (détartrage) :* Solution acide (sans chlore, ex. acide méthanesulfonique) pour dissoudre la pierre de lait.
   - *Désinfection :* Solution d'acide peracétique juste avant l'utilisation suivante.

---

## 6. Paternité, Licences Open-Source et Avis de Marque

- **Architecture matérielle :** Pasteurisateur en circuit continu *StarterPro* (120–180 L/h)
- **Conception initiale & paternité :** Christophe Dupriez — **AKUINO** ([https://www.akuino.net](https://www.akuino.net))
- **Licence matérielle (plans, nomenclature) :** [CERN-OHL-S v2](https://ohwr.org/cern_ohl_s_v2.txt) (*CERN Open Hardware Licence — Strongly Reciprocal*)
- **Licence documentaire (guides, manuels, simulateur et schémas) :** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.fr) (*Creative Commons Attribution — Partage à l'Identique 4.0 International*)

> **AVIS DE MARQUE :** « **AKUINO** » est une marque protégée. La présente licence autorise la fabrication, la modification et la vente de l'équipement sous réserve de publier toute modification sous la même licence (`CERN-OHL-S v2`), mais **N'ACCORDE PAS** le droit d'utiliser les noms, logos ou labels de conformité « AKUINO » sans accord écrit préalable.
