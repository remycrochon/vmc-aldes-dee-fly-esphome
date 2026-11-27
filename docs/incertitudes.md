# Incertitudes et points non tranchés

## Absence de documentation officielle

Une interface AldeConnect existe pour ce modèle, mais l'auteur ne la possède pas et ne peut donc pas l'utiliser pour pousser les essais plus loin. Le mapping des trames est donc déduit d'expériences (ordres envoyés, appuis horodatés sur le clavier, mesures ponctuelles), sans référence de l'éditeur. Chaque attribution est une hypothèse vérifiée par observation, pas une spécification.

## Températures CTN (réponse, octets 8 et 9)

- L'octet 9 (aspiration dans le logement) est probable : un test au sèche-cheveux a fait monter cet octet de +12 à +14 unités, contre +3 à +5 pour l'autre. La valeur 59 (19 °C) correspond à un calibrage à 18,4 °C.
- L'attribution de l'octet 8 à l'air neuf n'est pas confirmée.
- La conversion `octet − 40` est validée sur deux points seulement. Elle est moins fiable lors des variations rapides, à cause de l'inertie des CTN.

## Débits mesurés (réponse, octets 13-14 et 17-18)

Les deux valeurs montent avec la vitesse. Le sens (soufflage ou extraction) n'est pas tranché. Un test est à faire : bloquer une bouche pendant une capture, ou mesurer à l'anémomètre.

## Autres octets de la réponse

Plusieurs octets ne sont pas identifiés. Un octet pourrait correspondre au capteur de pression du filtre, mais ce n'est pas confirmé.

## Émetteur de la trame de sondage

Les trames du bus sont émises soit par l'interface Aldes (commande murale), soit par la carte mère du caisson, soit par la bouche Bahia Curve de la cuisine. L'émetteur exact de la trame de sondage n'est pas vérifié. La trame n'est pas émise par l'ESP128, qui n'émet que lorsqu'un bouton est appuyé.

## Trame de la bouche cuisine (20 octets)

Non décodée. Vue une seule fois, donc sa structure et sa somme de contrôle (≡ `0xAB`) sont à confirmer.

## Octet variable de la commande (octet 9)

Valeur `0B` ou `0D` selon la vitesse, valeurs hautes sur les trames de bypass. Son rôle n'est pas identifié.
