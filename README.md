# 🚀 Projet Démo CI/CD — Gestion de Tâches

Application web Node.js simple avec pipeline CI/CD complet.
Conçu pour apprendre DevOps de zéro.

---

## 📁 Structure du projet

```
cicd-projet/
│
├── src/
│   └── app.js              ← Code de l'application (API Node.js)
│
├── test/
│   └── app.test.js         ← Tests automatiques (Jest)
│
├── ansible/
│   ├── inventaire.ini      ← Liste des serveurs cibles
│   └── deploy.yml          ← Instructions de déploiement
│
├── Dockerfile              ← Recette pour créer l'image Docker
├── docker-compose.yml      ← Configuration de lancement sur le serveur
├── Jenkinsfile             ← Pipeline CI/CD complet
├── package.json            ← Dépendances Node.js
└── README.md               ← Ce fichier
```

---

## 🛠️ Outils utilisés

| Outil          | Rôle                                              |
|----------------|---------------------------------------------------|
| Git + GitLab   | Versionner le code et déclencher le pipeline      |
| Jenkins        | Automatiser les étapes (tests → build → deploy)   |
| Jest           | Exécuter les tests automatiques                   |
| Docker         | Empaqueter l'application dans un conteneur        |
| docker-compose | Orchestrer les conteneurs sur le serveur          |
| Nexus          | Stocker les images Docker (registre privé)        |
| Ansible        | Déployer automatiquement sur le serveur physique  |

---

## ⚡ Flux CI/CD complet

```
Tu fais : git push origin main
          │
          ▼
    [GitLab] reçoit le code
    → envoie un signal (webhook) à Jenkins
          │
          ▼
    [Jenkins] lance le pipeline Jenkinsfile :
          │
          ├─ 1. Checkout     → récupère le code
          ├─ 2. npm install  → installe les dépendances
          ├─ 3. npm test     → lance les 5 tests Jest
          │      └─ Si un test échoue → STOP, pas de déploiement !
          ├─ 4. docker build → crée l'image Docker
          ├─ 5. docker push  → envoie l'image dans Nexus
          └─ 6. ansible-playbook deploy.yml
                    │
                    ▼
             [Serveur physique]
             docker pull (depuis Nexus)
             docker-compose down (arrêt ancienne version)
             docker-compose up -d (démarrage nouvelle version)
             ✅ Application disponible sur http://IP:3000
```

---

## 🏁 Comment démarrer

### Prérequis sur ta machine
```bash
git --version        # Git installé
node --version       # Node.js v18+
docker --version     # Docker installé
```

### 1. Cloner et tester localement
```bash
git clone https://gitlab.com/tonuser/cicd-projet.git
cd cicd-projet
npm install
npm test             # Lance les 5 tests automatiques
node src/app.js      # Démarre l'appli sur http://localhost:3000
```

### 2. Tester l'API
```bash
# Lister les tâches
curl http://localhost:3000/taches

# Créer une tâche
curl -X POST http://localhost:3000/taches \
  -H "Content-Type: application/json" \
  -d '{"titre": "Ma nouvelle tâche"}'

# Supprimer une tâche (remplace 1 par l'id voulu)
curl -X DELETE http://localhost:3000/taches/1
```

### 3. Construire et lancer avec Docker
```bash
# Construire l'image
docker build -t gestion-taches:1.0.0 .

# Lancer le conteneur
docker run -p 3000:3000 gestion-taches:1.0.0

# → Accessible sur http://localhost:3000
```

### 4. Configurer Jenkins
1. Installe Jenkins sur ton serveur
2. Crée un "Nouveau projet" → type "Pipeline"
3. Dans "SCM", pointe vers ton dépôt GitLab
4. Active le webhook GitLab dans "Déclencheurs de build"
5. Ajoute les credentials Nexus (ID: `nexus-credentials`)
6. C'est tout ! Le prochain `git push` déclenche tout automatiquement.

---

## 🔌 Configuration Nexus

Dans Nexus, crée un dépôt Docker hébergé :
- Nom : `docker-hosted`
- Port HTTP : `8083`
- Activer "Allow anonymous docker pull" pour les tests

---

## 📬 Tester le déploiement Ansible manuellement

```bash
# Vérifier la connexion SSH au serveur
ansible -i ansible/inventaire.ini serveurs_prod -m ping

# Lancer le déploiement
ansible-playbook -i ansible/inventaire.ini ansible/deploy.yml \
  --extra-vars "image_tag=1"
```

---

## 🆘 Dépannage courant

| Problème | Solution |
|----------|----------|
| `npm test` échoue | Vérifie que `npm install` a été fait |
| `docker build` échoue | Vérifie que Docker est démarré |
| Ansible ne se connecte pas | Vérifie la clé SSH et l'IP dans `inventaire.ini` |
| Jenkins ne se déclenche pas | Vérifie le webhook dans GitLab (Settings → Webhooks) |
# ci-cd
