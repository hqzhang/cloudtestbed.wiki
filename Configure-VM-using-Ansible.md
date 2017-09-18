1. install ansible
sudo apt-add-repository -y ppa:ansible/ansible;
sudo apt-get update;
sudo apt-get install -y ansible;

2. create inventory file
```
cat <<EOF > /etc/ansible/hosts
[web]
192.168.56.102
EOF
```
3. genkey and copy key
ssh-copy-id -i ~/.ssh/id_rsa.pub hongqi@192.168.56.102

4. check hosts working
ansible web -m ping

5. use command line install sth
sudo ansible web -s -m shell -a 'apt-get install nginx'

6. create ansible-playbook
```
cat <<EOF > nginx.yml
  ---
- hosts: local
  tasks:
   - name: Install Nginx
     apt: pkg=nginx state=installed update_cache=true
EOF
```
7. For multiple tier
```
cat <<EOF > nginx.yml
---
- hosts: weblocal
  sudo: yes
  roles:
    - role: ngnix
EOF
cat <<EOF > roles/ngnix/tasks/main.yml
---
- name: Installs nginx web server
  apt: pkg=nginx state=installed update_cache=true
  notify:
    - start nginx
---
cat <<EOF > roles/ngnix/handlers/main.yml
- name: start nginx
      service: name=nginx state=started
```

7. use ansible-playbook to install
  ansible-playbook -s nginx.yml

8. ansible configuration file
```
* ANSIBLE_CONFIG (an environment variable)
* ansible.cfg (in the current directory)
* .ansible.cfg (in the home directory)
* /etc/ansible/ansible.cfg
```
9. ansible config file: /ect/ansible/ansible.cfg
 for log and ssh check
```
[defaults]
 log_path = /tmp/ansible.log
 #host_key_checking = False
 inventory = /etc/ansible/hosts
```