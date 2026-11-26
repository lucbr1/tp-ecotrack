# EcoTrack Analytics

Une organisation souhaite analyser des séries de mesures et conserver les résultats. Depuis une page React, l’utilisateur lance un calcul. L’API Node.js demande au service Python de calculer la moyenne et le maximum, puis enregistre le résultat dans PostgreSQL. La page affiche le résultat et l’historique.

```mermaid
flowchart TD
    F["Frontend React"] -->|"Requête depuis le navigateur"| A["API Node.js"]
    A -->|"Nombres"| W["Worker Python"]
    W -->|"Moyenne et maximum"| A
    A -->|"Sauvegarde et historique"| D["PostgreSQL"]
    A -->|"Résultat et historique"| F
```

Le JavaScript React s’exécute dans le navigateur. Le conteneur frontend sert les fichiers de la page. Le navigateur appelle localhost:5000 ; dans Docker, l’API contacte worker et db par leur nom de service.

## Votre mission

### 1. Identifier les services

| Dossier ou service | Technologie | Commande de lancement | Port |
|---|---|---|---|
| frontend | React et serveur Node.js | npm run build puis npm start | 3000 |
| api | Node.js Express | npm start | 5000 |
| worker | Python Flask | python app.py | 8000 |
| db | Image postgres:15-alpine | À configurer dans Compose | 5432 interne |


### 2. Tester Python avec un venv

Windows PowerShell :

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Linux ou macOS :

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Puis :

```bash
python -m pip install -r requirements.txt
python -c "import sys; print(sys.executable)"
python app.py
```

Le chemin Python doit contenir .venv. Ouvrir http://localhost:8000/health : résultat attendu {"status":"ok"}.


### 3. Créer les images

Un `Dockerfile` et un `.dockerignore` par service. Dépendances et code sont copiés dans l’image.

| Image | Base | Construction | Commande |
|---|---|---|---|
| `ecotrack-api:1.0` | `node:20-alpine` | `npm install` | `npm start` |
| `ecotrack-worker:1.0` | `python:3.12-slim` | `pip install -r requirements.txt` | `python app.py` |
| `ecotrack-frontend:1.0` | `node:20-alpine` | `npm install` puis `npm run build` | `npm start` |

`.dockerignore` : `node_modules` (api, frontend), `.venv` et `__pycache__` (worker).

### 4. Configurer Compose

| Service | Image | Réseaux | Port publié | Dépend de |
|---|---|---|---|---|
| db | `postgres:15-alpine` | reseau_interne | aucun | — |
| worker | build `./worker` | reseau_interne | aucun | — |
| api | build `./api` | reseau_interne, reseau_public | 5000 | db et worker (`service_healthy`) |
| frontend | build `./frontend` | reseau_public | 3000 | api |

- **Réseaux** : seule l’API (sur les deux réseaux) joint `db` et `worker`.
- **Démarrage** : l’API attend que `db` et `worker` soient `healthy`.
- **Persistance** : volume nommé `pg_data`.

### 5. Ajouter le secret

`db_password.txt` est ignoré par Git : le recréer après chaque clonage.

Windows PowerShell :

```powershell
Set-Content -NoNewline -Path db_password.txt -Value "UnMotDePasseSolide"
```

Linux ou macOS :

```bash
printf '%s' 'UnMotDePasseSolide' > db_password.txt
```

`db` et `api` le lisent dans `/run/secrets/db_password` via `POSTGRES_PASSWORD_FILE`.

### 6. Lancer et vérifier

À la racine, après création des fichiers Docker :

```bash
docker compose config -q
docker compose up -d --build
docker compose ps -a
```

Ouvrir http://localhost:3000 pour l’interface et http://localhost:5000/status pour vérifier les trois services backend.


Si nécessaire :

```bash
docker compose logs api
docker compose logs worker
docker compose logs db
docker compose logs frontend
```

### 7. Compléter le dépôt et remettre

Inclure le code fourni, les trois Dockerfiles, les .dockerignore, compose.yaml, requirements.txt, .gitignore et ce README complété.

#### Binôme

- BRUN Lucas - B1
- BIESZCZAD Lucas - B1

#### Lancement et arrêt

Lancement :

```powershell
Set-Content -NoNewline -Path db_password.txt -Value "UnMotDePasseSolide"
docker compose config -q
docker compose up -d --build
docker compose ps -a
```

Arrêt : `docker compose down` (garde la base) ou `docker compose down -v` (supprime `pg_data`).

#### Preuves

| Commande ou action | Attendu | Explication |
|---|---|---|
| `docker compose ps -a` | 4 services `Up`, `db` et `worker` `healthy` | Images construites, healthchecks OK |
| `Invoke-RestMethod http://localhost:5000/status` | `api`, `db`, `worker` : `ok` | L’API joint les services par leur nom |
| Ouvrir http://localhost:3000 | L’interface s’affiche | `app.js` généré au build |

#### Vérification du calcul

```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:5000/analyze -ContentType "application/json" -Body '{"numbers":[10,20,30]}'
```

`average` 20, `maximum` 30. Calcul par le worker, enregistrement par l’API.

#### Vérification de la persistance

```powershell
docker compose down
docker compose up -d
Invoke-RestMethod http://localhost:5000/history
```

Le calcul précédent est toujours là, car `pg_data` survit à `down`.

#### Vérification des réseaux

```powershell
docker network inspect tp-ecotrack_reseau_interne --format '{{range .Containers}}{{.Name}} {{end}}'
docker network inspect tp-ecotrack_reseau_public --format '{{range .Containers}}{{.Name}} {{end}}'
```

`db`, `worker`, `api` sur l’interne ; `api`, `frontend` sur le public.


#### Vérification du secret

```powershell
docker compose exec api ls /run/secrets/
```

Le fichier `db_password` est présent : l’API a bien reçu le secret.

Exclure db_password.txt, .env, .venv et node_modules. Après un nouveau clonage, un lecteur doit pouvoir recréer le secret et démarrer l’application.

Déposer le lien du dépôt GitLab dans le devoir Moodle avant l’échéance annoncée. Donner accès à l’enseignante.

### Endpoints fournis

| Service | Méthode et chemin | Rôle |
|---|---|---|
| worker | GET /health | Vérifier Python |
| worker | POST /analyze | Recevoir {"numbers":[10,20,30]} et calculer |
| api | GET /health | Vérifier le processus Node.js |
| api | GET /status | Vérifier PostgreSQL et worker |
| api | POST /analyze | Calculer via Python et enregistrer |
| api | GET /history | Lire les 50 derniers résultats |
