```bash
Project Name: fail2ban
Description: install and configure fail2ban on ubuntu server
author: Behnam emami
```

---

```bash
# Change your ip and sever name
inventory/ubuntu-server.ini

# Edit for port and time for ban
roles/fail2ban/defaults/main.yml

# Run this command
ansible-playbook -i inventory/ubuntu-server.ini fail2ban-install.yaml --become --ask-become-pass
```