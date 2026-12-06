# Que respire Dakar ? (What Is Dakar Breathing?)

Analyse et prévision de la qualité de l'air à Dakar, 2024-2025, à partir des mesures horaires de cinq stations du réseau de surveillance.

**Projet 4 · Environnement & santé · Séries temporelles**
Groupe 4 : Grace Sonia Guemsu Badje, Marie Françoise Guignane Diouf, Fallou Diouck, Letuka Fusi, Mamadou Sarr Niang
Instructeur : Rockefeller

![Vue d'ensemble 2024-2025](figures/01_vue_ensemble_2024_2025.png)

## Le projet

L'air de Dakar transporte deux pollutions très différentes : la **pollution locale** (trafic, industrie, cuisson), qui suit le rythme de la ville, et la **poussière du Sahara** portée par l'Harmattan, qui recouvre toute la ville pendant plusieurs jours. Le projet répond à trois questions pour le ministère de l'Environnement et la presse :

1. **Quand, où et pourquoi** l'air est-il le plus pollué ? (notebook 1)
2. **Peut-on prévoir la veille** la pollution du lendemain et déclencher une alerte sanitaire ? (notebook 2)

| Notebook | Contenu |
|---|---|
| [`projet4_qualite_air_dakar.ipynb`](projet4_qualite_air_dakar.ipynb) | Audit et nettoyage des données, seuils OMS, saisons, épisodes de poussière, profils horaires, effet du dimanche, vent et pluie, note de conseil sanitaire |
| [`projet4_ml_qualite_air_dakar.ipynb`](projet4_ml_qualite_air_dakar.ipynb) | Prévision du PM2.5 du lendemain (ridge, forêt aléatoire, gradient boosting), système d'alerte « très malsain », heure de publication du bulletin, robustesse, intervalles de prévision, prototype de bulletin |

## Résultats clés

### Analyse (notebook 1)

- Dans les quatre stations urbaines, **100 % des jours** dépassent la recommandation de l'OMS pour les particules fines (15 µg/m³). Seule Yoff, sur le littoral, la respecte, et seulement pendant l'hivernage.
- Le PM10 est **cinq fois plus élevé en janvier qu'en août** : la saison des poussières va de décembre à avril.
- **21 épisodes de poussière** en deux ans (51 jours) touchent les cinq stations en même temps. Le pire jour, le 1er janvier 2025, atteint 193 µg/m³ de PM2.5, soit 13 fois la recommandation.
- La ville ajoute sa propre pollution, avec **deux pics par jour (8 h et 19 h)**, de 16 à 19 % plus bas le dimanche dans les quartiers urbains.

![Saisons](figures/02_saisons_pm10.png)
![Profil journalier](figures/03_profil_journalier.png)

### Machine Learning (notebook 2)

Le modèle apprend sur 2024 et il est évalué sur 2025, une année qu'il n'a jamais vue.

| | Persistance (« demain comme aujourd'hui ») | Gradient boosting |
|---|---|---|
| Erreur moyenne sur le PM2.5 du lendemain | 7,8 µg/m³ | **3,5 µg/m³** (R² = 0,89) |
| Jours très malsains (> 75 µg/m³) annoncés la veille | 57 % | **86 %** |
| Alertes justifiées | 54 % | **87 %** |
| Débuts d'épisode de poussière détectés | 0 sur 11 | **8 sur 11** |

- La météo locale n'annonce pas les épisodes de poussière ; c'est la **montée du PM10 dès l'après-midi de la veille** qui les trahit.
- **L'heure du bulletin compte** : 60 % des jours très malsains annoncés à midi, 83 % à 18 h, 86 % à minuit.

![Signal avant un épisode](figures/05_signal_avant_episode.png)
![Comparaison des modèles](figures/06_comparaison_modeles.png)
![Alertes 2025](figures/07_alertes_2025.png)

## Données

`data/dakar_air_quality_hourly.csv` : environ 87 000 mesures horaires (5 stations × 2 ans × 24 h) de PM2.5, PM10, température, humidité, vent et pluie. Les défauts des capteurs (doublons, heures manquantes, codes d'erreur, colonnes interverties, capteur bloqué) sont traités dans la section 4 du notebook 1. L'énoncé complet est dans [`docs/enonce_projet.md`](docs/enonce_projet.md).

| Station | Type de quartier |
|---|---|
| Bel-Air | Port et zone industrielle |
| HLM | Marché et trafic |
| Guédiawaye | Banlieue |
| Médina | Résidentiel dense |
| Yoff | Littoral |

## Exécuter les notebooks

```bash
git clone https://github.com/<votre-compte>/what-is-dakar-breathing.git
cd what-is-dakar-breathing
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Les notebooks lisent les données dans `data/` : lancez Jupyter depuis la racine du dépôt. Le notebook 1 s'exécute en moins d'une minute, le notebook 2 en une à deux minutes. Les résultats sont reproductibles (graine aléatoire fixée).

## Structure

```
what-is-dakar-breathing/
├── README.md
├── requirements.txt
├── projet4_qualite_air_dakar.ipynb      # Partie 1 : analyse exploratoire
├── projet4_ml_qualite_air_dakar.ipynb   # Partie 2 : Machine Learning
├── data/
│   └── dakar_air_quality_hourly.csv
├── docs/
│   └── enonce_projet.md
└── figures/                             # figures principales, exportées des notebooks
```

## Limites

Deux années de données seulement ; cinq stations ; pas de direction du vent ni de mesures en amont de la ville, ce qui rend imprévisibles les épisodes de poussière qui arrivent la nuit. Les détails sont dans la synthèse de chaque notebook.
