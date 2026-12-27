# NovaFuel — Déploiement sur un nouveau VPS

Package de déploiement complet : **API REST + Console Web (Blazor Server) + PostgreSQL**, le tout orchestré par Docker Compose. Aucune compilation nécessaire sur le serveur — les applications sont déjà publiées (`publish/`).

## Contenu du package

```
novafuel-deploy/
├── publish/api/          ← API NovaFuel (ASP.NET Core 8, pré-publiée)
├── publish/web/          ← Console Web Blazor Server (pré-publiée)
├── docker-compose.yml    ← Orchestration : db (Postgres 16) + api + web
├── Dockerfile.api        ← Image API (copie publish/api)
├── Dockerfile.web        ← Image Web (copie publish/web)
├── .env.example          ← Secrets à renseigner
└── nginx-novafuel.conf   ← Reverse proxy nginx (incluant le WebSocket Blazor)
```

## Prérequis

- VPS Linux (Ubuntu/Debian testés), DNS du domaine pointant vers l'IP du serveur
- Docker + Docker Compose installés :

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install -y docker.io docker-compose-v2 nginx certbot python3-certbot-nginx
sudo systemctl enable --now docker
```

## Installation

### 1. Décompresser le package

```bash
unzip novafuel-deploy.zip -d /opt/novafuel
cd /opt/novafuel
```

### 2. Configurer les secrets

```bash
cp .env.example .env
nano .env
```

| Variable | Rôle |
|---|---|
| `DB_PASSWORD` | Mot de passe PostgreSQL (fort) |
| `JWT_SECRET` | Chaîne aléatoire ≥ 32 car. — `openssl rand -hex 32` |
| `ADMIN_PASSWORD` | Mot de passe du compte `admin` créé au 1er démarrage |
| `SEED_DEMO` | `false` en production (`true` = données de démo) |

### 3. Lancer les services

```bash
docker compose up -d --build
docker compose ps        # db=healthy, api et web = running
docker compose logs -f api   # vérifier : migrations EF appliquées automatiquement
```

Au premier démarrage, l'API **applique les migrations et crée le compte `admin`** automatiquement.

Ports internes exposés uniquement en localhost :
- API → `127.0.0.1:5083`
- Web → `127.0.0.1:5090`

### 4. Configurer nginx (reverse proxy)

```bash
# Adapter le domaine dans le fichier (3 occurrences de "votre-domaine.com")
nano nginx-novafuel.conf

sudo cp nginx-novafuel.conf /etc/nginx/sites-available/novafuel
sudo ln -s /etc/nginx/sites-available/novafuel /etc/nginx/sites-enabled/novafuel
sudo nginx -t && sudo systemctl reload nginx
```

> ⚠️ **Le bloc `/_blazor` (WebSocket) est obligatoire** — sans lui, toute l'interface s'affiche mais aucun bouton ne fonctionne.

### 5. HTTPS avec Let's Encrypt

```bash
sudo certbot --nginx -d votre-domaine.com
sudo systemctl enable certbot.timer   # renouvellement automatique
```

## Vérification

```bash
curl -I https://votre-domaine.com/login          # 200 — console web
curl https://votre-domaine.com/api/v1/auth/login -X POST \
  -H 'Content-Type: application/json' \
  -d '{"userName":"admin","password":"<ADMIN_PASSWORD>"}'   # JSON avec accessToken
```

Connexion web : `admin` / `ADMIN_PASSWORD` (à changer après la 1ère connexion).

## Ports réseau à ouvrir (pare-feu)

| Port | Usage |
|---|---|
| 80 | HTTP (redirection HTTPS) |
| 443 | HTTPS |
| 22 | SSH |

Les ports 5083/5090/5432 restent en localhost/interne — ne pas les exposer.

## Mise à jour (futures versions)

```bash
# Remplacer le contenu de publish/ par les nouveaux binaires, puis :
cd /opt/novafuel && docker compose build api web && docker compose up -d api web
```

## Application mobile

La tablette Android (APK NovaFuel) pointe vers `https://votre-domaine.com` — l'adresse du serveur est modifiable sur l'écran de connexion (« Changer l'adresse du serveur »).
