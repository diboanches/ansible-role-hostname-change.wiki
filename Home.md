Role to change server hostname. Tested on Centos 7. Don't know about Debian or whatever

Inventory host file should be like: 

hosts:

[test1]
host1

[test2]
host2

Playbook file should be like: 

- hosts: test1
  role: 
    - ansible-role-hostname-change

- hosts: test2
  role: 
    - ansible-role-hostname-change

ansible-playbook -i hosts playbook.file.name 

TADAAAM! Name has been changed.
