### Синхронизация файла конфигурации `pg_hba.conf` в кластере PostgreSQL между мастером и репликами.

#### 1. Установка Ansible и настройка SSH-доступа

Выполняется на управляющем узле (`pg-master`, `192.168.0.130`) от пользователя `root`:

```bash
sudo apt update && sudo apt install -y ansible

# Генерация SSH-ключа
ssh-keygen -t ed25519 -f ~/.ssh/vagrant_key -N ""
```

Если на репликах разрешён вход по паролю, скопируйте публичный ключ через `ssh-copy-id`:

```bash
ssh-copy-id -i ~/.ssh/vagrant_key.pub vagrant@192.168.0.131
ssh-copy-id -i ~/.ssh/vagrant_key.pub vagrant@192.168.0.132
```

> **Примечание:** Если вход по паролю в образе отключён (`Permission denied (publickey)`), добавьте содержимое `/root/.ssh/vagrant_key.pub` вручную в файл `~/.ssh/authorized_keys` пользователя `vagrant` на каждой реплике (`.131` и `.132`) с правами `0600`.

---

#### 2. Подготовка структуры проекта

Создайте рабочую директорию, шаблон Jinja2 и файл инвентаря:

```bash
mkdir -p /root/postgresql/templates

# Шаблон pg_hba.conf.j2
cat << 'EOF' > /root/postgresql/templates/pg_hba.conf.j2
{% for entry in postgresql_hba_entries %}
{{ entry.type }} {{ entry.database }} {{ entry.user }} {{ entry.address | default('') }} {{ entry.auth_method }} {{ entry.auth_options | default('') }}
{% endfor %}
EOF

# Файл инвентаря hosts
cat << 'EOF' > /root/postgresql/hosts
[postgresql]
pg-master   ansible_connection=local
pg-replica1 ansible_host=192.168.0.131 ansible_user=vagrant ansible_private_key_file=~/.ssh/vagrant_key
pg-replica2 ansible_host=192.168.0.132 ansible_user=vagrant ansible_private_key_file=~/.ssh/vagrant_key
EOF
```

---

#### 3. Создание плейбука `pg_hba.yml`

```bash
cat << 'EOF' > /root/postgresql/pg_hba.yml
---
- name: PG_HBA | Configure rules PG_HBA
  hosts: postgresql
  become: true

  vars:
    postgresql_hba_entries:
      # Database administrative login by Unix domain socket
      - { type: local, database: all, user: postgres, auth_method: peer }

      # "local" is for Unix domain socket connections only
      - { type: local, database: all, user: all, auth_method: peer }
      # IPv4 local connections:
      - { type: host, database: all, user: all, address: '127.0.0.1/32', auth_method: scram-sha-256 }
      # IPv6 local connections:
      - { type: host, database: all, user: all, address: '::1/128', auth_method: scram-sha-256 }

      # User connections
      - { type: host, database: all, user: all, address: '192.168.0.0/24', auth_method: scram-sha-256 }

      # Allow replication connections from localhost, by a user with the replication privilege.
      - { type: local, database: replication, user: all, auth_method: peer }
      - { type: host, database: replication, user: all, address: '127.0.0.1/32', auth_method: scram-sha-256 }
      - { type: host, database: replication, user: all, address: '::1/128', auth_method: scram-sha-256 }

      # replica hosts
      - { type: host, database: replication, user: postgres, address: '192.168.0.131/32', auth_method: scram-sha-256 }
      - { type: host, database: replication, user: postgres, address: '192.168.0.132/32', auth_method: scram-sha-256 }

      # master host
      - { type: host, database: replication, user: postgres, address: '192.168.0.130/32', auth_method: scram-sha-256 }

  tasks:
    - name: PG_HBA | Configure rules PG_HBA from template
      ansible.builtin.template:
        src: /root/postgresql/templates/pg_hba.conf.j2
        dest: /etc/postgresql/14/main/pg_hba.conf
        owner: postgres
        group: postgres
        mode: '0640'
      notify:
        - reload postgresql
      tags:
        - postgresql-configuration

  handlers:
    - name: restart postgresql
      ansible.builtin.systemd:
        name: postgresql
        state: restarted
        enabled: true

    - name: reload postgresql
      ansible.builtin.systemd:
        name: postgresql
        state: reloaded
EOF
```

---

#### 4. Настройка пароля для репликации (`scram-sha-256`)

Так как в правилах репликации указан метод `scram-sha-256`, задайте пароль пользователю `postgres` на мастере и распространите `.pgpass` на все узлы:

1. На `pg-master` задайте пароль в `psql`:
   ```sql
   ALTER USER postgres WITH PASSWORD '12345';
   ```
2. Создайте `/var/lib/postgresql/.pgpass` на всех серверах кластера:
   ```bash
   ansible -i /root/postgresql/hosts postgresql -b -m copy -a "dest=/var/lib/postgresql/.pgpass content='*:5432:replication:postgres:12345\n' owner=postgres group=postgres mode=0600"
   ```

---

#### 5. Запуск плейбука и проверка результатов

```bash
# Предпросмотр изменений (dry-run)
ansible-playbook -i /root/postgresql/hosts /root/postgresql/pg_hba.yml --check --diff

# Применение конфигурации
ansible-playbook -i /root/postgresql/hosts /root/postgresql/pg_hba.yml

# Проверка статуса потоковой репликации на мастере
ansible -i /root/postgresql/hosts pg-master -b -m shell -a "su - postgres -c \"psql -c 'SELECT client_addr, state, sync_state FROM pg_stat_replication;'\""
```
