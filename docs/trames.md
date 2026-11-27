# Trames du bus IBUS (VMC Aldes Dee Fly)

Numérotation des octets : **à partir de 1**.

| Trame | Longueur | En-tête | Somme de contrôle (mod 256) | Émetteur | Statut |
|---|---|---|---|---|---|
| Sondage | 18 o | `00 40 0F FA` | ≡ `0xFF` | Interface Aldes, carte mère ou bouche Bahia Curve (non confirmé) | Décodé |
| Commande | 18 o | `00 00 11 FB` | ≡ `0x00` | Interface Aldes (commande murale) ; boutons ESP128 | Décodé |
| Réponse | 32 o | `40 00 1D 31` | ≡ `0x3F` | Carte mère du caisson (probable) | Partiel |
| Bouton cuisine | 20 o | `AC 00 11 FB` | ≡ `0xAB` (règle non reconnue) | Bouche Bahia Curve de la cuisine | Non décodé |

Périodicité : la trame de sondage et la trame de réponse alternent toutes les 28 à 30 secondes environ. Les trames de commande n'apparaissent qu'à l'appui d'un bouton.

## Trame de sondage (18 octets)

| Octet | Contenu | Statut |
|---|---|---|
| 1-4 | En-tête `00 40 0F FA` | Confirmé |
| 5 | Vitesse demandée (1, 2 ou 3) | Confirmé |
| 6 | État du bypass : `0B` = ON, `08` = OFF | Confirmé |
| 7-8 | Consigne 1, 16 bits little-endian (95 en V1, 155 en V2, 300 en V3) | Confirmé |
| 9-10 | Consigne 2, 16 bits little-endian (95, 156, 306 selon les mesures) | Confirmé |
| 11-17 | Constantes ou non identifiés | Constante |
| 18 | Somme de contrôle | Confirmé |

## Trame de commande (18 octets)

| Octet | Contenu | Statut |
|---|---|---|
| 1-4 | En-tête `00 00 11 FB` | Confirmé |
| 5 | Constante `00` | Constante |
| 6 | Code d'action : `01` = V1, `02` = V2, `03` = V3 | Confirmé |
| 7 | Commande bypass : `0F` = ON, `0C` = OFF, `00` = pas de changement | Confirmé (appuis réels, 24/11) |
| 8 | Constante `00` | Constante |
| 9 | Octet variable (`0B` ou `0D` selon la vitesse, valeurs hautes sur les trames bypass) | Hypothèse |
| 13-14 | Nouvelle consigne, 16 bits little-endian | Confirmé |
| 18 | Somme de contrôle | Confirmé |

## Trame de réponse (32 octets)

| Octet | Contenu | Statut |
|---|---|---|
| 1-4 | En-tête `40 00 1D 31` | Confirmé |
| 8 | Température CTN, supposée air neuf. Valeur : octet − 40 °C | Incertain (voir `incertitudes.md`) |
| 9 | Température CTN, supposée air aspiré dans le logement. Valeur : octet − 40 °C | Probable (voir `incertitudes.md`) |
| 13-14 | Débit mesuré 1, 16 bits little-endian (3666/3433 en V1, 5366/5160 en V2, 9700/9749 en V3) | Confirmé qu'il suit la vitesse ; sens (soufflage ou extraction) non tranché |
| 17-18 | Débit mesuré 2, 16 bits little-endian | Même remarque que l'octet 13-14 |
| 21-22 | Écho de la consigne 1 | Confirmé |
| 23-24 | Écho de la consigne 2 | Confirmé |
| 32 | Somme de contrôle | Confirmé |

Les autres octets de la réponse ne sont pas identifiés.

## Trame non décodée (20 octets, bouche cuisine)

En-tête `AC 00 11 FB`, octet 5 = `02`, somme de contrôle ≡ `0xAB`. Vue une seule fois, à l'activation du relais de la bouche Bahia de la cuisine (appui bref, passage en V2).
