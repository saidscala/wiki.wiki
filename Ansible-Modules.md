pour voir l'aide relatif à un module : ansible-doc "nom-du-module"

pour aller directement à la partie des exemple d'un module: 

ansible-doc -s "nom-du-module" ou ansible-doc --snippet "nom-du-module"

ou

**ansible-doc stat |grep -A 15 "EXAMPLES"**

**Les 15 modules que vous utiliserez 90% du temps :**

**Rang | Module | Cas d'usage typique**

-- | -- | --

1 | apt/yum | "Installons nginx, git, curl..."

2 | copy | "Copions ce fichier de conf"

3 | template | "Déployons config avec variables"

4 | systemd | "Démarrons et activons le service"

5 | file | "Créons /var/www et donnons droits"

6 | lineinfile | "Ajoutons cette ligne dans /etc/hosts"

7 | user | "Créons l'user deploy"

8 | authorized_key | "Autorisons sa clé SSH"

9 | command | "Lançons cette commande simple"

10 | get_url | "Téléchargeons ce binaire"

11 | git | "Clonons le dépôt"

12 | unarchive | "Décompressons l'archive"

13 | cron | "Planifions le backup"

14 | setup | "Récupérons les infos système"

15 | debug | "Vérifions la valeur de cette variable"


**dnf :** pour installer des packages

**service :** démarrer arrêter activer un service

**debug :** pour écrire un texte

**ping :** tester la connectivité

**blockinfile :** Ajouter plusieurs lignes de texte dans un fichier


