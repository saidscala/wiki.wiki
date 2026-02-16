pour voir l'aide relatif à un module : ansible-doc "nom-du-module"

pour aller directement à la partie des exemple d'un module: 

ansible-doc -s "nom-du-module" ou ansible-doc --snippet "nom-du-module"

ou

**ansible-doc stat |grep -A 15 "EXAMPLES"**

Module	Catégorie	Description	Utilité principale
package	Gestion des paquets	Module générique pour la gestion des paquets	Installer, mettre à jour ou supprimer des logiciels (fonctionne avec apt, **yum, dnf,** etc.)
**apt	**Gestion des paquets	Gestionnaire de paquets pour Debian/Ubuntu	Installer des .deb, gérer les dépôts APT
**yum / dnf**	Gestion des paquets	Gestionnaires pour RHEL/CentOS/Fedora	Installer des .rpm, gérer les dépôts
**pip**	Gestion des paquets	Installation de packages Python	Gérer les dépendances Python
**file	**Gestion des fichiers	Gère les attributs des fichiers/dossiers	Créer des dossiers, modifier permissions, créer des liens
**copy	**Gestion des fichiers	Copie des fichiers locaux vers les serveurs	Déployer des fichiers de configuration statiques
**template	**Gestion des fichiers	Copie des fichiers avec variables Jinja2	Générer des fichiers de configuration dynamiques
**lineinfile	**Gestion des fichiers	Modifie une ligne spécifique dans un fichier	Ajouter/remplacer une configuration précise
**fetch	**Gestion des fichiers	Récupère des fichiers distants	Sauvegarder des logs ou fichiers de conf
**unarchive	**Gestion des fichiers	Décompresse des archives	Installer des logiciels à partir de tarballs
**service / systemd**	Services système	Contrôle des services	Démarrer/arrêter/redémarrer des services
**user	**Services système	Gestion des utilisateurs	Créer des comptes, modifier mots de passe
**group	**Services système	Gestion des groupes	Ajouter/supprimer des groupes
**hostname	**Services système	Modification du nom d'hôte	Configurer le hostname des serveurs
**cron	**Services système	Gestion des tâches planifiées	Automatiser des scripts avec crontab
**command	**Exécution	Exécute des commandes simples	Lancer des commandes sans shell
**shell	**Exécution	Exécute des commandes via un shell	Utiliser pipes, redirections, variables d'env
**script	**Exécution	Transfère et exécute un script local	Lancer des scripts shell complexes
**setup	**Informations	Récupère les facts système	Obtenir infos OS, IP, RAM, etc.
**ping	**Informations	Teste la connexion SSH	Vérifier que les serveurs sont accessibles
**authorized_key	**Sécurité/réseau	Gère les clés SSH autorisées	Ajouter des clés publiques pour connexion SSH
**firewalld	**Sécurité/réseau	Gère le pare-feu firewalld	Ouvrir/fermer des ports, zones
**iptables**	Sécurité/réseau	Gère les règles iptables	Configurer le filtrage réseau
**uri	**Sécurité/réseau	Interagit avec des URLs/API	Tester des services web, appels API
**git	**Développement	Clone/gère des dépôts Git	Déployer du code depuis Git
**get_url	**Réseau	Télécharge des fichiers depuis HTTP/FTP	Récupérer des binaires ou scripts
**mount	**Stockage	Gère les points de montage	Monter des partitions ou disques
**sysctl	**Configuration système	Configure les paramètres kernel	Optimiser les performances système
**selinux	**Sécurité	Gère les contextes SELinux	Configurer les permissions avancées
**fail	**Utilitaires	Force l'échec d'un playbook	Arrêter l'exécution si condition non remplie
**debug	**Utilitaires	Affiche des messages/variables	Déboguer des playbooks
**wait_for	**Utilitaires	Attend qu'une condition soit remplie	Attendre qu'un port soit ouvert



**dnf :** pour installer des packages

**service :** démarrer arrêter activer un service

**debug :** pour écrire un texte

**ping :** tester la connectivité

**blockinfile :** Ajouter plusieurs lignes de texte dans un fichier


