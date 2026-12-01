# TP Cloud — Premiers conteneurs avec Docker

**Introduction au Cloud Computing**
**Étudiant en sciences informatiques :** YEO Gnenakan Ibrahima

## Contenu du dépôt

| Élément | Description |
|---|---|
| [`TP2.md`](TP2.md) | Compte rendu : commandes, sorties, mesures et réponses aux questions |
| [`api/`](api/) | API fil rouge (Flask) : `app.py`, `requirements.txt`, `Dockerfile`, `.dockerignore` |

## Image publiée

Image publique sur GitHub Container Registry :
[`ghcr.io/yeo-ibrahima/api-fil-rouge:1.1`](https://github.com/users/YEO-IBRAHIMA/packages/container/package/api-fil-rouge)

## Lancer l'API

```bash
docker run -d --name api -p 5000:5000 -e BINOME="YEO-IBRAHIMA" ghcr.io/yeo-ibrahima/api-fil-rouge:1.1
curl http://localhost:5000          # message, nom, identifiant du conteneur
curl http://localhost:5000/sante    # {"statut":"ok"}
curl http://localhost:5000/version  # {"version":"1.1"}
```

## Reconstruire l'image depuis le code

```bash
cd api
docker build -t api:1.1 .
```
