# Mots clés:

[Ansible Kill](https://github.com/saidscala/wiki/wiki/Ansible-Admin-Kill-ChangePWD)

Structure Playbook, Play, Task, ansible-doc, Loop (boucle), When (condition), Role, ansible-galaxy, Tags, Variables, ansible-vault 

### Play : 

Un playbook est un fichier YAML qui définit une ou plusieurs pièces (plays), chacune associant des hôtes à des tâches à exécuter. Il constitue l'unité de base de l'automatisation des configurations.

### Task : 

Une tâche est une action atomique exécutée par Ansible, comme installer un paquet ou copier un fichier. Elle représente l'unité de travail la plus élémentaire dans un playbook.

### ansible-doc : 

Cette commande en ligne affiche la documentation détaillée des modules Ansible installés. Elle permet de consulter rapidement les paramètres, exemples et exigences de chaque module.

### Role : 

Un rôle est une structure standardisée de répertoires et fichiers qui encapsule des tâches, variables et templates pour une fonction spécifique. Il facilite la réutilisation et le partage de configurations complexes.

### ansible-galaxy : 

C'est l'outil de gestion des rôles, permettant de télécharger, créer et partager des rôles depuis le dépôt communautaire Ansible Galaxy. Il agit comme un gestionnaire de packages pour l'automatisation.

### Tags : 

Les tags sont des attributs associés aux tâches ou plays pour en contrôler sélectivement l'exécution. Ils permettent de n'exécuter qu'une partie spécifique d'un playbook lors d'un run.

### Variables : 

Les variables sont des valeurs nommées qui paramètrent les playbooks et rôles, rendant l'automatisation dynamique et adaptable. Elles peuvent être définies à plusieurs endroits selon une hiérarchie de précédence claire.

### ansible-vault : 

Cet utilitaire permet de chiffrer des fichiers ou des chaînes de caractères sensibles (comme des mots de passe) dans les projets Ansible. Il assure que les secrets peuvent être versionnés en toute sécurité tout en restant protégés.

# Structure de Yaml Ansible:

<img width="945" height="531" alt="image" src="https://github.com/user-attachments/assets/e9f874b6-328e-4d16-8333-b407e83b6e47" />

# Résumé

┌─────────────────────────────────────────────────────────────────┐
│                    ARCHITECTURE ANSIBLE                         │
│                                                                 │
│  📦 ansible-galaxy                🛡️ ansible-vault              │
│  (Gestionnaire de rôles)          (Chiffrement des secrets)     │
│         │                                    │                  │
│         ▼                                    │                  │
│  ┌─────────────┐        📚 ansible-doc       │                  │
│  │    RÔLE     │◄─────── (Documentation)     │                  │
│  │             │                             │                  │
│  │  ┌─────────┐│     Structure standardisée  │                  │
│  │  │ tasks/  ││     ┌────────────────────┐ │                  │
│  │  │ handlers/││     │ web_server_role    │ │                  │
│  │  │ templates/││     │ ├── tasks/        │ │                  │
│  │  │ vars/    ││     │ ├── handlers/      │ │                  │
│  │  │ defaults/││     │ ├── templates/     │ │                  │
│  │  │ meta/    ││     │ ├── vars/          │ │                  │
│  │  └─────────┘│     │ └── defaults/       │ │                  │
│  └─────────────┘     └────────────────────┘ │                  │
│         │                                    │                  │
│    Inclus dans                               │                  │
│         │                                    │                  │
│         ▼                                    │                  │
│  ┌────────────────────────────────────┐      │                  │
│  │           PLAYBOOK                  │      │                  │
│  │  ┌────────────────────────────────┐ │      │                  │
│  │  │           PLAY 1                │ │      │                  │
│  │  │  hosts: webservers              │ │      │                  │
│  │  │  variables:                      │ │      │                  │
│  │  │    - http_port: 80              │ │◄─────┘                  │
│  │  │    - server_name: "example.com" │ │                         │
│  │  │                                  │ │      Variables         │
│  │  │  TÂCHES:                         │ │      (Données)         │
│  │  │    ┌──────────────────────────┐ │ │                         │
│  │  │    │ TASK 1                   │ │ │      🏷️ Tags           │
│  │  │    │ name: Install Apache     │ │ │      - apache          │
│  │  │    │ module: apt               │ │ │      - config          │
│  │  │    │ tags: [apache, install]   │ │ │      - security        │
│  │  │    └──────────────────────────┘ │ │                         │
│  │  │         │                        │ │                         │
│  │  │    ┌──────────────────────────┐ │ │                         │
│  │  │    │ TASK 2                   │ │ │                         │
│  │  │    │ name: Copy config        │ │ │                         │
│  │  │    │ module: template          │ │ │                         │
│  │  │    │ tags: [apache, config]    │ │ │                         │
│  │  │    └──────────────────────────┘ │ │                         │
│  │  │         │                        │ │                         │
│  │  │    └── ...                     │ │                         │
│  │  └────────────────────────────────┘ │                         │
│  │                                      │                         │
│  │  ┌────────────────────────────────┐ │                         │
│  │  │           PLAY 2                │ │                         │
│  │  │  hosts: databases               │ │                         │
│  │  │  ...                             │ │                         │
│  │  └────────────────────────────────┘ │                         │
│  └────────────────────────────────────┘                           │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘

Relations clés à retenir :
Playbook 📋 = Conteneur de Plays

Play 🎭 = Associe hôtes + tâches

Task ✅ = Action unitaire (module + paramètres)

Role 📦 = Package réutilisable de tasks + vars + handlers + templates

Variables 🔢 = Données paramétrables

Tags 🏷️ = Filtres d'exécution

ansible-galaxy 🌌 = Téléchargeur/partageur de rôles

ansible-vault 🔐 = Gardien des secrets

ansible-doc 📚 = Manuel des modules


