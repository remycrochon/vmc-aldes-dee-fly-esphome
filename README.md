# VMC Aldes Dee Fly pilotée par ESPHome

Sniffer et émetteur du bus IBUS d'une VMC double flux **Aldes Dee Fly**, réalisé avec un ESP32 sous ESPHome. Le projet décode les trames du bus, publie les valeurs décodées dans Home Assistant et permet d'envoyer les ordres de vitesse et de bypass.

> **Avertissement.** Le bus IBUS fonctionne en 24 V. Toute intervention sur la VMC ou sur son bus se fait à vos risques. Faites appel à un électricien si vous n'êtes pas à l'aise. Le projet n'est ni validé ni garanti par Aldes.

## Matériel et montage

- ESP32 (ESP32-DEV, CH340), alimenté par son port USB.
- Interface opto-isolée : 2 optocoupleurs PC817, un en réception (RX) et un en émission (TX), pour isoler l'ESP32 du bus 24 V.
- Schéma de l'interface :

![Schéma de l'interface IBUS](docs/schema/schema-interface-ibus.png)

Paramètres série du bus : 2400 bauds, 8 bits, parité paire, 1 bit de stop.

Commande murale utilisée pour les essais (photo de l'auteur). Au moment de la photo, la vitesse 2 est active (témoin vert) :

![Commande murale Dee Fly](docs/photos/commande-murale-dee-fly.jpg)

## Méthode et limites

Une interface AldeConnect existe pour ce modèle, mais je ne la possède pas et ne peux donc pas pousser les essais plus loin avec elle. Le mapping des trames est déduit par des commandes et des expériences : envoi d'ordres de vitesse et de bypass, appuis horodatés sur le clavier de la VMC, mesures au sèche-cheveux pour les températures. Chaque attribution est donc une hypothèse tant qu'elle n'est pas vérifiée, et les points restés incertains sont listés dans [`docs/incertitudes.md`](docs/incertitudes.md).

## Journal des trames

Une automatisation Home Assistant peut écrire chaque trame reçue (RX) et émise (TX) dans un fichier, avec son horodatage, via un service de notification vers un fichier. Elle se déclenche à chaque changement des capteurs de dernière trame reçue et envoyée. Limite : deux trames identiques consécutives ne sont consignées qu'une fois, car le capteur ne change pas d'état.

## Résultats

Le bus transporte trois types de trames décodées, vérifiées par somme de contrôle :

- une trame de **sondage** (18 octets), qui porte la vitesse demandée, l'état du bypass et deux consignes ;
- une trame de **commande** (18 octets), qui porte l'ordre de vitesse ou de bypass ;
- une trame de **réponse** (32 octets), qui porte deux débits mesurés, des échos des consignes et deux températures (CTN).

Le détail octet par octet est dans [`docs/trames.md`](docs/trames.md). Les points non confirmés sont dans [`docs/incertitudes.md`](docs/incertitudes.md).

Les numéros d'octets sont comptés à partir de 1 dans toute la documentation.

## Fichiers

- `esphome/esp128-sniffer.yaml` : configuration ESPHome du sniffer et de l'émetteur.
- `esphome/secrets.yaml.exemple` : modèle des secrets à renseigner.
- `docs/trames.md` : tableau des trames.
- `docs/incertitudes.md` : hypothèses et points non tranchés.

## Documentation de référence

- Notice de montage et conseils d'utilisation « VMC double flux Dee Fly » d'Aldes, réf. 29730-C (pages 13, 15 et 16 pour le câblage du bus, l'auto-amplificateur de la bouche cuisine et la commande). Le document n'est pas fourni dans ce dépôt.

## Remerciements et sources d'inspiration

- [YannDoublet/iBUS-Aldes-Sniffer](https://github.com/YannDoublet/iBUS-Aldes-Sniffer) : montage et approche du sniffing IBUS (à l'origine pour Raspberry Pi Pico, autre modèle Aldes).
- [Fredzxda/esphome-aldes-easyhome](https://github.com/Fredzxda/esphome-aldes-easyhome) : paramètres série (2400 bauds, parité paire) ; testé par lecture du code, pas sur le terrain. Ce composant ne fonctionne pas tel quel avec le Dee Fly.
- Le fil de discussion [HACF sur les VMC Aldes EasyHOME / PureFlow](https://forum.hacf.fr/t/vmc-aldes-easyhome-pureair-premium-aldes-pureflow-mqtt/68269) pour les échanges sur le bus IBUS.

## Pour aller plus loin

D'autres projets domotiques (ESP, Home Assistant, Proxmox) sont décrits sur le blog [domo.rem81.com](https://domo.rem81.com).

La régulation de cette VMC (pilotage automatique selon le CO2 et le CO, puis envoi des ordres de vitesse à ce sniffer) fait l'objet d'un article : [HA : régulation d'une VMC double flux Aldes Dee Fly avec ESPHome](https://domo.rem81.com/index.php/2026/11/28/ha-regulation-dune-vmc-double-flux-aldes-dee-fly-avec-esphome-v2026_11/).

## Licence

MIT, voir [LICENSE](LICENSE).
