# 🏥 Sunu Santé

Application de gestion médicale en ligne de commande : enregistrement des patients, suivi des
consultations et statistiques sur la patientèle d'un centre de santé.

![Python](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white)
![Dépendances](https://img.shields.io/badge/dépendances-aucune-brightgreen?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-green?style=flat-square)

💻 **Stack** : Python 3, module standard `datetime`, aucune bibliothèque externe

<!-- TODO : ajouter une capture du terminal en action
![Capture du terminal](docs/capture-terminal.png)
-->

## 🎯 Ce que fait le projet

- Enregistrer et consulter la liste des patients
- Enregistrer les consultations médicales et les relier à un patient existant
- Consulter l'historique des consultations d'un patient
- Générer des statistiques : tranche d'âge dominante, répartition par sexe, motifs les plus fréquents
- Générer une fiche complète pour un patient

> ⚠️ Les données sont stockées **en mémoire vive** : elles sont réinitialisées à chaque lancement.

## ▶️ Lancer l'application

Prérequis : Python 3.

```bash
git clone https://github.com/Ndagua/sunu-sante.git
cd sunu-sante
python main.py
```

### Menu principal

```
1. Accéder au Menu Patients (Ajout, Recherche...)
2. Enregistrer une nouvelle consultation
3. Afficher toutes les consultations
4. Voir l'historique des consultations d'un patient
5. Accéder au Menu Statistiques (Tranches d'âge, Fiches...)
6. Quitter l'application
```

## 🗂 Structure du projet

```
sunu-sante/
├── main.py             # Point d'entrée, menu principal
├── structures.py       # Modélisation des données (patients, consultations)
├── patients.py         # Ajout, affichage, recherche de patients
├── consultations.py    # Enregistrement et historique des consultations
├── statistiques.py     # Statistiques et fiches patients
└── README.md
```

## 🧩 Modules

### `structures.py`
- `creer_patient(nom, age, sexe)` : crée un patient avec un identifiant unique généré automatiquement
- `creer_consultation(id_patient, motif, date)` : crée une consultation reliée à un patient

```python
{"id": 1, "nom": "Awa Diop", "age": 34, "sexe": "F"}
{"id_consultation": 1, "id_patient": 1, "motif": "Paludisme", "date": "2026-07-04 10:30:00"}
```

### `patients.py`
- `ajouter_patient()` : saisie interactive avec validation (nom non vide, âge positif, sexe M/F)
- `afficher_patients()` : liste complète sous forme de tableau
- `compter_patients()` : nombre total de patients
- `rechercher_patient()` : recherche par partie du nom
- `menu_patients()` : menu interactif

### `consultations.py`
- `enregistrer_consultation()` : nouvelle consultation avec horodatage automatique
- `afficher_consultations()` : toutes les consultations
- `consultations_par_patient()` : historique d'un patient

### `statistiques.py`
- `tranche_age_dominante()` : tranche d'âge la plus représentée
- `repartition_par_sexe()` : pourcentage d'hommes et de femmes
- `motifs_les_plus_frequents()` : motifs classés par fréquence
- `generer_fiche_patient()` : fiche complète (informations + historique)
- `menu_statistiques()` : menu interactif

### `main.py`
Centralise les listes de patients et de consultations, affiche le menu principal.

## 🧪 Tester un module seul

```bash
python structures.py
python consultations.py
python statistiques.py
```

## 🧠 Choix techniques

- **Dictionnaires plutôt que classes** : les structures de données restent lisibles et sérialisables
  facilement, ce qui simplifie le travail à cinq sur le même code.
- **Un fichier par responsabilité** : chaque membre de l'équipe travaillait sur un module isolé,
  avec peu de conflits Git.
- **Validation à la saisie** : les contrôles sont faits dans la couche d'entrée, les modules métier
  reçoivent des données déjà propres.

## ⚠️ Limites connues

- Aucune persistance : les données disparaissent à la fermeture du programme
- Pas de tests automatisés

## 👥 Équipe

| Membre | Module |
| --- | --- |
| Royale Pascale MOUNTOU-MOUKENTO | `structures.py` |
| Mohamadou Madicke Diaby | `patients.py` |
| Ibrahima Traore | `consultations.py` |
| Etiennette Baby | `statistiques.py` |
| Babacar Seck | `main.py` |

## 📄 Licence

MIT — voir [LICENSE](LICENSE).
