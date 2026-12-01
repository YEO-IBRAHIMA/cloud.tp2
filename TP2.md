# TP 2 — Premiers conteneurs avec Docker

**Introduction au Cloud Computing — Séance 3**
**Étudiant en sciences informatiques :** YEO Gnenakan Ibrahima
**Image publiée :** [`ghcr.io/yeo-ibrahima/api-fil-rouge:1.1`](https://github.com/users/YEO-IBRAHIMA/packages/container/package/api-fil-rouge) (publique)

---

## Environnement

| Élément | Valeur |
|---|---|
| Hôte | Windows, VirtualBox |
| VM | `ubuntu-srv` — Ubuntu 26.10, 1,6 Gio de RAM |
| Utilisateur de la VM | `yeo` (remplace `etudiant` dans l'énoncé) |
| Accès | `ssh -p 2222 yeo@127.0.0.1` |
| Docker | 29.7.2 (containerd 2.3.4, runc 1.5.1) |

**Remarque.** Ce TP a été réalisé **individuellement**. La variable d'environnement `BINOME` et le champ `binome` de l'API sont conservés tels que définis dans l'énoncé ; ils contiennent ici le nom de l'étudiant.

**Remarques sur la préparation.** La VM créée au TP 1 s'appelait `ubuntu_server` et n'avait aucune redirection de port. Nous l'avons renommée en `ubuntu-srv`, puis nous avons ajouté les trois redirections VM éteinte (`modifyvm` au lieu de `controlvm`) :

```powershell
VBoxManage modifyvm "ubuntu_server" --name ubuntu-srv
VBoxManage modifyvm ubuntu-srv --natpf1 "ssh,tcp,127.0.0.1,2222,,22"
VBoxManage modifyvm ubuntu-srv --natpf1 "web,tcp,127.0.0.1,8080,,8080"
VBoxManage modifyvm ubuntu-srv --natpf1 "api,tcp,127.0.0.1,5000,,5000"
VBoxManage startvm ubuntu-srv --type headless
```

---

## Partie 0 — Installer Docker

### Commandes

```bash
sudo apt update
sudo apt install -y docker.io docker-buildx docker-compose-v2
sudo usermod -aG docker $USER
exit
# reconnexion SSH
docker version
docker info | grep -E "Server Version|Storage Driver|Cgroup|Kernel Version"
docker compose version
groups
```

### Sorties

```
Client:  Version: 29.7.2   API version: 1.55
Server:  Engine Version: 29.7.2   containerd 2.3.4   runc 1.5.1
 Server Version: 29.7.2
 Storage Driver: overlayfs
 Cgroup Driver: systemd
 Cgroup Version: 2
 Kernel Version: 7.3.0-11-generic
Docker Compose version 2.40.3
yeo adm cdrom sudo dip plugdev users lxd docker lpadmin
```

> 📸 *Capture : sortie de `docker version`*

### Questions

**Q1. Quelle version de Docker est installée ? Quel noyau utilise-t-il ?**
La version installée est **Docker 29.7.2** (client et serveur, API 1.55), avec containerd 2.3.4 et runc 1.5.1. Docker utilise le noyau **7.3.0-11-generic**, c'est-à-dire **le noyau de la VM ubuntu-srv elle-même**. Docker n'apporte pas de noyau propre : tous les conteneurs partagent celui de la machine hôte.

**Q2. Pourquoi être membre du groupe docker revient-il presque à être administrateur ? Quelle précaution ?**
Le groupe `docker` donne accès au démon `dockerd`, qui **s'exécute en root**. Un membre du groupe peut donc lancer un conteneur qui monte tout le système de fichiers de l'hôte, par exemple `docker run -v /:/hote ...`, puis lire ou modifier n'importe quel fichier (`/etc/shadow`, `/etc/sudoers`…). C'est en pratique un accès administrateur sans passer par `sudo`.
**Précaution :** sur un serveur partagé, il ne faut ajouter au groupe `docker` que des personnes de confiance, au même titre que les administrateurs. On peut aussi utiliser le **mode rootless** de Docker, où le démon tourne sans les droits root.

---

## Partie 1 — Lancer et inspecter des conteneurs

### 1.1 Premier conteneur

```bash
docker run hello-world
docker images
docker ps -a
```

`docker ps -a` montre le conteneur `hello-world` à l'état `Exited (0)` : il a exécuté son programme puis s'est arrêté.

> 📸 *Capture : message de `hello-world`*

### 1.2 Un serveur web en une commande

```bash
docker run -d --name web -p 8080:80 nginx
docker ps
curl -s http://localhost:8080 | head -n 5
```

```
CONTAINER ID   IMAGE   COMMAND                  STATUS         PORTS                  NAMES
49183d7249f2   nginx   "/docker-entrypoint.…"   Up 3 seconds   0.0.0.0:8080->80/tcp   web
```

La page « Welcome to nginx! » s'affiche dans le navigateur de l'hôte à l'adresse `http://127.0.0.1:8080`.

> 📸 *Capture : navigateur sur http://127.0.0.1:8080*

**Incident rencontré.** Après un redémarrage de la VM, `docker run --name web` a échoué avec `Conflict. The container name "/web" is already in use`. L'ancien conteneur était arrêté (`Exited`), mais pas supprimé. Nous l'avons supprimé avec `docker rm -f web`. Arrêter un conteneur ne le supprime pas.

### 1.3 Regarder à l'intérieur

```bash
docker exec web cat /etc/os-release | head -n 2
cat /etc/os-release | head -n 2
docker exec web uname -r
uname -r
```

| | Conteneur `web` | VM ubuntu-srv |
|---|---|---|
| Distribution | Debian GNU/Linux 13 (trixie) | Ubuntu 26.10 |
| Noyau (`uname -r`) | 7.3.0-11-generic | 7.3.0-11-generic |

```bash
docker logs --tail 5 web
docker top web
ps aux | grep "nginx: master" | grep -v grep
docker stats --no-stream web
```

```
# docker top web
UID      PID    PPID   CMD
root     1892   1869   nginx: master process nginx -g daemon off;
syslog   1968   1892   nginx: worker process

# ps aux (dans la VM)
root     1892  0.1  0.5  14988  9216 ?  Ss  20:20  0:00 nginx: master process nginx -g daemon off;

# docker stats
CONTAINER ID   NAME   CPU %   MEM USAGE / LIMIT     MEM %   NET I/O          PIDS
49183d7249f2   web    0.00%   2.961MiB / 1.603GiB   0.18%   5.5kB / 4.91kB   2
```

Les journaux montrent les requêtes du navigateur, qui viennent de l'adresse `10.0.2.2` : c'est l'hôte Windows vu depuis la VM, à travers le NAT de VirtualBox.

### 1.4 Un conteneur est éphémère

```bash
docker exec web sh -c 'echo "<h1>YEO Gnenakan Ibrahima</h1>" > /usr/share/nginx/html/index.html'
curl -s http://localhost:8080
# <h1>YEO Gnenakan Ibrahima</h1>
docker rm -f web
docker run -d --name web -p 8080:80 nginx
curl -s http://localhost:8080 | grep -o "<title>.*</title>"
# <title>Welcome to nginx!</title>    ← la modification a disparu
```

Avec un volume :

```bash
mkdir -p ~/site
echo '<meta charset="utf-8"><h1>YEO Gnenakan Ibrahima : servi depuis un volume</h1>' > ~/site/index.html
docker rm -f web
docker run -d --name web -p 8080:80 -v ~/site:/usr/share/nginx/html:ro nginx
curl -s http://localhost:8080
# <h1>YEO Gnenakan Ibrahima : servi depuis un volume</h1>
```

La page survit à la suppression et à la recréation du conteneur. Elle se met aussi à jour **immédiatement** quand on modifie `~/site/index.html` dans la VM, sans toucher au conteneur.

> 📸 *Capture : navigateur affichant la page servie depuis le volume*

*Remarque :* sans la balise `<meta charset="utf-8">`, le navigateur affichait « BinÃ´me ». Le fichier est encodé en UTF-8, mais la page ne le déclarait pas, et le navigateur l'interprétait dans un autre encodage.

### Questions

**Q1. D'après le message de hello-world, quelles sont les quatre étapes réalisées par Docker ?**
1. Le **client** Docker contacte le **démon** Docker.
2. Le démon **télécharge l'image** `hello-world` depuis **Docker Hub**.
3. Le démon **crée un conteneur** à partir de cette image, qui exécute le programme produisant le message.
4. Le démon **renvoie la sortie au client**, qui l'affiche dans le terminal.

**Q2. Le conteneur web et la VM ont-ils la même distribution ? Le même noyau ?**
**Non pour la distribution, oui pour le noyau.** Le conteneur est basé sur **Debian 13**, alors que la VM est sous **Ubuntu 26.10**. En revanche, `uname -r` renvoie le même noyau, **7.3.0-11-generic**, des deux côtés. Comme vu en cours, une VM virtualise le matériel et embarque son propre noyau, tandis qu'un conteneur virtualise seulement le système d'exploitation. Il n'emporte que l'espace utilisateur (bibliothèques et fichiers de la distribution) et **partage le noyau de l'hôte**.

**Q3. Les processus Nginx du conteneur apparaissent-ils dans `ps aux` sur la VM ?**
**Oui.** Le processus `nginx: master` apparaît dans `ps aux` sur la VM avec **le même PID (1892)** que dans `docker top`. Un conteneur n'est donc pas une machine séparée, mais un **ensemble de processus ordinaires de l'hôte, isolés par le noyau** : les *namespaces* limitent ce qu'ils voient (processus, réseau, fichiers), et les *cgroups* limitent ce qu'ils consomment (CPU, mémoire). C'est ce qui le rend si léger.
On remarque aussi que le processus worker appartient à `syslog` côté VM : dans le conteneur, Nginx tourne avec l'UID 101, et cet UID correspond à `syslog` dans le `/etc/passwd` de la VM.

**Q4. Chemin d'une requête du navigateur de l'hôte jusqu'à Nginx ?**

```
Navigateur (hôte Windows) → 127.0.0.1:8080
   │ redirection n°1 : VirtualBox NAT (règle "web", hôte 8080 → VM 8080)
   ▼
VM ubuntu-srv, port 8080
   │ redirection n°2 : Docker (-p 8080:80)
   ▼
Conteneur web, port 80 → Nginx
```

La requête traverse **deux redirections de port** : celle de VirtualBox (hôte vers VM), puis celle de Docker (VM vers conteneur).

**Q5. Pourquoi la page modifiée a-t-elle disparu après `docker rm` ? Que change `-v` ?**
Une modification faite dans un conteneur est écrite dans sa **couche inscriptible**, une fine couche propre à ce conteneur et posée au-dessus des couches en lecture seule de l'image. `docker rm` supprime le conteneur **avec cette couche**. Le nouveau conteneur repart de l'image `nginx` intacte. Un conteneur est donc **éphémère** : on ne doit rien y stocker d'important.
L'option `-v ~/site:/usr/share/nginx/html:ro` **monte un dossier de la VM** dans le conteneur. Les données vivent **en dehors du conteneur** : elles survivent à sa suppression et se modifient depuis la VM sans reconstruire l'image. `:ro` (*read-only*) empêche le conteneur de les modifier. C'est le principe de la **persistance des données** (bases de données, fichiers envoyés par les utilisateurs…).

---

## Partie 2 — Comparer conteneur et VM

### Commandes

```bash
docker pull alpine
docker images
time docker run --rm alpine echo "Bonjour depuis un conteneur"
time docker run --rm alpine echo "Bonjour depuis un conteneur"
docker run --rm alpine cat /etc/os-release
systemd-analyze
free -h
docker stats --no-stream web
```

### Sorties

```
IMAGE                DISK USAGE   CONTENT SIZE
alpine:latest        13MB         3.94MB
hello-world:latest   25.9kB       9.49kB
nginx:latest         243MB        66.8MB

1er run : real 0m3.525s
2e run  : real 0m1.557s

PRETTY_NAME="Alpine Linux v3.24"

Startup finished in 3.630s (kernel) + 14.049s (initrd) + 50.815s (userspace) = 1min 8.496s

               total   used    free    shared  buff/cache  available
Mem:           1.6Gi   431Mi   723Mi   1.2Mi   633Mi       1.2Gi

web   0.00%   2.703MiB / 1.603GiB   0.16%
```

### Tableau comparatif

| Mesure | VM ubuntu-srv | Conteneur nginx | Conteneur alpine |
|---|---|---|---|
| Taille sur disque | **5,07 Go** (`ubuntu_server.vdi`) | **243 Mo** (66,8 Mo compressé) | **13 Mo** (3,94 Mo compressé) |
| Temps de démarrage | **1 min 8,5 s** (`systemd-analyze`) | — | **1,56 s** (2ᵉ `time`) |
| Mémoire utilisée | **431 Mio** (`free -h`) | **2,7 Mio** (`docker stats`) | — |
| Système | Ubuntu 26.10 complet + noyau 7.3.0-11 | Debian 13 (trixie), sans noyau | Alpine Linux 3.24, sans noyau |

### Questions

**Q1. Dans quel rapport le conteneur est-il plus léger et plus rapide que la VM ?**

| Critère | Rapport mesuré | Ordre de grandeur |
|---|---|---|
| Disque | 5,07 Go / 13 Mo (alpine) ≈ **×390** ; 5,07 Go / 243 Mo (nginx) ≈ ×20 | **×100** |
| Mémoire | 431 Mio / 2,7 Mio (nginx) ≈ **×160** | **×100** |
| Démarrage | 68,5 s / 1,56 s ≈ **×44** | **×10 à ×100** |

Les mesures **confirment le tableau du cours** : un conteneur se compte en Mo et en secondes, une VM en Go et en minutes. L'écart vient du fait que la VM démarre un **système complet** (micrologiciel, noyau, initrd, tous les services), alors que le conteneur lance seulement **un processus** sur un noyau déjà démarré.
Les 1,56 s mesurées par `time` incluent aussi le travail autour du conteneur (dialogue client/démon, création du réseau et des namespaces, suppression grâce à `--rm`), dans une VM aux ressources limitées. La commande `echo` elle-même ne dure que quelques millisecondes.

**Q2. Pourquoi le premier `time docker run` est-il plus long que le second ?**
Au premier lancement (3,5 s), rien n'est encore « chaud ». Docker doit lire les couches de l'image sur le disque et préparer le système de fichiers overlay, et le démon initialise certaines ressources (réseau, runtime). Au second lancement (1,56 s), ces fichiers sont déjà dans le **cache mémoire** du noyau. Si l'image n'avait pas été présente en local, le premier lancement aurait en plus dû la **télécharger** depuis Docker Hub. Ici, ce n'était pas le cas : `Image is up to date`.

**Q3. Citez un cas où vous choisiriez quand même une VM.**
- Quand on a besoin d'un **autre noyau ou d'un autre système d'exploitation** : par exemple, faire tourner Windows Server ou une application Windows sur un hôte Linux. Un conteneur partage forcément le noyau de l'hôte.
- Quand il faut une **isolation forte** entre clients qui ne se font pas confiance (hébergement mutualisé) : avec un noyau partagé, une faille du noyau peut toucher tous les conteneurs.
- Quand l'application doit **modifier le noyau** (modules, paramètres système).

---

## Partie 3 — Conteneuriser l'API fil rouge

### Fichiers (dossier `api/` du dépôt)

**`app.py`**

```python
import os
import socket
from flask import Flask, jsonify

app = Flask(__name__)

@app.get("/")
def accueil():
    return jsonify(
        message="API fil rouge",
        binome=os.environ.get("BINOME", "inconnu"),
        conteneur=socket.gethostname(),
    )

@app.get("/sante")
def sante():
    return jsonify(statut="ok")

@app.get("/version")
def version():
    return jsonify(version="1.1")

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

**`requirements.txt`**

```
flask>=3,<4
```

**`Dockerfile`**

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

**`.dockerignore`**

```
__pycache__/
*.pyc
.git
```

### Construction de l'image

```bash
docker build -t api:1.0 .
docker images api
docker history api:1.0
```

```
[+] Building 39.4s (10/10) FINISHED
 => [1/5] FROM docker.io/library/python:3.12-slim                 15.1s
 => [2/5] WORKDIR /app                                             0.4s
 => [3/5] COPY requirements.txt .                                  0.4s
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt      12.4s
 => [5/5] COPY . .                                                 0.6s

IMAGE     ID             DISK USAGE   CONTENT SIZE
api:1.0   d6ea3d11022f   198MB        48.3MB

CREATED BY                                      SIZE
CMD ["python" "app.py"]                         0B        ┐
EXPOSE [5000/tcp]                               0B        │
COPY . . # buildkit                             20.5kB    │ notre
RUN /bin/sh -c pip install --no-cache-dir -r…   15.3MB    │ Dockerfile
COPY requirements.txt . # buildkit              12.3kB    │ (6 couches)
WORKDIR /app                                    8.19kB    ┘
CMD ["python3"]                                 0B        ┐
RUN /bin/sh -c set -eux;  for src in idle3 p…   16.4kB    │
RUN /bin/sh -c set -eux;   savedAptMark="$(a…   41.4MB    │
ENV PYTHON_SHA256=...                           0B        │ image de base
ENV PYTHON_VERSION=3.12.16                      0B        │ python:3.12-slim
ENV GPG_KEY=...                                 0B        │ (10 couches)
RUN /bin/sh -c set -eux;  apt-get update;  a…   4.93MB    │
ENV LANG=C.UTF-8                                0B        │
ENV PATH=/usr/local/bin:...                     0B        │
# debian.sh --arch 'amd64' out/ 'trixie' ...    87.7MB    ┘
```

### Lancement

```bash
docker run -d --name api -p 5000:5000 -e BINOME="YEO-IBRAHIMA" api:1.0
curl -s http://localhost:5000/sante
docker logs api
```

```
{"statut":"ok"}

 * Running on http://172.17.0.3:5000
172.17.0.1 - - [30/Nov/2026 20:51:40] "GET / HTTP/1.1" 200 -
172.17.0.1 - - [30/Nov/2026 20:51:40] "GET /sante HTTP/1.1" 200 -
```

Réponse de la route `/`, avec le nom passé en variable d'environnement :

```bash
docker run -d --name api -p 5000:5000 -e BINOME="YEO-IBRAHIMA" ghcr.io/yeo-ibrahima/api-fil-rouge:1.1
curl -s http://localhost:5000
```

```
{"binome":"YEO-IBRAHIMA","conteneur":"b6b1d93dd654","message":"API fil rouge"}
```

*Remarque :* les sorties qui affichent le nom (cette réponse et celles des trois copies ci-dessous) ont été relevées à nouveau avec l'image publiée `ghcr.io/yeo-ibrahima/api-fil-rouge:1.1`. Ses routes `/` et `/sante` sont identiques à celles de `api:1.0`. L'image n'a pas eu besoin d'être reconstruite : seule la valeur de la variable `BINOME`, fournie au lancement, a changé.

> 📸 *Capture : navigateur sur http://127.0.0.1:5000*

### Trois copies de la même image

```bash
for p in 5001 5002 5003; do docker run -d --name api-$p -p $p:5000 -e BINOME="YEO-IBRAHIMA" ghcr.io/yeo-ibrahima/api-fil-rouge:1.1; done
for p in 5001 5002 5003; do curl -s http://localhost:$p; echo; done
```

```
{"binome":"YEO-IBRAHIMA","conteneur":"105d145cb879","message":"API fil rouge"}
{"binome":"YEO-IBRAHIMA","conteneur":"3a7375f1a78a","message":"API fil rouge"}
{"binome":"YEO-IBRAHIMA","conteneur":"e6b0fea832ef","message":"API fil rouge"}
```

### Version 1.1 et cache de construction

Après l'ajout de la route `/version` dans `app.py` :

```bash
docker build -t api:1.1 .
docker rm -f api && docker run -d --name api -p 5000:5000 -e BINOME="YEO-IBRAHIMA" api:1.1
curl -s http://localhost:5000/version
```

```
[+] Building 7.2s (10/10) FINISHED
 => CACHED [2/5] WORKDIR /app                                      0.0s
 => CACHED [3/5] COPY requirements.txt .                           0.0s
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt 0.0s
 => [5/5] COPY . .                                                 0.5s

{"version":"1.1"}
```

### Questions

**Q1. Taille de l'image `api:1.0` ? Nombre de couches ? Lesquelles viennent de notre Dockerfile ?**
L'image `api:1.0` occupe **198 Mo** sur le disque (48,3 Mo compressés, c'est-à-dire la taille transférée lors d'un `push`). `docker history` affiche **16 couches** :
- **6 viennent de notre Dockerfile** : `WORKDIR /app` (8,19 kB), `COPY requirements.txt` (12,3 kB), `RUN pip install` (15,3 Mo, Flask et ses dépendances), `COPY . .` (20,5 kB, notre code), `EXPOSE 5000` et `CMD` (0 o, de simples métadonnées) ;
- **10 viennent de l'image de base** `python:3.12-slim` : Debian 13 (87,7 Mo), Python 3.12 (41,4 Mo), les outils système (4,93 Mo) et des variables d'environnement.

Notre propre code ne pèse que quelques kilo-octets : presque toute la taille de l'image vient de sa base.

**Q2. Pourquoi copier `requirements.txt` et installer les dépendances avant de copier le code ?**
Docker construit l'image couche par couche et garde chaque couche en **cache**. Au build suivant, il réutilise une couche tant que son instruction et ses fichiers d'entrée sont identiques. Dès qu'une couche change, **toutes celles qui suivent sont reconstruites**.
En copiant `requirements.txt` et en installant les dépendances **avant** de copier le code, on place l'étape lente (`pip install`, 12,4 s) **avant** la partie qui change souvent (le code). À l'étape 6, nous n'avons modifié que `app.py` : `WORKDIR`, `COPY requirements.txt` et `RUN pip install` sont marquées **CACHED**, et seule `COPY . .` est refaite. Le build est passé de **39,4 s à 7,2 s**. Si le code avait été copié avant le `pip install`, chaque modification du code aurait forcé la réinstallation de toutes les dépendances.

**Q3. Que renvoie le champ `conteneur` pour les trois copies ? Quelle caractéristique du cloud cela illustre-t-il ?**
Le champ `conteneur` renvoie une valeur **différente** pour chaque copie (`105d145cb879`, `3a7375f1a78a`, `e6b0fea832ef`). C'est le nom d'hôte de chaque conteneur, qui correspond à son identifiant court. Ce sont trois **instances indépendantes** de la **même image**, lancées en quelques secondes.
Cette expérience illustre l'**élasticité rapide** (*rapid elasticity*) du cloud : on ajoute ou on retire des instances identiques à la demande pour absorber la charge (mise à l'échelle horizontale). Un répartiteur de charge placé devant les trois copies distribuerait les requêtes entre elles.

**Q4. Pourquoi passer le nom (variable `BINOME`) par une variable d'environnement ? Quel lien avec les secrets ?**
Avec une variable d'environnement (`-e BINOME=...`), **la même image** peut servir dans des contextes différents sans être reconstruite : la configuration est fournie au lancement, et elle est **séparée du code**. C'est un principe des applications cloud (méthode « 12-factor »).
C'est indispensable pour les **secrets** (mots de passe, clés d'API) : écrits dans le code, ils seraient copiés dans une couche de l'image et lisibles par toute personne qui la récupère, même s'ils étaient supprimés dans une couche suivante. Passés au lancement (variables d'environnement, ou gestionnaire de secrets en production), ils ne sont **jamais stockés dans l'image**.

---

## Partie 4 — Publier l'image et nettoyer

Registre choisi : **GitHub Container Registry (option B)**.

### Publication

```bash
docker login ghcr.io -u yeo-ibrahima          # mot de passe = jeton GitHub (write:packages)
docker tag api:1.1 ghcr.io/yeo-ibrahima/api-fil-rouge:1.1
docker push ghcr.io/yeo-ibrahima/api-fil-rouge:1.1
```

```
Login Succeeded
The push refers to repository [ghcr.io/yeo-ibrahima/api-fil-rouge]
8efb547f0f59: Pushed
44136fa355b3: Pushed
...
67ea2e3ad608: Pushed
1.1: digest: sha256:ca297e463f2af2628a0e975f1aef03cb372fee1df028b974180456c16e5d82d7 size: 856
```

`docker tag` ne copie rien : il ajoute un second nom à la même image (même ID `ca297e463f2a`). Le paquet a ensuite été rendu **public** dans les paramètres GitHub (Package settings → Change visibility → Public).

> 📸 *Capture : page GitHub du paquet api-fil-rouge (Public, version 1.1)*

### Vérification depuis le registre

```bash
docker rm -f api
docker rmi ghcr.io/yeo-ibrahima/api-fil-rouge:1.1 api:1.1
docker run -d --name api -p 5000:5000 -e BINOME="YEO-IBRAHIMA" ghcr.io/yeo-ibrahima/api-fil-rouge:1.1
curl -s http://localhost:5000/version
```

```
Unable to find image 'ghcr.io/yeo-ibrahima/api-fil-rouge:1.1' locally
1.1: Pulling from yeo-ibrahima/api-fil-rouge
44136fa355b3: Already exists
67ea2e3ad608: Pull complete
8efb547f0f59: Download complete
Digest: sha256:ca297e463f2af2628a0e975f1aef03cb372fee1df028b974180456c16e5d82d7
{"version":"1.1"}
```

Le digest est **identique** au push et au pull : l'image récupérée est exactement celle qui a été publiée. Un second `pull`, fait **après `docker logout ghcr.io`**, a aussi réussi, ce qui confirme que l'image est accessible sans authentification.

### Nettoyage

```bash
docker rm -f $(docker ps -aq)
docker system df
docker image prune -a -f
docker system df
```

```
# Avant
TYPE            TOTAL   ACTIVE   SIZE      RECLAIMABLE
Images          5       0        336.6MB   139MB (41%)
Build Cache     12      0        110.3MB   36.86kB

Total reclaimed space: 154.3MB

# Après
Images          0       0        0B        0B
Build Cache     12      0        110.3MB   110.3MB
```

Docker reste installé dans la VM pour la séance 4.

### Questions

**Q1. Adresse complète de l'image publiée ? Publique ou privée ?**
L'image est **`ghcr.io/yeo-ibrahima/api-fil-rouge:1.1`** (digest `sha256:ca297e463f2a…`), visible sur https://github.com/users/YEO-IBRAHIMA/packages/container/package/api-fil-rouge.
Une image GHCR est **privée par défaut**. Nous l'avons rendue **publique** : n'importe qui peut la récupérer avec `docker pull ghcr.io/yeo-ibrahima/api-fil-rouge:1.1`, sans authentification, comme l'a montré le test après `docker logout`.

**Q2. Pourquoi étiqueter avec un numéro de version plutôt que `latest` ?**
Un numéro de version désigne **une image précise et figée**. `latest` n'est qu'une étiquette par défaut, qui pointe vers la dernière image poussée et **change à chaque publication**. Avec des versions explicites :
- on sait exactement quelle version tourne en production ;
- on déploie la même version partout (développement, test, production) ;
- on peut **revenir en arrière** en cas de bug (relancer `1.0` si `1.1` pose problème) ;
- on peut faire tourner deux versions en parallèle.

Avec `latest`, deux serveurs lancés à des moments différents peuvent exécuter des versions différentes sans qu'on s'en aperçoive.

**Q3. Espace libéré par `docker image prune` ? Pourquoi nettoyer aussi les registres dans le cloud ?**
`docker image prune -a -f` a libéré **154,3 Mo** : les images sont passées de 336,6 Mo à 0 o. Le total des images (336,6 Mo) est inférieur à la somme des tailles affichées image par image, parce que plusieurs images **partagent des couches** (par exemple `api:1.0` et `api:1.1`). Le cache de construction (110,3 Mo) n'est pas concerné par cette commande ; `docker builder prune` le supprimerait.
Dans le cloud, il faut aussi nettoyer les **registres** parce que :
- le **stockage est facturé** : chaque version poussée s'accumule et augmente la facture (paiement à l'usage) ;
- les vieilles images contiennent des dépendances **qui ne reçoivent plus de correctifs de sécurité**, et quelqu'un pourrait encore les déployer par erreur ;
- un registre encombré est plus difficile à gérer. On définit donc une **politique de rétention**, par exemple ne garder que les N dernières versions.

---

## Bilan

| Partie | Réalisé |
|---|---|
| 0 | Docker 29.7.2 installé dans la VM, utilisateur ajouté au groupe `docker` |
| 1 | Conteneurs lancés et inspectés ; isolation par processus, caractère éphémère et volumes démontrés |
| 2 | VM et conteneurs comparés : environ ×100 plus léger, ×40 plus rapide à démarrer |
| 3 | Image `api` construite à partir d'un Dockerfile ; cache des couches (39,4 s → 7,2 s) |
| 4 | Image publiée sur GHCR, rendue publique et vérifiée ; nettoyage effectué |

**Image publiée :** https://github.com/users/YEO-IBRAHIMA/packages/container/package/api-fil-rouge
