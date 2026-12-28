Assistant: # Ansible lab: 1 control node, 3 servers, 28 playbooks

I haven't run this lab, so do a full rehearsal before class. It is for local demos only: all containers share one SSH key and use root.

## Step 1: Create the files
Create a folder `ansible-lab` with these files.

**Dockerfile**
```dockerfile
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y ansible openssh-server python3-apt sudo curl cron
RUN mkdir -p /run/sshd /root/.ssh && chmod 700 /root/.ssh \
 && ssh-keygen -t ed25519 -N "" -f /root/.ssh/id_ed25519 \
 && cp /root/.ssh/id_ed25519.pub /root/.ssh/authorized_keys
CMD ["/usr/sbin/sshd", "-D"]
```

**compose.yml**
```yaml
services:
  control:
    image: ansible-lab
    container_name: control
    working_dir: /ansible
    environment:
      ANSIBLE_CONFIG: /ansible/ansible.cfg
    volumes: ["./:/ansible"]
  web1:
    image: ansible-lab
    hostname: web1
    ports: ["8081:80"]
  web2:
    image: ansible-lab
    hostname: web2
    ports: ["8082:80"]
  db1:
    image: ansible-lab
    hostname: db1
```

**ansible.cfg**
```ini
[defaults]
inventory = /ansible/inventory.ini
host_key_checking = False
```

**inventory.ini**
```ini
[web]
web1
web2

[db]
db1

[all:vars]
ansible_user=root
ansible_python_interpreter=/usr/bin/python3
```

## Step 2: Start the lab
```bash
docker build -t ansible-lab .
docker compose up -d
docker exec -it control bash
ansible all -m ping
```
Expect `pong` from all three servers.

## Step 3: Add the playbooks
Save each block under the filename shown in its first line.

### Basics
```yaml
# 01-ping.yml
- hosts: all
  tasks:
    - ping:
```
```yaml
# 02-facts.yml
- hosts: all
  tasks:
    - debug:
        msg: "{{ ansible_facts['hostname'] }} runs {{ ansible_facts['distribution'] }}"
```
```yaml
# 03-command.yml
- hosts: all
  tasks:
    - command: uptime
      register: result
      changed_when: false
    - debug:
        var: result.stdout
```
```yaml
# 04-package.yml
- hosts: all
  tasks:
    - apt:
        name: tree
        state: present
        update_cache: true
```
```yaml
# 05-directory.yml
- hosts: all
  tasks:
    - file:
        path: /opt/demo
        state: directory
        mode: "0755"
```
```yaml
# 06-copy.yml
- hosts: all
  tasks:
    - copy:
        content: "Managed by Ansible\n"
        dest: /opt/demo/info.txt
        mode: "0644"
```
```yaml
# 07-user.yml
- hosts: all
  tasks:
    - group:
        name: students
    - user:
        name: student1
        groups: students
        append: true
        shell: /bin/bash
```

### Variables and logic
```yaml
# 08-variables.yml
- hosts: all
  vars:
    course: DevOps
  tasks:
    - debug:
        msg: "Welcome to {{ course }}"
```
```yaml
# 09-loop.yml
- hosts: all
  tasks:
    - file:
        path: "/opt/demo/{{ item }}"
        state: directory
      loop: [dev, test, prod]
```
```yaml
# 10-condition.yml
- hosts: all
  tasks:
    - debug:
        msg: "This is a web server"
      when: "'web' in group_names"
```
```yaml
# 11-stat.yml
- hosts: all
  tasks:
    - stat:
        path: /opt/demo/info.txt
      register: info
    - debug:
        msg: "File exists: {{ info.stat.exists }}"
```
```yaml
# 12-assert.yml
- hosts: all
  tasks:
    - assert:
        that: ansible_facts['distribution'] == 'Ubuntu'
        success_msg: "Supported OS"
```

### Web deployment
```yaml
# 13-nginx-install.yml
- hosts: web
  tasks:
    - apt:
        name: nginx
        state: present
        update_cache: true
```
```yaml
# 14-nginx-start.yml
- hosts: web
  tasks:
    - service:
        name: nginx
        state: started
```
```yaml
# 15-webpage.yml
- hosts: web
  tasks:
    - copy:
        content: "<h1>Version 1 on {{ inventory_hostname }}</h1>"
        dest: /var/www/html/index.html
```
Open `http://localhost:8081` and `http://localhost:8082`.

Create **page.j2** for the next playbook:
```html
<h1>{{ title }}</h1><p>Server: {{ inventory_hostname }}</p>
```
```yaml
# 16-template.yml
- hosts: web
  vars:
    title: Deployed from a template
  tasks:
    - template:
        src: page.j2
        dest: /var/www/html/index.html
```
```yaml
# 17-handler.yml
- hosts: web
  tasks:
    - copy:
        content: "server_tokens off;\n"
        dest: /etc/nginx/conf.d/demo.conf
      notify: Reload nginx
  handlers:
    - name: Reload nginx
      service:
        name: nginx
        state: reloaded
```
```yaml
# 18-health-check.yml
- hosts: web
  tasks:
    - uri:
        url: http://localhost
        status_code: 200
      register: health
      retries: 3
      delay: 2
      until: health.status == 200
```
```yaml
# 19-rolling-update.yml
- hosts: web
  serial: 1
  vars:
    version: "2"
  tasks:
    - copy:
        content: "<h1>Version {{ version }} on {{ inventory_hostname }}</h1>"
        dest: /var/www/html/index.html
    - uri:
        url: http://localhost
```

### Administration
```yaml
# 20-lineinfile.yml
- hosts: all
  tasks:
    - lineinfile:
        path: /opt/demo/app.conf
        regexp: '^MODE='
        line: MODE=production
        create: true
```
```yaml
# 21-blockinfile.yml
- hosts: all
  tasks:
    - blockinfile:
        path: /opt/demo/app.conf
        block: |
          PORT=8080
          LOG_LEVEL=info
```
```yaml
# 22-cron.yml
- hosts: all
  tasks:
    - cron:
        name: demo job
