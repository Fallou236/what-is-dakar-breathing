# Que respire Dakar ? (What Is Dakar Breathing?)

Analyse et prÃ©vision de la qualitÃ© de l'air Ã  Dakar, 2024-2025, Ã  partir des mesures horaires de cinq stations du rÃ©seau de surveillance.

**Projet 4 Â· Environnement & santÃ© Â· SÃ©ries temporelles**
Groupe 4 : Grace Sonia Guemsu Badje, Marie FranÃ§oise Guignane Diouf, Fallou Diouck, Letuka Fusi, Mamadou Sarr Niang
Instructeur : Rockefeller

![Vue d'ensemble 2024-2025](figures/01_vue_ensemble_2024_2025.png)

## Le projet

L'air de Dakar transporte deux pollutions trÃ¨s diffÃ©rentes : la **pollution locale** (trafic, industrie, cuisson), qui suit le rythme de la ville, et la **poussiÃ¨re du Sahara** portÃ©e par l'Harmattan, qui recouvre toute la ville pendant plusieurs jours. Le projet rÃ©pond Ã  trois questions pour le ministÃ¨re de l'Environnement et la presse :

1. **Quand, oÃ¹ et pourquoi** l'air est-il le plus polluÃ© ? (notebook 1)
2. **Peut-on prÃ©voir la veille** la pollution du lendemain et dÃ©clencher une alerte sanitaire ? (notebook 2)

| Notebook | Contenu |
|---|---|
| [`projet4_qualite_air_dakar.ipynb`](projet4_qualite_air_dakar.ipynb) | Audit et nettoyage des donnÃ©es, seuils OMS, saisons, Ã©pisodes de poussiÃ¨re, profils horaires, effet du dimanche, vent et pluie, note de conseil sanitaire |
| [`projet4_ml_qualite_air_dakar.ipynb`](projet4_ml_qualite_air_dakar.ipynb) | PrÃ©vision du PM2.5 du lendemain (ridge, forÃªt alÃ©atoire, gradient boosting), systÃ¨me d'alerte Â« trÃ¨s malsain Â», heure de publication du bulletin, robustesse, intervalles de prÃ©vision, prototype de bulletin |

## RÃ©sultats clÃ©s

### Analyse (notebook 1)

- Dans les quatre stations urbaines, **100 % des jours** dÃ©passent la recommandation de l'OMS pour les particules fines (15 Âµg/mÂ³). Seule Yoff, sur le littoral, la respecte, et seulement pendant l'hivernage.
- Le PM10 est **cinq fois plus Ã©levÃ© en janvier qu'en aoÃ»t** : la saison des poussiÃ¨res va de dÃ©cembre Ã  avril.
- **21 Ã©pisodes de poussiÃ¨re** en deux ans (51 jours) touchent les cinq stations en mÃªme temps. Le pire jour, le 1er janvier 2025, atteint 193 Âµg/mÂ³ de PM2.5, soit 13 fois la recommandation.
- La ville ajoute sa propre pollution, avec **deux pics par jour (8 h et 19 h)**, de 16 Ã  19 % plus bas le dimanche dans les quartiers urbains.

![Saisons](figures/02_saisons_pm10.png)
![Profil journalier](figures/03_profil_journalier.png)

### Machine Learning (notebook 2)

Le modÃ¨le apprend sur 2024 et il est Ã©valuÃ© sur 2025, une annÃ©e qu'il n'a jamais vue.

| | Persistance (Â« demain comme aujourd'hui Â») | Gradient boosting |
|---|---|---|
| Erreur moyenne sur le PM2.5 du lendemain | 7,8 Âµg/mÂ³ | **3,5 Âµg/mÂ³** (RÂ² = 0,89) |
| Jours trÃ¨s malsains (> 75 Âµg/mÂ³) annoncÃ©s la veille | 57 % | **86 %** |
| Alertes justifiÃ©es | 54 % | **87 %** |
| DÃ©buts d'Ã©pisode de poussiÃ¨re dÃ©tectÃ©s | 0 sur 11 | **8 sur 11** |

- La mÃ©tÃ©o locale n'annonce pas les Ã©pisodes de poussiÃ¨re ; c'est la **montÃ©e du PM10 dÃ¨s l'aprÃ¨s-midi de la veille** qui les trahit.
- **L'heure du bulletin compte** : 60 % des jours trÃ¨s malsains annoncÃ©s Ã  midi, 83 % Ã  18 h, 86 % Ã  minuit.

![Signal avant un Ã©pisode](figures/05_signal_avant_episode.png)
![Comparaison des modÃ¨les](figures/06_comparaison_modeles.png)
![Alertes 2025](figures/07_alertes_2025.png)

## DonnÃ©es

`data/dakar_air_quality_hourly.csv` : environ 87 000 mesures horaires (5 stations Ã— 2 ans Ã— 24 h) de PM2.5, PM10, tempÃ©rature, humiditÃ©, vent et pluie. Les dÃ©fauts des capteurs (doublons, heures manquantes, codes d'erreur, colonnes interverties, capteur bloquÃ©) sont traitÃ©s dans la section 4 du notebook 1. L'Ã©noncÃ© complet est dans [`docs/enonce_projet.md`](docs/enonce_projet.md).

| Station | Type de quartier |
|---|---|
| Bel-Air | Port et zone industrielle |
| HLM | MarchÃ© et trafic |
| GuÃ©diawaye | Banlieue |
| MÃ©dina | RÃ©sidentiel dense |
| Yoff | Littoral |

## ExÃ©cuter les notebooks

```bash
git clone https://github.com/Fallou236/what-is-dakar-breathing.git
cd what-is-dakar-breathing
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Les notebooks lisent les donnÃ©es dans `data/` : lancez Jupyter depuis la racine du dÃ©pÃ´t. Le notebook 1 s'exÃ©cute en moins d'une minute, le notebook 2 en une Ã  deux minutes. Les rÃ©sultats sont reproductibles (graine alÃ©atoire fixÃ©e).

## Structure

```
what-is-dakar-breathing/
â”œâ”€â”€ README.md
â”œâ”€â”€ requirements.txt
â”œâ”€â”€ projet4_qualite_air_dakar.ipynb      # Partie 1 : analyse exploratoire
â”œâ”€â”€ projet4_ml_qualite_air_dakar.ipynb   # Partie 2 : Machine Learning
â”œâ”€â”€ data/
â”‚   â””â”€â”€ dakar_air_quality_hourly.csv
â”œâ”€â”€ docs/
â”‚   â””â”€â”€ enonce_projet.md
â””â”€â”€ figures/                             # figures principales, exportÃ©es des notebooks
```

## Limites

Deux annÃ©es de donnÃ©es seulement ; cinq stations ; pas de direction du vent ni de mesures en amont de la ville, ce qui rend imprÃ©visibles les Ã©pisodes de poussiÃ¨re qui arrivent la nuit. Les dÃ©tails sont dans la synthÃ¨se de chaque notebook.
