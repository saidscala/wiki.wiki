Utiliser Ansible pour créer des ressources cloud, c'est forcer son utilisation. Bien qu'il ait des modules pour le faire (en appelant les APIs des cloud providers), cette approche présente plusieurs défauts majeurs comparée à Terraform  :

Absence de gestion d'état : Ansible ne sait pas ce qu'il a déjà créé. Si vous exécutez deux fois le même playbook pour créer une machine, il essaiera de la créer deux fois, ce qui entraînera des erreurs ou des doublons. Terraform, lui, sait que la machine existe déjà et ne fera rien.

Difficulté à détruire : Si vous supprimez une ligne décrivant une machine dans un playbook Ansible, Ansible ne va pas supprimer la machine. Avec Terraform, si vous retirez une ressource du code, il la détruira automatiquement lors de la prochaine exécution (apply), car l'état désiré ne la contient plus .

Manque de vision d'ensemble : Terraform calcule un plan d'exécution (terraform plan) qui montre exactement ce qui va être créé, modifié ou détruit avant d'appliquer les changements. Ansible n'a pas cette capacité de planification au niveau de l'infrastructure.