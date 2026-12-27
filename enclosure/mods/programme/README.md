# CAD Mouse MK2 : programmes prêts à installer

> **English summary:** ready-to-flash firmware for the Seeed XIAO RP2040. `ressort-0.8_provisoire` has gains computed for the original 0.8 mm spring. It is **provisional and has not been tried on a real board**, only in a simulator. `origine-Giorgiofox` is Giorgiofox's firmware, compiled without any change, with settings for the 0.6 mm spring. To install: hold BOOT while plugging in the board, then copy the `.uf2` file onto the `RPI-RP2` drive. Same license as the original: CC BY-NC-SA 4.0.

> **Attention :** la version « ressort 0,8 » est **provisoire**. Ses réglages sont calculés, pas mesurés. Les deux programmes ont été vérifiés seulement dans un simulateur, sans capteurs, et pas encore sur une vraie carte.

## Fichiers

| Fichier | Contenu |
|---|---|
| [`CAD-Mouse_programme_ressort-0.8_provisoire.uf2`](CAD-Mouse_programme_ressort-0.8_provisoire.uf2) | Réglages calculés pour le ressort d'origine de 0,8 mm |
| [`CAD-Mouse_programme_origine-Giorgiofox.uf2`](CAD-Mouse_programme_origine-Giorgiofox.uf2) | Version de secours : programme de Giorgiofox sans modification, réglé pour un ressort de 0,6 mm |
| [`Config_ressort-0.8_provisoire.h`](Config_ressort-0.8_provisoire.h) | Les réglages de la version 0,8, pour la recompiler |

## Installer

Faites-le avant le montage : le bouton BOOT n'est plus accessible ensuite.

1. Débranchez la XIAO RP2040. Il faut un câble USB-C qui transmet les données.
2. Gardez le bouton BOOT (marqué B) enfoncé, branchez la carte à l'ordinateur, puis relâchez.
3. Copiez le fichier `.uf2` choisi sur le disque `RPI-RP2` qui apparaît.
4. Le disque disparaît tout seul après quelques secondes. Sur Mac, l'alerte « disque mal éjecté » est normale.

L'appareil USB s'appelle ensuite « SpaceMouse Compact ». Sans la carte capteurs, rien ne s'allume et rien ne bouge. Le port série répète alors `Cannot read consistent data from device 'TLx493D_A2B6'` : c'est normal.

Pour changer de programme ensuite, sur Mac, sans le bouton BOOT, depuis le dossier du dépôt :

```bash
tools/flash_macos.sh enclosure/mods/programme/CAD-Mouse_programme_ressort-0.8_provisoire.uf2
```

## Réglages de la version 0,8

D'après les estimations du [README principal](../../../README.md#softer-springs), le ressort de 0,8 mm est environ 2,4 fois plus raide à plat et 1,33 fois plus raide en hauteur que celui de 0,6 mm. Seuls les gains changent :

| Mouvement | 0,6 mm | 0,8 mm | Compensation |
|---|---|---|---|
| Gauche-droite et zoom | 75 | 115 | partielle (178 serait complète) |
| Haut-bas | 50 | 67 | complète |
| Inclinaison et roulis | 8 | 10,7 | complète |
| Rotation | 20 | 48 | complète |

Les coefficients `K_TY_RX`, `K2_TY_RX`, `K_TX_RY` et `K2_TX_RY`, qui séparent l'inclinaison du zoom et le roulis du déplacement gauche-droite, sont encore ceux du ressort de 0,6 mm. Ils restent à mesurer sur la souris montée et lestée. En attendant, incliner le bouton peut aussi faire un peu zoomer la vue. La télémétrie est activée dans les deux programmes pour ces mesures.

## Recompiler

Remplacez [`firmware/include/Config.h`](../../../firmware/include/Config.h) par `Config_ressort-0.8_provisoire.h`, en gardant le nom `Config.h`, puis lancez `pio run` à la racine du dépôt. Pour la version d'origine, ne changez rien.

Les fichiers `.uf2` fournis ont été compilés avec arduino-cli 1.6.1 plutôt que PlatformIO, avec les mêmes sources, le même noyau [arduino-pico](https://github.com/earlephilhower/arduino-pico) 4.4.2 et ces bibliothèques : XENSIV 3D Magnetic Sensor TLx493D 1.1.2, AceButton 1.10.1, Adafruit NeoPixel 1.16.0, Adafruit TinyUSB 3.4.2.

## Origine et licence

Programme de [Giorgiofox/cad-mouse-mk2](https://github.com/Giorgiofox/cad-mouse-mk2), dérivé du projet d'origine [sb-ocr/cad-mouse-mk2](https://github.com/sb-ocr/cad-mouse-mk2). Licence **CC BY-NC-SA 4.0**, voir [LICENSE](../../../LICENSE). Les bibliothèques citées ci-dessus, incluses dans les `.uf2`, gardent leurs propres licences.

3Dconnexion est une marque de son propriétaire. Cet appareil n'est pas affilié à 3Dconnexion.
