---
sudo apt update && sudo apt install -y ansible

ssh-keygen -t ed25519 -f ~/.ssh/vagrant_key -N ""
ssh-copy-id -i ~/.ssh/vagrant_key.pub vagrant@192.168.0.131
ssh-copy-id -i ~/.ssh/vagrant_key.pub vagrant@192.168.0.132

mkdir -p /root/postgresql/templates
 

cat << 'EOF' > /root/postgresql/templates/pg_hba.conf.j2
{% for entry in postgresql_hba_entries %}
{{ entry.type }} {{ entry.database }} {{ entry.user }} {{ entry.address | default('') }} {{ entry.auth_method }} {{ entry.auth_options | default('') }}
{% endfor %}
EOF


cat << 'EOF' > /root/postgresql/hosts
[postgresql]
pg-master   ansible_connection=local
pg-replica1 ansible_host=192.168.0.131 ansible_user=vagrant ansible_private_key_file=~/.ssh/vagrant_key
pg-replica2 ansible_host=192.168.0.132 ansible_user=vagrant ansible_private_key_file=~/.ssh/vagrant_key
EOF

---
cat << 'EOF' > /root/postgresql/pg_hba.yml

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
---


Запуск плейбука и проверка результатов:
ansible-playbook -i /root/postgresql/hosts /root/postgresql/pg_hba.yml --check --diff
ansible-playbook -i /root/postgresql/hosts /root/postgresql/pg_hba.yml

ansible -i /root/postgresql/hosts pg-master -b -m shell -a "su - postgres -c \"psql -c 'SELECT client_addr, state, sync_state FROM pg_stat_replication;'\""


