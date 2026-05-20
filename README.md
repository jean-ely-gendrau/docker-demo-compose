# Démo Docker Compose — 1 service

## Lancer

```bash
docker compose up
```

Puis ouvrir : http://localhost:8080

## Arrêter

Dans le terminal : `Ctrl + C`
Puis pour nettoyer : `docker compose down`

## Ce qu'il faut retenir

- Le `docker-compose.yml` DÉCRIT ce qu'on veut (un service Nginx).
- `docker compose up` LIT ce fichier et démarre tout automatiquement.
- Avant Compose, il fallait taper une longue commande `docker run`
  avec toutes les options. Ici, tout est écrit une fois dans le fichier.

## Fichiers

```
demo-compose/
├── docker-compose.yml   <- la description du service
└── site/
    └── index.html       <- la page affichée
```
