# PyScada-Meshtastic

Plugin PyScada pour superviser un réseau maillé de capteurs Meshtastic (LoRa).

> Projet en cours de développement.

Meshtastic permet à des boîtiers de communiquer par radio LoRa, sans Wi-Fi : chaque boîtier
relaie les messages des autres, ce qui forme un réseau maillé longue portée. Ce plugin relie
ce réseau à PyScada. Un boîtier passerelle, branché en USB ou relié à un broker MQTT, reçoit
les mesures des capteurs ; le plugin les enregistre dans PyScada, qui peut alors les afficher et les surveiller.

## Prérequis

| Outil | Version |
| --- | --- |
| Python | 3.12 |
| Django | 5.2 |
| PyScada | 0.9.0 |
| meshtastic (bibliothèque Python) | 2.7.11 |
| paho-mqtt | 2.2.0 |

## Structure

```
pyscada/meshtastic/
├── __init__.py
├── apps.py
├── models.py
├── admin.py
├── signals.py
├── worker.py
├── device.py
├── devices/
├── migrations/
└── tests/
```

## Méthode de travail

Une branche par fonctionnalité, puis une pull request relue par un autre membre avant de
fusionner dans `main`.

## Auteurs

- Peyo Michelena
- Lucas
- Julian
- Noa

## Licence

AGPL-3.0