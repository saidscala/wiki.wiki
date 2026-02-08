**# Firewalld**

man firewalld.richlanguage | less -p "EXAMPLES" #pour voir les exemples de comande rich rule de firewall-cmd

[root@localhost ~]# firewall-cmd --add-rich-rule="rule family="ipv4" source address="192.168.2.14/24" service name="ssh"  accept" --permanent

[root@localhost ~]# firewall-cmd --reload
