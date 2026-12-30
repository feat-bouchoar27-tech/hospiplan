# HospiPlan : planification automatique du personnel hospitalier

Application web qui aide un hôpital à organiser les plannings de son personnel soignant : gestion des soignants, des créneaux de travail, des absences, puis **génération automatique du planning** en respectant les règles légales et les préférences de chacun.

Projet académique réalisé en équipe à l'EIGSI (cycle ingénieur, Intelligence Artificielle & Big Data).

## Fonctionnalités

- **Gestion du personnel** : soignants, rôles, spécialités, certifications, contrats, services et absences.
- **Gestion des créneaux** (jour, nuit…) et des affectations.
- **Vérification des contraintes dures** avant chaque affectation : pas de chevauchement horaire, certifications requises, repos obligatoire après une nuit, effectif minimum, type de contrat, absences, quota d'heures hebdomadaire, préférences impératives.
- **Génération automatique du planning** : heuristique gloutonne qui choisit, pour chaque créneau, le soignant autorisé qui a le meilleur score sur les contraintes molles (nuits consécutives, préférences, équilibre de la charge, changements de service, week-ends).
- **Calendrier** du planning et tableau de bord.

## Technologies

| Partie | Outils |
| --- | --- |
| Backend | Python, Django, Django REST Framework |
| Base de données | PostgreSQL |
| Frontend | React, Vite, Material UI, React Big Calendar, Axios |
| Déploiement | Docker, Docker Compose |

## Lancer le projet

1. Copier `.env.example` en `.env` et choisir un mot de passe pour la base de données.
2. Lancer :
   ```
   docker compose up --build
   ```
3. Ouvrir l'interface sur http://localhost:5173 (API sur http://localhost:8000/api).

Au démarrage, le backend crée les tables et charge des données de démonstration (`seed_data`).

## Organisation du dépôt

```
backend/
  core/models.py                      modèle de données (personnel, créneaux, contrats, absences, règles…)
  core/validators.py                  vérification des contraintes dures
  core/services/planning_generator.py génération automatique du planning
  core/views.py, serializers.py       API REST
frontend/
  src/pages/                          pages : soignants, créneaux, absences, affectations, calendrier, génération
docker-compose.yml                    base de données, backend et frontend
```
## Auteurs

Projet réalisé en équipe dans le cadre du cycle ingénieur IA & Big Data de l'EIGSI Casablanca.
