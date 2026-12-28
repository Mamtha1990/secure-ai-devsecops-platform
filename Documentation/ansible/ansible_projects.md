Assistant: # Industry-style Ansible project

This mini project covers FQCN module names, roles, group variables, Vault, validation, rolling releases, and rollback. I haven't run it, so rehearse before teaching.

## 1. Set up
Reset the lab from your computer:
```bash
docker compose down
docker compose up -d
docker exec -it control bash
```
Inside `control`:
```bash
mkdir -p /ansible/industry/{group_vars/db,roles/webapp/{tasks,handlers,templates,defaults}}
cd /ansible/industry
```
Save all files below in `ansible-lab/industry`.

## 2. Server baseline and SSH hardening
```yaml
# baseline.yml
- name: Apply server baseline
  hosts: all
  become: true
  tasks:
    - name: Install standard packages
      ansible.builtin.apt:
        name: [curl, vim, git]
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Harden SSH
      ansible.builtin.copy:
        dest: /etc/ssh/sshd_config.d/00-hardening.conf
        content: |
          PasswordAuthentication no
          PermitRootLogin prohibit-password
          MaxAuthTries 3
        owner: root
        group: root
        mode: "0600"
        validate: /usr/sbin/sshd -t -f %s
      notify: Reload SSH

  handlers:
    - name: Reload SSH
      ansible.builtin.service:
        name: ssh
        state: reloaded
```
```bash
ansible-playbook baseline.yml
ansible all -m ping
```
**Learn:** `validate` rejects a broken config before it is installed. Production servers normally use a non-root login with `become`.

## 3. Web application role
```yaml
# roles/webapp/defaults/main.yml
webapp_version: "1.0.0"
webapp_root: /opt/webapp
```
```yaml
# roles/webapp/handlers/main.yml
- name: Reload nginx
  ansible.builtin.service:
    name: nginx
    state: reloaded
```
**roles/webapp/templates/site.conf.j2**
```nginx
server {
    listen 80 default_server;
    root {{ webapp_root }}/current;
    index index.html;
}
```
```yaml
# roles/webapp/tasks/main.yml
- name: Install nginx
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Create release directory
  ansible.builtin.file:
    path: "{{ webapp_root }}/releases/{{ webapp_version }}"
    state: directory
    mode: "0755"

- name: Publish release
  ansible.builtin.copy:
    content: "<h1>Version {{ webapp_version }} on {{ inventory_hostname }}</h1>\n"
    dest: "{{ webapp_root }}/releases/{{ webapp_version }}/index.html"
    mode: "0644"

- name: Activate release
  ansible.builtin.file:
    src: "{{ webapp_root }}/releases/{{ webapp_version }}"
    dest: "{{ webapp_root }}/current"
    state: link

- name: Configure site
  ansible.builtin.template:
    src: site.conf.j2
    dest: /etc/nginx/sites-available/default
    mode: "0644"
  notify: Reload nginx

- name: Test nginx configuration
  ansible.builtin.command: nginx -t
  changed_when: false

- name: Start nginx
  ansible.builtin.service:
    name: nginx
    state: started
```

## 4. Rolling deployment and rollback
```yaml
# deploy.yml
- name: Deploy web application
  hosts: web
  become: true
  serial: 1
  max_fail_percentage: 0
  roles:
    - webapp
  post_tasks:
    - name: Apply pending reloads
      ansible.builtin.meta: flush_handlers

    - name: Verify deployed version
      ansible.builtin.uri:
        url: http://localhost
        return_content: true
      register: health
      retries: 5
      delay: 2
      until: "('Version ' ~ webapp_version) in (health.content | default(''))"
```
```bash
ansible-playbook deploy.yml
ansible-playbook deploy.yml -e "webapp_version=2.0.0"
ansible-playbook deploy.yml -e "webapp_version=2.0.0" --check --diff
ansible-playbook deploy.yml -e "webapp_version=1.0.0"
```
These deploy v1, upgrade to v2, check for drift, then roll back. Refresh `localhost:8081` and `localhost:8082` after each deployment.

**Learn:** `serial: 1` updates one server at a time, and a failed health check stops the rollout.

## 5. PostgreSQL with Vault
```yaml
# group_vars/db/main.yml
db_name: training
db_user: appuser
db_password: "{{ vault_db_password }}"
```
```yaml
# group_vars/db/vault.yml
vault_db_password: ChangeMe123
```
```yaml
# database.yml
- name: Configure PostgreSQL
  hosts: db
  become: true
  tasks:
    - name: Install PostgreSQL
      ansible.builtin.apt:
        name: [postgresql, python3-psycopg2]
        state: present
        update_cache: true

    - name: Start PostgreSQL
      ansible.builtin.service:
        name: postgresql
        state: started

    - name: Create application user
      community.postgresql.postgresql_user:
        name: "{{ db_user }}"
        password: "{{ db_password }}"
      become_user: postgres
      no_log: true

    - name: Create application database
      community.postgresql.postgresql_db:
        name: "{{ db_name }}"
        owner: "{{ db_user }}"
      become_user: postgres
```
```bash
ansible-vault encrypt group_vars/db/vault.yml
ansible-playbook database.yml --ask-vault-pass
ansible db -b --become-user postgres -a "psql -l"
```

## 6. Full-stack playbook
```yaml
# site.yml
- name: Apply baseline
  ansible.builtin.import_playbook: baseline.yml
- name: Configure database
  ansible.builtin.import_playbook: database.yml
- name: Deploy application
  ansible.builtin.import_playbook: deploy.yml
```
```bash
ansible-playbook site.yml --syntax-check --ask-vault-pass
ansible-playbook site.yml --ask-vault-pass
```
Run it twice. The second run should show little or no `changed`, which demonstrates idempotency.

## 7. Code quality
```bash
apt-get update && apt-get install -y ansible-lint
ansible-lint baseline.yml deploy.yml
```
In a real team, linting and syntax checks run on every pull request before deployment.

## Student challenges
1. Add a `/health` page and check it in `deploy.yml`.
2. Break `site.conf.j2` and observe that `web2` is not updated.
3. Keep only the three newest releases.
4. Create separate `staging` and `production` inventories.
