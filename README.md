# CampusCar : API backend

CampusCar est une application de covoiturage pour les étudiants de l'UCAD (Dakar).
Ce dépôt contient l'API REST qui gère les trajets, les réservations, les paiements
et la confiance entre utilisateurs. L'application mobile (Flutter) est dans le dépôt
[campus_car](https://github.com/m-Oda893/campus_car).

## Problème résolu

Les déplacements quotidiens vers l’Université Cheikh Anta Diop de Dakar (UCAD) représentent un véritable défi pour de nombreux étudiants, notamment ceux résidant en banlieue. Entre les embouteillages, la durée des trajets, la saturation des transports en commun et le coût parfois élevé des alternatives de transport, se rendre à l’université peut devenir une contrainte importante.

## Fonctionnalités

- Publication de trajets par des chauffeurs dont le permis est vérifié
- Réservation de places, avec confirmation par le chauffeur
- Recherche de trajets par **zones** (UCAD, Pikine, Parcelles Assainies, Rufisque...)
  avec alias de quartiers
- Paiements : caution et paiement des places via [Wave / autres, à préciser]
- Avis et notes sur les chauffeurs
- Notifications
- Signalements
- Règles anti-abus : annulation tardive (moins de 3 h avant le départ), suspension
  après 3 annulations tardives, clôture automatique des trajets oubliés
- Prix par place encadré (500 à 1500 FCFA)

## Technologies

- Python, Django, Django REST Framework
- Authentification par token
- PostgreSQL

## Installation

```bash
git clone https://github.com/m-Oda893/campuscar_backend.git
cd campuscar_backend
python -m venv .venv
.venv\Scripts\activate        # Linux/Mac : source .venv/bin/activate
pip install -r requirements.txt
```

Crée une base PostgreSQL nommée `campuscar_db`, puis :

```bash
python manage.py migrate
python creer_zones.py   # [à adapter : voir la note ci-dessous]
python manage.py runserver
```

## Configuration

Le projet démarre sans configuration en local. Pour personnaliser, ces variables
d'environnement sont lues par `config/settings.py` :

| Variable | Rôle |
|---|---|
| `DJANGO_SECRET_KEY` | Clé secrète Django |
| `DJANGO_DEBUG` | `True` ou `False` |
| `DJANGO_ALLOWED_HOSTS` | Hôtes autorisés, séparés par des virgules |
| `DB_PASSWORD` | Mot de passe PostgreSQL |

## Données de démonstration

## Données de démonstration

Les scripts `creer_zones.py` et `creer_demo.py` utilisent les modèles Django, ils se lancent donc via le shell Django. Il faut d'abord créer les zones, puis les données de démo :

```bash
python manage.py shell -c "exec(open('creer_zones.py', encoding='utf-8').read())"
python manage.py shell -c "exec(open('creer_demo.py', encoding='utf-8').read())"
```

`creer_demo.py` crée 5 comptes de test (mot de passe commun : `Demo1234!`) :

| Compte | Rôle |
|---|---|
| `demo_chauffeur` (Mamadou) | Chauffeur vérifié, pour publier un trajet en direct |
| `demo_chauffeur2` (Awa) | Chauffeur secondaire, avec trajets ouverts, complets, annulés et terminés |
| `demo_passager` (Fatou) | Passagère sans réservation |
| `demo_passager2` (Moussa) | Passager avec demandes et réservations |
| `demo_bloque` (Ibrahima) | Compte suspendu (3 annulations tardives) |

Le script est relançable : il supprime d'abord les anciens comptes `demo_*` et leurs données, puis les recrée. Les dates des trajets sont calculées par rapport à l'heure d'exécution.

## Captures d'écran

<p>
  <img src="docs/screenshots/recherche.jpeg" width="200" />
  <img src="docs/screenshots/publication.jpeg" width="200" />
  <img src="docs/screenshots/reservation.jpeg" width="200" />
  <img src="docs/screenshots/notifications.jpeg" width="200" />
  <img src="docs/screenshots/signalement.jpeg" width="200" />
  <img src="docs/screenshots/permis.jpeg" width="200" />
  <img src="docs/screenshots/note.jpeg" width="200" />
</p>

## Auteure

Oda, étudiante en Licence 3 Informatique à l'UCAD.
https://www.linkedin.com/in/oda-mareme-sow-b0ba75342/