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


Assistant: # 25 Ansible commands for your lab

My last answer cut off at playbook 22, so 22-28 are missing. These commands don't need them, but **18-25 use earlier playbooks**. I haven't run these in your lab, so rehearse first.

Enter the control node with `docker exec -it control bash`.

**Pattern:** `ansible <hosts> -m <module> -a "<arguments>"`

## 🔍 Explore

| # | Command | What it does |
|---|---|---|
| 1 | `ansible --version` | Shows the version and active config file |
| 2 | `ansible-inventory --graph` | Shows groups and servers as a tree |
| 3 | `ansible-inventory --host web1` | Shows variables for `web1` |
| 4 | `ansible web --list-hosts` | Lists matching hosts without running anything |
| 5 | `ansible-doc copy` | Opens module help; press `q` to exit |

## 📡 Check servers

| # | Command | What it does |
|---|---|---|
| 6 | `ansible all -m ping` | Tests SSH login and Python, not network ICMP |
| 7 | `ansible all -a "uptime"` | Runs a command using the default `command` module |
| 8 | `ansible all -m shell -a "df -h \| grep overlay"` | Uses `shell` because pipes need it. If you see `\|`, type a plain pipe |
| 9 | `ansible web1 -m setup -a "filter=ansible_distribution*"` | Shows only the OS facts |
| 10 | `ansible 'all:!db' -m ping` | Targets everything except `db` |

## 🛠️ Make changes

| # | Command | What it does |
|---|---|---|
| 11 | `ansible all -m file -a "path=/opt/demo state=directory"` | Creates a folder |
| 12 | `ansible all -m copy -a "content='Hello students' dest=/opt/demo/hello.txt"` | Creates a file with text |
| 13 | `ansible all -a "cat /opt/demo/hello.txt"` | Verifies the file |
| 14 | `ansible web -m apt -a "name=nginx state=present update_cache=true"` | Installs Nginx |
| 15 | `ansible web -m service -a "name=nginx state=started"` | Starts Nginx |
| 16 | `ansible all -m user -a "name=student2 shell=/bin/bash"` | Creates a user |
| 17 | `ansible all -m file -a "path=/opt/demo/hello.txt state=absent"` | Deletes the file |

## ▶️ Run playbooks

| # | Command | What it does |
|---|---|---|
| 18 | `ansible-playbook 15-webpage.yml --syntax-check` | Checks syntax without running tasks |
| 19 | `ansible-playbook 15-webpage.yml --list-tasks` | Lists the tasks |
| 20 | `ansible-playbook 15-webpage.yml --check --diff` | Previews changes without applying them |
| 21 | `ansible-playbook 15-webpage.yml` | Deploys the page |
| 22 | `ansible-playbook 15-webpage.yml --limit web1` | Runs on `web1` only |
| 23 | `ansible-playbook 19-rolling-update.yml -e "version=3"` | Overrides a variable at runtime |
| 24 | `ansible-playbook 01-ping.yml -vvv` | Shows detailed output for debugging |
| 25 | `ansible-playbook 19-rolling-update.yml --step` | Asks for confirmation before each task |

## 🎨 Reading the output

- 🟢 **ok:** already correct
- 🟡 **changed:** Ansible changed something
- 🔴 **failed / unreachable:** task error / connection problem

## 🎓 Best classroom demo

1. Run **#11 twice**. The first run may show `changed`, and the second should show `ok`. This is **idempotency**.
2. Run **#14** and **#15** to set up Nginx.
3. Run **#20**, then **#21**, to compare preview with deployment.
4. Run **#23**, then refresh `localhost:8081` and `localhost:8082` to see Version 3.

Assistant: # Playbooks 22-28

Save these in `ansible-lab`. I haven't run them, so rehearse before class. Run **13 and 14** first, because 25 and 27 need Nginx.

### 22: Scheduled job
```yaml
# 22-cron.yml
- hosts: all
  tasks:
    - cron:
        name: demo job
        minute: "*/5"
        job: "date >> /tmp/demo.log"
```
Verify with `ansible all -a "crontab -l"`. This adds the entry, but the cron daemon isn't running in these containers, so the job won't fire. To start it, run `ansible all -m service -a "name=cron state=started"`.

### 23: Backup to the control node
```yaml
# 23-backup.yml
- hosts: all
  tasks:
    - fetch:
        src: /etc/hosts
        dest: /ansible/backups/
```
Files are saved in a separate folder per server.

### 24: Error handling
```yaml
# 24-block-rescue.yml
- hosts: all
  tasks:
    - block:
        - command: /bin/false
      rescue:
        - debug:
            msg: "Task failed, running recovery"
      always:
        - debug:
            msg: "This always runs"
```
The red failure is intentional. The recap should show `rescued=1`.

### 25: Tags
```yaml
# 25-tags.yml
- hosts: web
  tasks:
    - copy:
        content: "<h1>Deployed using tags</h1>"
        dest: /var/www/html/index.html
      tags: deploy
    - uri:
        url: http://localhost
      tags: test
```
```bash
ansible-playbook 25-tags.yml --tags deploy
ansible-playbook 25-tags.yml --skip-tags deploy
```

### 26: Secrets with Vault
Create **secret.yml**:
```yaml
db_password: Demo123
```
```yaml
# 26-vault.yml
- hosts: db
  vars_files:
    - secret.yml
  tasks:
    - copy:
        content: "DB_PASSWORD={{ db_password }}\n"
        dest: /root/db.env
        mode: "0600"
      no_log: true
```
```bash
ansible-vault encrypt secret.yml
cat secret.yml
ansible-playbook 26-vault.yml --ask-vault-pass
```

### 27: Role
Create **roles/website/tasks/main.yml**:
```yaml
- copy:
    content: "<h1>{{ site_title }} on {{ inventory_hostname }}</h1>"
    dest: /var/www/html/index.html
```
```yaml
# 27-role.yml
- hosts: web
  roles:
    - role: website
      vars:
        site_title: Deployed by a role
```

### 28: Cleanup
```yaml
# 28-cleanup.yml
- hosts: web
  tasks:
    - service:
        name: nginx
        state: stopped
      failed_when: false
    - apt:
        name: "nginx*"
        state: absent
        purge: true

- hosts: all
  tasks:
    - cron:
        name: demo job
        state: absent
    - user:
        name: "{{ item }}"
        state: absent
        remove: true
      loop: [student1, student2]
    - group:
        name: students
        state: absent
    - file:
        path: "{{ item }}"
        state: absent
      loop: [/opt/demo, /tmp/demo.log, /root/db.env]
```

## Check all syntax
Decrypt the secret first so the loop doesn't fail on 26:
```bash
ansible-vault decrypt secret.yml
for f in [0-9]*.yml; do ansible-playbook "$f" --syntax-check || echo "FAILED: $f"; done
ansible-vault encrypt secret.yml
```

## Reset the lab
Run on your computer, not inside `control`:
```bash
docker compose down
docker compose up -d
```
This gives you fresh servers and keeps your playbooks. If you only restart the containers, run playbook 14 again to start Nginx.
