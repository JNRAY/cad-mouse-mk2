# CAD Mouse MK2 : version pour inserts M3 × 4 × 4,2

> **English summary:** enclosure parts of the CAD Mouse MK2 modified for M3 × 4 × 4.2 mm heat-set inserts (16 inserts, 4.0 mm holes instead of 4.35 mm, chamfered entry). Includes STL files, a SolidCraft assembly and OrcaSlicer projects for the Creality K1 Max. Not fully assembled and tested yet. Same license as the original: CC BY-NC-SA 4.0.

## Origine et licence

Ces pièces sont modifiées à partir de [Giorgiofox/cad-mouse-mk2](https://github.com/Giorgiofox/cad-mouse-mk2), lui-même dérivé du projet d'origine [sb-ocr/cad-mouse-mk2](https://github.com/sb-ocr/cad-mouse-mk2).

Licence : **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International** (CC BY-NC-SA 4.0), la même que celle du dépôt. Voir [LICENSE](../../../LICENSE).

## Contenu

- [`CAD-Mouse-MK2_emplacement-des-inserts.pdf`](CAD-Mouse-MK2_emplacement-des-inserts.pdf) : une page avec l'emplacement des 16 inserts, les vis utilisées et une image de l'assemblage.
- `stl/` : les pièces modifiées pour les inserts.
- `solidcraft/` : l'assemblage SolidCraft avec les inserts. Les vis affichées sont celles du créateur.
- `orca/` : les projets OrcaSlicer (3MF). L'adresse de l'imprimante a été retirée : indiquez la vôtre.

Pour le bouton, choisir **soit** `knob_insert.stl` (une seule pièce), **soit** `knob_core_PLA_insert.stl` avec l'habillage TPU.

L'habillage TPU ([`knob_cap_TPU.stl`](../../stl/mods/tpu_knob/knob_cap_TPU.stl)) et le ressort de 0,7 mm ([`03_spring_0_7_mm.stl`](../../stl/mods/soft_springs/03_spring_0_7_mm.stl)) sont des pièces de Giorgiofox. Les autres pièces inchangées sont dans [`enclosure/stl`](../../stl).

## Inserts

16 inserts M3 × 4 × 4,2 : filetage M3, longueur 4 mm, diamètre extérieur 4,2 mm, diamètre du bas 3,8 mm.

| Pièce | Inserts | Profondeur du trou |
|---|---|---|
| Tige | 6 (3 dessous, 3 dessus) | |
| Coque haute | 4 | 5,0 → 5,6 mm |
| Bouton | 3 | |
| Séparateur | 2 | 5,0 → 5,3 mm |
| Coque basse | 1 | 5,0 → 7,2 mm |

Les trous font 4,0 mm de diamètre (4,35 mm à l'origine), avec une entrée chanfreinée.

Pose : le petit bout en premier, puis enfoncer jusqu'à ce que l'insert soit à ras de la surface.

## Vis

Vis M3 à tête cylindrique :

| Quantité | Vis | Emplacement |
|---|---|---|
| 10 | M3 × 16 | coques, tige et ressort |
| 3 | M3 × 12 ou 14 | bouton |
| 2 | M3 × 14 | couvercle de la carte |
| 1 | M3 × 6 ou 8 | centre (séparateur vers coque basse) |

## Matières

| Pièce | Matière |
|---|---|
| Corps et cœur du bouton | eSun PLA+ Olive Green |
| Boutons latéraux | PLA+ noir |
| Ressort | PETG noir |
| Diffuseur | PLA transparent (bobine externe) |
| Habillage du bouton | TPU |

## Impression

Creality K1 Max, buse de 0,4 mm.

- Tige et coques : première couche à 20 mm/s, pour des trous d'inserts réguliers.
- Tige : couches de 0,08 mm et 5 parois.

## État au 26/12/2026

- Tige v2 : imprimée.
- Coques : impression en cours.
- Montage complet : pas encore essayé.
