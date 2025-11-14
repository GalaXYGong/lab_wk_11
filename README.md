# 4640-ansible-roles-lab



## Getting started

See D2L for lab instructions.

## Screenshot
![alt text](image.png)

## Commands to run
```bash
cd ~/Week11lab/4640-ansible-roles-lab/scripts
./import_ssh_keys.sh bcitkey.pub # or whatever your public key is named
# then change the ansible.cfg file to use bcitkey
cd ~/Week11lab/4640-ansible-roles-lab/ansible
ansible-playbook -i inventory playbook.yml
```