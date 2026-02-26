# Piscine Ansible — Compte rendu

**VPS Azure** · `4.233.149.62` · Ubuntu 24.04 · 2 vCPU · 7939 MB RAM

---

## Exercice 1 — Le serveur qui se présente

### Contexte

Connexion au VPS via clé SSH (Azure impose une clé `.pem` au lieu d'un mot de passe). Le fichier `hosts.ini` est adapté pour Azure :

```ini
[monserveur]
vps ansible_host=4.233.149.62 ansible_port=22 ansible_user=bastien ansible_become=true ansible_become_method=sudo ansible_ssh_private_key_file=~/vm-perso_key.pem
```

### Test de connexion

```bash
ansible all -i hosts.ini -m ping
```

```
vps | SUCCESS => { "ping": "pong" }
```

### Filtres setup

```bash
ansible all -i hosts.ini -m setup -a "filter=ansible_default_ipv4"
```

```json
"ansible_default_ipv4": {
    "address": "172.16.0.4",
    "interface": "eth0",
    "gateway": "172.16.0.1"
}
```

```bash
ansible all -i hosts.ini -m setup -a "filter=ansible_memtotal_mb"
```

```json
"ansible_memtotal_mb": 7939
```

### Playbook audit.yml

```yaml
- name: Audit système du serveur
  hosts: monserveur
  gather_facts: true
  tasks:
    - name: Afficher le nom de l'OS
      debug:
        msg: "OS : {{ ansible_distribution }}"
    - name: Afficher la version de l'OS
      debug:
        msg: "Version : {{ ansible_distribution_version }}"
    - name: Afficher le nombre de CPU
      debug:
        msg: "CPUs : {{ ansible_processor_vcpus }}"
    - name: Afficher la RAM totale
      debug:
        msg: "RAM totale (MB) : {{ ansible_memtotal_mb }}"
```

### Résultat

```
OS : Ubuntu
Version : 24.04
CPUs : 2
RAM totale (MB) : 7939

PLAY RECAP → ok=5  changed=0
```

---

## Exercice 2 — Prépare le terrain

### Playbook setup.yml

```yaml
- name: Configuration initiale du serveur
  hosts: monserveur
  become: true
  gather_facts: false
  tasks:
    - name: Mettre à jour le cache APT
      apt:
        update_cache: yes
    - name: Installer les paquets essentiels
      apt:
        name: [git, curl, vim, htop, ufw]
        state: present
    - name: Activer le firewall UFW
      ufw:
        state: enabled
    - name: Autoriser SSH (port 22)
      ufw:
        rule: allow
        port: "22"
    - name: Autoriser le port 3000
      ufw:
        rule: allow
        port: "3000"
    - name: Créer le dossier /opt/apps
      file:
        path: /opt/apps
        state: directory
        owner: root
        mode: "0755"
    - name: Créer le fichier MOTD
      copy:
        dest: /etc/motd
        content: "Serveur configuré par Ansible\n"
```

### 1er lancement

```
PLAY RECAP → ok=7  changed=6
```

### 2ème lancement (test d'idempotence)

```
PLAY RECAP → ok=7  changed=1
```

> Seul le cache APT est marqué `changed` à chaque fois (comportement normal). Toutes les autres tâches sont `ok` : le playbook est **idempotent**.

### Vérifications ad-hoc

```bash
ansible all -i hosts.ini -m command -a "git --version"
# → git version 2.43.0

ansible all -i hosts.ini -m command -a "cat /etc/motd"
# → Serveur configuré par Ansible
```

---

## Exercice 3 — La config qui s'adapte

### Fichier vars.yml

```yaml
environnement: production
app_name: todoapp
app_port: 3000
admin_email: bastien.fournier@my-digital-school.org
```

### Template config.j2

```
# ====================================
# Configuration {{ app_name }}
# Généré automatiquement par Ansible
# NE PAS MODIFIER MANUELLEMENT
# ====================================

ENVIRONNEMENT={{ environnement }}
APP_NAME={{ app_name }}
APP_PORT={{ app_port }}
ADMIN_EMAIL={{ admin_email }}

# Infos serveur (collectées automatiquement)
SERVER_IP={{ ansible_default_ipv4.address }}
SERVER_OS={{ ansible_distribution }} {{ ansible_distribution_version }}
DEPLOYED_AT={{ ansible_date_time.iso8601 }}
```

### Playbook config.yml

```yaml
- name: Déployer la configuration dynamique
  hosts: monserveur
  become: true
  gather_facts: true
  vars_files:
    - vars.yml
  tasks:
    - name: Déployer le fichier de config depuis le template
      template:
        src: config.j2
        dest: /opt/apps/config.env
        mode: "0644"
    - name: Lire le fichier généré
      command: cat /opt/apps/config.env
      register: config_file
    - name: Afficher le contenu
      debug:
        msg: "{{ config_file.stdout }}"
```

### Résultat sur le serveur

```
ENVIRONNEMENT=production
APP_NAME=todoapp
APP_PORT=3000
ADMIN_EMAIL=bastien.fournier@my-digital-school.org

SERVER_IP=172.16.0.4
SERVER_OS=Ubuntu 24.04
DEPLOYED_AT=2026-02-25T14:18:34Z
```

### Challenge — passage en staging

Modification de `vars.yml` : `environnement: staging` et `app_port: 4000`, puis relance du playbook. Le fichier sur le serveur est automatiquement mis à jour. Ansible détecte le changement de contenu et marque la tâche `changed`.

---

## Exercice 4 — Déploiement de l'application

### Contexte

Déploiement automatisé d'une application Next.js + Prisma avec MongoDB Atlas comme base de données, via un rôle Ansible structuré.

### Prérequis avant de lancer

**MongoDB Atlas** — créer un cluster gratuit sur [mongodb.com/atlas](https://www.mongodb.com/atlas), puis :
- Créer un utilisateur dans **Database Access**
- Autoriser l'IP du VPS dans **Network Access** (`4.233.149.62`)
- Récupérer la connection string et ajouter le nom de la base : `…mongodb.net/todoapp?retryWrites=true&w=majority`

**Azure** — ouvrir le port 3000 dans le portail : VM → Mise en réseau → Règles de port entrant → port `3000`, protocole `TCP`, action `Autoriser`.

### Structure du rôle

```
ansible/
├── hosts.ini
├── deploy.yml
└── roles/
    └── deploy/
        ├── tasks/main.yml       # Installation Node, clone Git, npm, Prisma, build, PM2
        ├── handlers/main.yml    # Reload PM2
        ├── templates/env.j2     # Génère le .env avec la DATABASE_URL Atlas
        └── vars/main.yml        # Repo, port, branche, connection string
```

### Ce que fait le playbook

| Étape | Action |
|-------|--------|
| 1 | Installation Node.js 20 + PM2 |
| 2 | Clone du dépôt Git (`master`) |
| 3 | Génération du `.env` via template Jinja2 |
| 4 | `npm ci` |
| 5 | `prisma generate` + `prisma db push` |
| 6 | `npm run build` |
| 7 | Démarrage avec PM2 |
| 8 | Vérification `http://localhost:3000` → 200 |

### Lancement

```bash
ansible-playbook -i hosts.ini deploy.yml
```

### Vérification

```bash
ssh -i ~/vm-perso_key.pem bastien@4.233.149.62 'pm2 status'
# → nextjs-todo-app  online

curl http://4.233.149.62:3000/api/tasks
# → []
```

### Problèmes rencontrés

| Problème | Cause | Solution |
|----------|-------|----------|
| `Prisma needs replica set` | MongoDB local sans replica set | Migration vers MongoDB Atlas |
| `empty database name` | Connection string sans nom de base | Ajouter `/todoapp` avant le `?` |
| `authentication failed` | Mauvais mot de passe Atlas | Régénérer le mot de passe dans Database Access |
| `pathspec 'main' did not match` | Branche nommée `master` | `app_branch: "master"` dans vars |
| `EADDRINUSE: port 3000` | PM2 root tournait en parallèle | `sudo pm2 delete all && sudo pm2 kill` |
| Site inaccessible depuis le navigateur | Port 3000 bloqué par Azure NSG | Règle de port entrant sur Azure |
