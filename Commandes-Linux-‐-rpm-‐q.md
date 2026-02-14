La commande **rpm -q** est utilisée pour interroger la base de données RPM afin d'obtenir des informations sur les paquets installés.
3. Combinaisons utiles (sous-commandes)
La véritable puissance de rpm -q vient de l'ajout d'options (ou de "query tags") :

rpm -qa : Liste tous les paquets installés sur le système.

rpm -qi nom_du_paquet : Affiche des informations détaillées (description, date d'installation, etc.).

rpm -ql nom_du_paquet : Liste tous les fichiers appartenant à ce paquet.

rpm -qc nom_du_paquet : Liste uniquement les fichiers de configuration du paquet.

rpm -qd nom_du_paquet : Liste uniquement les fichiers de documentation.

rpm -qf /chemin/vers/fichier : Permet de savoir à quel paquet appartient un fichier précis.

Exemple : rpm -qf /etc/passwd retournera setup-... (le paquet qui fournit ce fichier).