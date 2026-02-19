**ansible "host address" -m "module" **

exemple:
 
  ansible localhost -m ping

**ansible-playbook myplaybook.yaml**

**ansible-inventory --list**

pour utiliser ansible avec mot de passe:

ansible localhost -m ping -u user -k # le -k --ask-pass c'est pour demander le mot de passe 

**-C** : cette option est utilisée pour dry run

exemple:  **ansible-playbook -i "192.168.30.189,"  create-dir-file.yaml -C**

adhoc commands:

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/444bdc18-a527-435d-b9bc-0da9c5353151" />

ansible all -m shell -a "systemctl status httpd"

ansible all -m shell -a "rpm -qa |grep httpd"




