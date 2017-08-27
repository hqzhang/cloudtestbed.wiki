1. installaton
sudo apt-add-repository -y ppa:ansible/ansible;
sudo apt-get update;
sudo apt-get install -y ansible;

2. inventory file
```
cat <<EOF > /etc/ansible/hosts
[web]
192.168.56.102
EOF
```
3. genkey and copy key
ssh-copy-id -i ~/.ssh/id_rsa.pub hongqi@192.168.56.102

4. check works
ansible web -m ping

5. sudo ansible web -s -m shell -a 'apt-get install nginx'

6. playbook
```
cat <<EOF > nginx.yml
  ---
- hosts: local
  tasks:
   - name: Install Nginx
     apt: pkg=nginx state=installed update_cache=true
```
7)ansible-playbook -s nginx.yml

8)ansible configuration file
```
* ANSIBLE_CONFIG (an environment variable)
* ansible.cfg (in the current directory)
* .ansible.cfg (in the home directory)
* /etc/ansible/ansible.cfg
```
