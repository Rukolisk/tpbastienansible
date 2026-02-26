# Exercice 4 — Déploiement automatisé avec Ansible

## Objectif

Déployer une application Next.js (Todo App) sur un VPS Azure en utilisant Ansible, avec MongoDB Atlas comme base de données.

---

## Stack technique

- **Application** : Next.js 14 + Prisma
- **Base de données** : MongoDB Atlas (cloud)
- **Déploiement** : Ansible
- **Process manager** : PM2
- **Serveur** : VPS Azure (Ubuntu 24.04)

---

## Prérequis avant de lancer le playbook

### 1. MongoDB Atlas

- Créer un cluster gratuit sur [mongodb.com/atlas](https://www.mongodb.com/atlas)
- Créer un utilisateur DB : **Database Access** → Add New User
- **Autoriser l'IP du VPS** : Network Access → Add IP Address → entrer l'IP du VPS (`4.233.149.62`)
- Récupérer la connection string : **Connect** → **Drivers** et remplacer `<password>` et ajouter le nom de la base :

```
mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/todoapp?retryWrites=true&w=majority
```

### 2. Fichier `.env` dans le repo

Le repo doit contenir un `.env.example` (jamais le vrai `.env` — il est dans le `.gitignore`). Ansible génère le `.env` automatiquement sur le VPS via le template `env.j2`.

### 3. Ouvrir le port 3000 sur Azure

Dans le portail Azure :  
**VM** → **Mise en réseau** → **Règles de port entrant** → **Ajouter une règle** :

| Champ | Valeur |
|-------|--------|
| Source | Any |
| Port destination | 3000 |
| Protocole | TCP |
| Action | Autoriser |
| Priorité | 1000 |
| Nom | allow-3000 |

### 4. Clé SSH

La clé privée `~/vm-perso_key.pem` doit être présente sur la machine qui lance Ansible :

```bash
chmod 400 ~/vm-perso_key.pem
```

---

## Structure du projet Ansible

```
ansible/
├── hosts.ini                        # Inventaire : IP + user + clé SSH
├── deploy.yml                       # Playbook principal
└── roles/
    └── deploy/
        ├── tasks/main.yml           # Toutes les tâches
        ├── handlers/main.yml        # Handlers (reload PM2)
        ├── templates/env.j2         # Template .env généré sur le VPS
        └── vars/main.yml           # Variables (repo, port, DATABASE_URL...)
```

---

## Configuration

Avant de lancer, vérifier `roles/deploy/vars/main.yml` :

```yaml
app_repo: "https://github.com/Rukolisk/tpansible.git"
app_branch: "master"
app_dir: "/home/bastien/tpansible"
pm2_app_name: "nextjs-todo-app"
app_port: 3000
node_major_version: "20"
database_url: "mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/todoapp?retryWrites=true&w=majority"
```

---

## Lancer le déploiement

```bash
# Test de connexion
ansible -i hosts.ini monserveur -m ping

# Déploiement complet
ansible-playbook -i hosts.ini deploy.yml
```

---

## Ce que fait le playbook (dans l'ordre)

| Étape | Action |
|-------|--------|
| 1 | Installation Node.js 20 et PM2 |
| 2 | Clone du dépôt Git |
| 3 | Génération du `.env` avec la DATABASE_URL Atlas |
| 4 | `npm ci` — installation des dépendances |
| 5 | `prisma generate` + `prisma db push` |
| 6 | `npm run build` — build production |
| 7 | Démarrage de l'app avec PM2 |
| 8 | Vérification que `http://localhost:3000` répond 200 |

---

## Vérifier que ça tourne

```bash
# Statut PM2
ssh -i ~/vm-perso_key.pem bastien@4.233.149.62 'pm2 status'

# Logs
ssh -i ~/vm-perso_key.pem bastien@4.233.149.62 'pm2 logs nextjs-todo-app'

# Accès navigateur
http://4.233.149.62:3000
```

---

## Problèmes rencontrés

| Problème | Cause | Solution |
|----------|-------|----------|
| `Prisma needs replica set` | MongoDB local sans replica set | Migration vers MongoDB Atlas |
| `empty database name` | Connection string sans nom de base | Ajouter `/todoapp` avant le `?` |
| `authentication failed` | Mauvais mot de passe Atlas | Régénérer le mot de passe dans Database Access |
| `pathspec 'main' did not match` | Branche nommée `master` et non `main` | Changer `app_branch: "master"` dans vars |
| `EADDRINUSE: port 3000` | PM2 root tournait en parallèle | `sudo pm2 delete all && sudo pm2 kill` |
| Site inaccessible depuis le navigateur | Port 3000 bloqué par Azure NSG | Ajouter une règle de port entrant sur Azure |
