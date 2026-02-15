<html>
<body>
<!--StartFragment--><p class="ds-markdown-paragraph" style="margin-top: 0px !important; margin-right: 0px; margin-bottom: 16px; margin-left: 0px; color: rgb(15, 17, 21); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span>Voici la liste des modules les plus couramment utilisés pour l'administration de systèmes Linux avec Ansible, traduite et adaptée en français.</span></p><p class="ds-markdown-paragraph" style="margin: 16px 0px; color: rgb(15, 17, 21); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span>Ces modules couvrent la grande majorité des tâches courantes : gestion de paquets, de fichiers, de services, et configuration système.</span></p><div class="ds-scroll-area _1210dd7 c03cafe9" style="z-index: 0; --ds-scroll-area-gutters-disappear-delay: 1s; position: relative; overflow-x: auto; scrollbar-width: none; color: rgb(15, 17, 21); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="ds-scroll-area__gutters" style="--scrollbar-bg: #e5e5e5; --scrollbar-hover: #d4d4d4; pointer-events: none; z-index: 1000; display: block; transition: opacity 0.1s ease-out 1s; opacity: 1 !important; position: sticky; top: 0px; left: 0px; right: 0px; height: 0px; --container-height: 1546px;"><div class="ds-scroll-area__horizontal-gutter" style="position: absolute; padding: 2px 0px; left: 0px; right: 0px; display: block; top: 1532px; height: 10px;"></div><div class="ds-scroll-area__vertical-gutter" style="position: absolute; padding: 0px 2px; right: 0px; top: 8px; bottom: -1538px; width: 10px;"></div></div>
Catégorie | Nom du module | Description en français
-- | -- | --
📦 Gestion de paquets | package | Module générique pour gérer les paquets (utilise yum, apt, dnf automatiquement selon l'OS).
  | yum / dnf | Gestionnaire de paquets pour les distributions Red Hat / CentOS / Fedora.
  | apt | Gestionnaire de paquets pour les distributions Debian / Ubuntu.
  | pip | Gère l'installation de bibliothèques et dépendances Python.
📄 Fichiers & Templates | copy | Copie un fichier depuis la machine de contrôle vers les hôtes distants (avec gestion des permissions).
  | file | Gère les attributs des fichiers et dossiers (création, suppression, modification des droits, liens symboliques).
  | lineinfile | Assure qu'une ligne spécifique est présente, absente ou modifiée dans un fichier (idéal pour les fichiers de config).
  | template | Déploie des fichiers basés sur des modèles Jinja2 (permet d'injecter des variables dans les fichiers de config).
  | fetch | Récupère un fichier depuis un hôte distant vers la machine de contrôle (l'inverse de copy).
  | unarchive | Extrait une archive (.tar.gz, .zip) sur l'hôte distant, avec option de copie préalable.
⚙️ Gestion des services | service | Contrôle les services (démarrage, arrêt, redémarrage, activation au boot).
  | systemd | Version spécialisée pour gérer les services des systèmes utilisant systemd.
💻 Exécution de commandes | command | Exécute une commande simple sur l'hôte distant (module par défaut). Ne supporte pas les pipes (\|) ou redirections.
  | shell | Exécute une commande via un shell sur l'hôte distant. Support complet des pipes, redirections, variables d'env.
  | script | Transfère et exécute un script local sur l'hôte distant.
🔧 Configuration système | user / group | Gère les comptes utilisateurs et les groupes sur les machines distantes.
  | cron | Gère les tâches planifiées (cron jobs).
  | firewalld | Gère les règles du pare-feu firewalld.
  | hostname | Définit le nom d'hôte de la machine distante.
  | git | Déploie du code depuis un dépôt Git.

</div><!--EndFragment-->

**dnf :** pour installer des packages
**service :** démarrer arrêter activer un service
**debug :** pour écrire un texte
**ping :** tester la connectivité

pour voir l'aide relatif à un module : ansible-doc "nom-du-module"

pour aller directement à la partie des exemple d'un module: 

ansible-doc -s "nom-du-module" ou ansible-doc --snippet "nom-du-module"

ou

**ansible-doc stat |grep -A 15 "EXAMPLES"**



</body>
</html>
