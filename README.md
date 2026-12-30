
# Цели
1) Настроить hot_standby репликацию
2) Настроить резервное копирование с помощью barman

# Введение

PostgreSQL — свободная объектно-реляционная система управления базами данных (СУБД). 

### Основные термины в Postgres:

**Кластер** - объединение нескольких баз данных. В postgres это означает что на одном хосте создаётся несколько баз сразу. 

**База данных** - физическое объединение объектов

**Схема** - логическое объединение таблиц в базе данных. По умолчанию в postgres создается одна схема под названием Public

По умолчанию в кластере находятся:
- template0 - read only БД, содержащая инициализационный набор данных
- template1 - база-шаблон для создания новых баз
- postgres (при желании можно поменять название). В базе находятся служебные таблицы, можно также использовать данную базу для своих нужд, но это не рекомендуется.

Управлять базами, таблицами и данными можно не только с помощью консольной утилиты psql, но и с помощью GUI-утилит, например pgAdmin, Dbeaver  и т. д.

**Postgres** - это мультипроцессное приложение. Состоит из главного процесса (postgres), который отвечает за подключение клиентов, взаимодействие с кэшом и отвечает за остальные процессы (background processes).

![1](/images/postgresql_wal.png)

### Основные конфигурационные файлы в Postgres: 
- **pg_hba.conf** -  файл задает способ доступа к базам и репликации из различных источников.
- **postgresql.conf** - файл конфигурации, обычно находится в каталоге данных, может редактироваться вручную. Может быть несколько значений одного и того же параметра, тогда вступает в силу последнее значение.
- **postgresql.auto.conf** - предназначен для автоматического изменения параметров postgres

**WAL (Write Ahead Log)** - журнал упреждающей записи
В WAL записывается информация, достаточная для повторного выполнения всех действий с БД. Записи этого журнала обязаны попасть на диск раньше, чем изменения в соответствующей странице. Журнал состоит из нескольких файлов (обычно по 16МБ), которые циклически перезаписываются.

**Репликация** - процесс синхронизации нескольких копий одного объекта. Решает задачу отказоустойчивости и масштабируемости.

**Задачи репликации:**
- балансировка нагрузки
- резервирование (НЕ БЭКАП, бэкап можно делать с реплики)
- обновление без остановки системы
- горизонтальное масштабирование
- геораспределение нагрузки

**Виды репликации:**
**Физическая репликация** - описание изменений на уровне файлов. Побайтовая копия данных.
**Логическая репликация** - изменения данных в терминах строк таблиц. Более высокий уровень, чем файлы

Помимо репликации, рекомендуется создавать резервные копии. Они могут потребоваться, если вдруг сервера СУБД выйдут из строя.

# Практическая часть

## Создаем vagrantfile

```ruby
MACHINES = {
  :node1 => {
    :box_name => "ubuntu/jammy64",
    :vm_name  => "node1",
    :cpus     => 2,
    :memory   => 1024,
    :ip       => "192.168.57.11",
  },
  :node2 => {
    :box_name => "ubuntu/jammy64",
    :vm_name  => "node2",
    :cpus     => 2,
    :memory   => 1024,
    :ip       => "192.168.57.12",
  },
  :barman => {
    :box_name => "ubuntu/jammy64",
    :vm_name  => "barman",
    :cpus     => 1,
    :memory   => 1024,
    :ip       => "192.168.57.13",
  },
}

Vagrant.configure("2") do |config|
  MACHINES.each do |boxname, boxconfig|
    config.vm.define boxname do |box|
      box.vm.box = boxconfig[:box_name]
      box.vm.host_name = boxconfig[:vm_name]
      box.vm.network "private_network", ip: boxconfig[:ip]
      box.vm.provider "virtualbox" do |v|
        v.memory = boxconfig[:memory]
        v.cpus   = boxconfig[:cpus]
      end

      if boxconfig[:vm_name] == "barman"
        box.vm.provision "ansible" do |ansible|
          ansible.playbook          = "ansible/provision.yml"
          ansible.inventory_path    = "ansible/hosts"
          ansible.host_key_checking = "false"
          ansible.limit             = "all"
        end
      end
    end
  end
end
```

Ресурсы выделим следующим образом: 
- `node1` и `node2` выделим по 2 ядра и 1Гб оперативной памяти
- `barman` выделим 1 ядро и 1Гб оперативной памяти
Playbook будет запущен после того как запуститься машина для резервного копирования `barman`

После создания vagrantfile запустим наши ВМ командой:
```bash
vagrant up
```
Будет создано три виртуальных машины.

## Настройка hot_standby репликации.

```ad-info
Сначала будем проводить настройки вручную и затем сразу создавать конфигурационные файлы для `ansible`
```

### Перед настройкой репликации необходимо установить postgres-server на хосты node1 и node2:
1) Устанавливаем postgresql-server 14: 
```bash
apt install postgresql postgresql-contrib
```

2) Запускаем postgresql-server:
```bash
systemctl start postgresql
```


3) Добавляем postgresql-server в автозагрузку: 
```bash
systemctl enable postgresql
```


### Далее приступаем к настройке репликации:

#### На хосте node1:
1) **Заходим в psql:**
```bash
[vagrant@node1 ~]$ sudo -u postgres psql
could not change directory to "/home/vagrant": Permission denied
psql (14.5)
Type "help" for help.

postgres=# 
```

2) **В psql создаём пользователя replicator c правами репликации и паролем «Otus2022!»**

```bash
CREATE USER replicator WITH REPLICATION Encrypted PASSWORD 'Otus2022!';
```

3) **В файле `/etc/postgresql/14/main/postgresql.conf` указываем следующие параметры:**
```bash
#Указываем ip-адреса, на которых postgres будет слушать трафик на порту 5432 (параметр port)
listen_addresses = 'localhost, 192.168.57.11'
#Указываем порт порт postgres
port = 5432 
#Устанавливаем максимально 100 одновременных подключений
max_connections = 100
log_directory = 'log' 
log_filename = 'postgresql-%a.log' 
log_rotation_age = 1d 
log_rotation_size = 0 
log_truncate_on_rotation = on 
max_wal_size = 1GB
min_wal_size = 80MB
log_line_prefix = '%m [%p] ' 
#Указываем часовой пояс для Москвы
log_timezone = 'UTC+3'
timezone = 'UTC+3'
datestyle = 'iso, mdy'
lc_messages = 'en_US.UTF-8'
lc_monetary = 'en_US.UTF-8' 
lc_numeric = 'en_US.UTF-8' 
lc_time = 'en_US.UTF-8' 
default_text_search_config = 'pg_catalog.english'
#можно или нет подключаться к postgresql для выполнения запросов в процессе восстановления; 
hot_standby = on
#Включаем репликацию
wal_level = replica
#Количество планируемых слейвов
max_wal_senders = 3
#Максимальное количество слотов репликации
max_replication_slots = 3
#будет ли сервер slave сообщать мастеру о запросах, которые он выполняет.
hot_standby_feedback = on
#Включаем использование зашифрованных паролей
password_encryption = scram-sha-256
```

4) **Настраиваем параметры подключения в файле `/etc/postgresql/14/main/pg_hba.conf`:**
```bash
# TYPE  DATABASE        USER            ADDRESS                 METHOD
# "local" is for Unix domain socket connections only
local   all                  all                                                peer
# IPv4 local connections:
host    all                  all             127.0.0.1/32              scram-sha-256
# IPv6 local connections:
host    all                  all             ::1/128                       scram-sha-256
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication      all                                                peer
host    replication     all             127.0.0.1/32               scram-sha-256
host    replication     all             ::1/128                        scram-sha-256
host    replication replication    192.168.57.11/32        scram-sha-256
host    replication replication    192.168.57.12/32        scram-sha-256
```

```ad-info
Две последние строки в файле разрешают репликацию пользователю replication.
```

5) **Перезапускаем postgresql-server:**
```bash
systemctl restart postgresql
```

#### На хосте node2: 
1) **Останавливаем postgresql-server:**
```bash
systemctl stop postgresql
```
2) **С помощью утилиты pg_basebackup копируем данные с node1:**
```bash
pg_basebackup -h 192.168.57.11 -U    /var/lib/postgresql/14/main/ -R -P
```
3) **В файле  `/etc/postgresql/14/main/postgresql.conf` меняем параметр:**
```bash
listen_addresses = 'localhost, 192.168.57.12'
```
4) **Запускаем службу `postgresql-server`:** 
```bash
systemctl start postgresql
```

#### Проверка репликации.

**На хосте node1 в psql создадим базу otus_test и выведем список БД:**
```bash
postgres=# CREATE DATABASE otus_test;
CREATE DATABASE
postgres=# \l
                                  List of databases
   Name    |  Owner   | Encoding |   Collate   |    Ctype    |   Access privileges   
-----------+----------+----------+-------------+-------------+-----------------------
 otus_test | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 postgres  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 template0 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres  
 template1 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres    
(4 rows)
postgres=#
```

**На хосте `node2`  в psql также проверим список БД (команда `\l`), в списке БД должна появится БД otus_test.** 

**Также можно проверить репликацию другим способом:** 
- На хосте node1 в psql вводим команду: 
```bash
select * from pg_stat_replication;
```
**На хосте node2 в psql вводим команду:** 
```bash
select * from pg_stat_wal_receiver;
```

**<u>Вывод обеих команд не должен быть пустым.</u>** 

#### На этом настройка репликации завершена.

#### Примечание
В случае выхода из строя master-хоста (node1), на slave-сервере (node2) в psql необхоимо выполнить команду:
```bash
select pg_promote();
```
Также можно создать триггер-файл. Если в дальнейшем хост node1 заработает корректно, то для восстановления его работы (как master-сервера) необходимо: 
- Настроить сервер node1 как slave-сервер
- Также с помощью команды `select pg_promote();` перевести режим его работы в master

### Настройка hot_standby репликации с помощью ansible

#### В каталоге с нашей лабораторной работой создадим каталог ansible:
```bash
mkdir ansible
```

#### В каталоге ansible создадим файл `hosts` со следующими параметрами:
```bash
[servers]
node1  ansible_host=192.168.57.11 ansible_user=vagrant ansible_ssh_private_key_file=./.vagrant/machines/node1/virtualbox/private_key
node2  ansible_host=192.168.57.12 ansible_user=vagrant ansible_ssh_private_key_file=./.vagrant/machines/node2/virtualbox/private_key
barman ansible_host=192.168.57.13 ansible_user=vagrant ansible_ssh_private_key_file=./.vagrant/machines/barman/virtualbox/private_key
```

```ad-info
Файл содержит группу servers в которой прописаны 3 хоста: 
- `node1`
- `node2`
- `barman`

Также указаны и ip-адреса, имя пользователя от которого будет логин и ssh-ключ.
```


#### Далее создадим файл `provision.yml` в котором непосредственно будет выполняться настройка клиентов:
```ruby
- name: Postgres
  hosts: all
  become: yes
  tasks:
    - name: install base tools
      apt:
        name:
          - vim
          - telnet
          - acl          # обязательно для become_user: postgres
        state: present
        update_cache: true

- name: install postgres 14 and set up replication
  hosts: node1,node2
  become: yes
  roles:
    - install_postgres
    - postgres_replication

- name: set up backup
  hosts: all
  become: yes
  roles:
    - install_barman

```

#### В файле `provision.yml` мы видим модули запуска ролей. Для того, чтобы создать роль, ==находясь в каталоге ansible, нужно ввести команду==: 
```bash
ansible-galaxy init <имя_роли>
```
После выполнения команды в каталоге ansible будет создан каталог с именем роли, в нём автоматически будут созданы каталоги. Рассмотрим каталоги, которые будут использоваться в нашей методичке: 
- **defaults** — каталог, в котором могут находится дефолтные значения
- **tasks** — каталог, в котором содержатся ansible плейбуки, первым всегда запускается плейбук с именем main.yml
- **templates** — каталог в котором содержатся черновики, которые будут использоваться в настройке конфигурации
- **README.md** — файл-руководство,  в нём обычно указана важная информация о роли и/или пример запуска
Более подробно изучить информацию о ролях можно в документации Ansible.

Для настройки репликации у нас используются 2 роли: 
- **install_postgres**
- **postgres_replication**

#### Создадим роль install_postgres:
```bash
ansible-galaxy init install_postgres
```

#### В каталоге tasks создаём файл `main.yml` и добавляем в него следующее содержимое:
```ruby
---
- name: install postgresql-server 14
  apt:
    name:
      - postgresql
      - postgresql-contrib
    state: present
    update_cache: true

- name: enable and start service
  service:
    name: postgresql
    state: started
    enabled: true
```

#### Далее, создаём роль `postgres_replication`: 
```bash
ansible-galaxy init postgres_replication
```

#### В каталоге defaults создаём файл `main.yml` со следующими переменными:
```ruby
---
replicator_password: 'Otus2022!'
master_ip: '192.168.57.11'
slave_ip: '192.168.57.12'
```
```ad-info
Данные переменные требуются для темплейтов и выполнения некоторых модулей. 
```

#### В каталоге templates создадим файлы:
- **pg_hba.conf.j2**
- **postgresql.conf.j2**

**pg_hba.conf.j2**
```bash
# TYPE  DATABASE        USER            ADDRESS                 METHOD
local   all             all                                     peer
host    all             all             127.0.0.1/32            scram-sha-256
host    all             all             ::1/128                 scram-sha-256

local   replication     all                                     peer
host    replication     all             127.0.0.1/32            scram-sha-256
host    replication     all             ::1/128                 scram-sha-256

host    replication     replication     {{ master_ip }}/32      scram-sha-256
host    replication     replication     {{ slave_ip }}/32       scram-sha-256

# barman (добавляется ролью install_barman отдельно, но можно и здесь)
host    all             barman          192.168.57.13/32        scram-sha-256
host    replication     barman          192.168.57.13/32        scram-sha-256
```

**postgresql.conf.j2**
```bash
# --- Основные настройки ---
listen_addresses = 'localhost, {{ listen_ip }}'   # на node2 шаблон перезапишется через переменную
port = 5432
max_connections = 100

# --- Логирование ---
log_directory = 'log'
log_filename = 'postgresql-%a.log'
log_rotation_age = 1d
log_rotation_size = 0
log_truncate_on_rotation = on
log_line_prefix = '%m [%p] '
log_timezone = 'UTC+3'
timezone = 'UTC+3'

# --- Локаль ---
datestyle = 'iso, mdy'
lc_messages = 'en_US.UTF-8'
lc_monetary = 'en_US.UTF-8'
lc_numeric = 'en_US.UTF-8'
lc_time = 'en_US.UTF-8'
default_text_search_config = 'pg_catalog.english'

# --- WAL ---
max_wal_size = 1GB
min_wal_size = 80MB
wal_level = replica

# --- Репликация ---
max_wal_senders = 3
max_replication_slots = 3
hot_standby = on
hot_standby_feedback = on
password_encryption = scram-sha-256
data_directory = '/var/lib/postgresql/14/main'

```

Так как мы используем темплейты, вместо ip-адресов будут указанные переменные из файла `defaults/main.yml`

#### В каталоге tasks создаём файл `main.yml` со следующим содержимым: 
```ruby
---
- name: install base tools
  apt:
    name:
      - python3-pexpect        # <-- БЕЗ .noarch !
      - python3-psycopg2
      - acl
    state: present
    update_cache: true

- name: Create replicator user
  become_user: postgres
  postgresql_user:
    name: replication
    password: '{{ replicator_password }}'
    role_attr_flags: REPLICATION
  when: ansible_hostname == "node1"

- name: stop postgresql-server on node2
  service:
    name: postgresql
    state: stopped
  when: ansible_hostname == "node2"

- name: copy postgresql.conf on node1
  template:
    src: postgresql.conf.j2
    dest: /etc/postgresql/14/main/postgresql.conf
    owner: postgres
    group: postgres
    mode: '0600'
  vars:
    listen_ip: "{{ master_ip }}"
  when: ansible_hostname == "node1"

- name: copy pg_hba.conf on node1
  template:
    src: pg_hba.conf.j2
    dest: /etc/postgresql/14/main/pg_hba.conf
    owner: postgres
    group: postgres
    mode: '0600'
  when: ansible_hostname == "node1"

- name: restart postgresql-server on node1
  service:
    name: postgresql
    state: restarted
  when: ansible_hostname == "node1"

# --- node2 ---
- name: Remove files from data catalog
  file:
    path: /var/lib/postgresql/14/main/
    state: absent
  when: ansible_hostname == "node2"

- name: copy files from master to slave
  become_user: postgres
  expect:
    command: >-
      pg_basebackup -h {{ master_ip }} -U replication -p 5432
      -D /var/lib/postgresql/14/main/ -R -P
    responses:
      '.*Password.*': "{{ replicator_password }}"
  when: ansible_hostname == "node2"

- name: copy postgresql.conf on node2
  template:
    src: postgresql.conf.j2
    dest: /etc/postgresql/14/main/postgresql.conf
    owner: postgres
    group: postgres
    mode: '0600'
  vars:
    listen_ip: "{{ slave_ip }}"
  when: ansible_hostname == "node2"

- name: copy pg_hba.conf on node2
  template:
    src: pg_hba.conf.j2
    dest: /etc/postgresql/14/main/pg_hba.conf
    owner: postgres
    group: postgres
    mode: '0600'
  when: ansible_hostname == "node2"

- name: start postgresql-server on node2
  service:
    name: postgresql
    state: started
  when: ansible_hostname == "node2"
```

## Настройка резервного копирования

Настраивать резервное копирование мы будем с помощью утилиты Barman. В документации Barman рекомендуется разворачивать Barman на отдельном сервере. В этом случае потребуется настроить доступы между серверами по SSH-ключам. В данном руководстве мы будем разворачивать Barman на отдельном хосте, если Вам удобнее, для теста можно будет развернуть Barman на хосте node1.

### На хостах node1 и node2 необходимо установить утилиту barman-cli
Для этого устанавливаем barman-cli: 
```bash
apt install barman-cli
```

### На хосте barman:
Устанавливаем пакеты barman и postgresql-client: 
```bash
apt install barman-cli barman postgresql
```
Переходим в пользователя barman и генерируем ssh-ключ: 
```
su barman
cd 
ssh-keygen -t rsa -b 4096
```

### На хосте node1:
1) **Переходим в пользователя postgres и генерируем ssh-ключ:** 
```
su postgres
cd 
ssh-keygen -t rsa -b 4096
```

2) **После генерации ключа, выводим содержимое файла `~/.ssh/id_rsa.pub`:** 
```bash
cat ~/.ssh/id_rsa.pub
```

3) **Копируем содержимое файла на сервер barman в файл `/var/lib/barman/.ssh/authorized_keys`**

4) **В psql создаём пользователя barman c правами суперпользователя:** 
```bash
CREATE USER barman WITH REPLICATION Encrypted PASSWORD 'Otus2022!';
```

5) **В файл /etc/postgresql/14/main/pg_hba.conf добавляем разрешения для пользователя barman:**
```bash
# TYPE  DATABASE        USER            ADDRESS                 METHOD
# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            scram-sha-256
# IPv6 local connections:
host    all             all             ::1/128                 scram-sha-256
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     peer
host    replication     all             127.0.0.1/32                 scram-sha-256
host    replication     all             ::1/128                            scram-sha-256
host    replication replication   192.168.57.11/32        scram-sha-256
host    replication replication   192.168.57.12/32        scram-sha-256
host    all                 barman       192.168.57.13/32        scram-sha-256
host    replication   barman       192.168.57.13/32      scram-sha-256
```

6) **Перезапускаем службу postgresql-14:** 
```bash
systemctl restart postgresql
```
7) **В psql создадим тестовую базу otus:** 
```sql
CREATE DATABASE otus;
```
8) **В базе создаём таблицу test в базе otus:**

```sql
\c otus; 
CREATE TABLE test (id int, name varchar(30));
INSERT INTO test VALUES (1, alex);
```

### На хосте barman:

1) **После генерации ключа, выводим содержимое файла `~/.ssh/id_rsa.pub`:**
```
cat ~/.ssh/id_rsa.pub
```
Копируем содержимое файла на сервер **postgres** в файл **/var/lib/postgresql/.ssh/authorized_keys**

2) **Находясь в пользователе barman создаём файл `~/.pgpass` со следующим содержимым:**
```
192.168.57.11:5432:*:barman:Otus2022!
```

```ad-info
В данном файле указываются реквизиты доступа для postgres. Через знак двоеточия пишутся следующие параметры: 
- ip-адрес
- порт postgres
- имя БД (* означает подключение к любой БД)
- имя пользователя
- пароль пользователя

Файл должен быть с правами 600, владелец файла barman. 

```

3) **После создания postgres-пользователя barman необходимо проверить, что права для пользователя настроены корректно:** 
- Проверяем возможность подключения к postgres-серверу:
```
bash-4.4$ psql -h 192.168.57.11 -U barman -d postgres 
psql (14.5)
Type "help" for help.

postgres=# \q
bash-4.4$
```
- Проверяем репликацию:
```
bash-4.4$ psql -h 192.168.57.11 -U barman -c "IDENTIFY_SYSTEM" replication=1
                    systemid       | timeline |  xlogpos  | dbname 
---------------------+----------+-----------+--------
 7151863316617733050 |        1 | 0/4000E78 | 
(1 row)
              bash-4.4$
```

4) **Создаём файл `/etc/barman.conf` со следующим содержимым** 
 Владельцем файла должен быть пользователь barman.
 ```bash
 [barman]
#Указываем каталог, в котором будут храниться бекапы
barman_home = /var/lib/barman
#Указываем каталог, в котором будут храниться файлы конфигурации бекапов
configuration_files_directory = /etc/barman.d
#пользователь, от которого будет запускаться barman
barman_user = barman
#расположение файла с логами
log_file = /var/log/barman/barman.log
#Используемый тип сжатия
compression = gzip
#Используемый метод бекапа
backup_method = rsync
archiver = on
retention_policy = REDUNDANCY 3
immediate_checkpoint = true
#Глубина архива
last_backup_maximum_age = 4 DAYS
minimum_redundancy = 1
 ```

5) **Создаём файл `/etc/barman.d/node1.conf` со следующим содержимым**
Владельцем файла должен быть пользователь barman.
```bash
[node1]
#Описание задания
description = "backup node1"
#Команда подключения к хосту node1
ssh_command = ssh postgres@192.168.57.11 
#Команда для подключения к postgres-серверу
conninfo = host=192.168.57.11 user=barman port=5432 dbname=postgres
retention_policy_mode = auto
retention_policy = RECOVERY WINDOW OF 7 days
wal_retention_policy = main
streaming_archiver=on
#Указание префикса, который будет использоваться как $PATH на хосте node1
path_prefix = /usr/pgsql-14/bin/
#настройки слота
create_slot = auto
slot_name = node1
#Команда для потоковой передачи от postgres-сервера
streaming_conninfo = host=192.168.57.11 user=barman 
#Тип выполняемого бекапа
backup_method = postgres
archiver = off
```

6) **На этом настройка бекапа завершена. Теперь проверим работу barman:**
```bash
bash-4.4$ barman switch-wal node1
The WAL file 000000010000000000000005 has been closed on server 'node1'
bash-4.4$ barman cron 
Starting WAL archiving for server node1
bash-4.4$ barman check node1
Server node1:
	PostgreSQL: OK
	superuser or standard user with backup privileges: OK
	PostgreSQL streaming: OK
	wal_level: OK
	replication slot: OK
	directories: OK
	retention policy settings: OK
	backup maximum age: FAILED (interval provided: 4 days, latest backup age: No available backups)
	backup minimum size: OK (0 B)
	wal maximum age: OK (no last_wal_maximum_age provided)
	wal size: OK (0 B)
	compression settings: OK
	failed backups: OK (there are 0 failed backups)
	minimum redundancy requirements: FAILED (have 0 backups, expected at least 1)
	pg_basebackup: OK
	pg_basebackup compatible: OK
	pg_basebackup supports tablespaces mapping: OK
	systemid coherence: OK (no system Id stored on disk)
	pg_receivexlog: OK
	pg_receivexlog compatible: OK
	receive-wal running: OK
	archiver errors: OK
bash-4.4$ 
```

```ad-info
Если во всех пунктах, кроме выделенных будет OK, значит бекап отработает корректно. Если в остальных пунктах вы видите FAILED, то бекап у вас не запустится требуется посмотреть в логах, в чём может быть проблема.
```

7) **После этого запускаем резервную копию:**
```
bash-4.4$ barman backup node1
Starting backup using postgres method for server node1 in /var/lib/barman/node1/base/20221008T010731
Backup start at LSN: 0/6000148 (000000010000000000000006, 00000148)
Starting backup copy via pg_basebackup for 20221008T010731
Copy done (time: 1 second)
Finalising the backup.
This is the first backup for server node1
WAL segments preceding the current backup have been found:
	000000010000000000000004 from server node1 has been removed
	000000010000000000000005 from server node1 has been removed
Backup size: 41.8 MiB
Backup end at LSN: 0/8000000 (000000010000000000000007, 00000000)
Backup completed (start time: 2022-10-08 01:07:31.939958, elapsed time: 1 second)
Processing xlog segments from streaming for node1
	000000010000000000000006
	000000010000000000000007
bash-4.4$
```

8) **На этом процесс настройки бекапа закончен, для удобства команду `barman backup node1` требуется добавить в crontab.**

### Проверка восстановления из бекапов.

#### На хосте node1 в psql удаляем базы Otus: 
```bash
bash-4.4$ psql
psql (14.5)
Type "help" for help.

postgres=# \l
                                  List of databases
   Name    |  Owner   | Encoding |   Collate   |    Ctype    |   Access privileges   
-----------+----------+----------+-------------+-------------+-----------------------
 otus      | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 otus_test | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 postgres  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 template0 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
 template1 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
(5 rows)

postgres=# DROP DATABASE otus;
DROP DATABASE
postgres=# 
postgres=# DROP DATABASE otus_test; 
DROP DATABASE
postgres=# \l 
                                  List of databases
   Name    |  Owner   | Encoding |   Collate   |    Ctype    |   Access privileges   
-----------+----------+----------+-------------+-------------+-----------------------
 postgres  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | 
 template0 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
 template1 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
(3 rows)

postgres=#
```

#### Далее на хосте barman запустим восстановление:
```bash
bash-4.4$ barman list-backup node1
node1 20221008T010731 - Fri Oct  7 22:07:50 2022 - Size: 41.8 MiB - WAL Size: 0 B
bash-4.4$ 
bash-4.4$ barman recover node1 20221008T010731 /var/lib/postgresql/14/main/ --remote-ssh-comman "ssh postgres@192.168.57.11"
The authenticity of host '192.168.57.11 (192.168.57.11)' can't be established.
ECDSA key fingerprint is SHA256:NDadubkUsCyw+X3o+WPVePaWJ+5Bl99wfYw5/JdrNYs.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Starting remote restore for server node1 using backup 20221008T010731
Destination directory: /var/lib/postgresql/14/main/
Remote command: ssh postgres@192.168.57.11
Copying the base backup.
Copying required WAL segments.
Generating archive status files
Identify dangerous settings in destination directory.

Recovery completed (start time: 2022-10-08 01:20:24.864427+00:00, elapsed time: 4 seconds)
Your PostgreSQL server has been successfully prepared for recovery!
bash-4.4$ 
```

Далее на хосте node1 потребуется перезапустить postgresql-сервер и снова проверить список БД. Базы otus должны вернуться обратно.


### Настройка резервного копирования с помощью Ansible

#### Создаем роль install_barman: 
```bash
ansible-galaxy init install_barman
```

#### В каталоге defaults создаём файл main.yml со следующими переменными:
```bash
---
master_ip: '192.168.57.11'
slave_ip: '192.168.57.12'
master_user: 'postgres'
barman_ip: '192.168.57.13'
barman_user: 'barman'
barman_user_password: 'Otus2022!'
```

Данные переменные требуются для темплейтов и выполнения некоторых модулей.

#### В каталоге templates создадим файлы: 
- **barman.conf.j2**
- **node1.conf.j2**

Так как мы используем темплейты, вместо ip-адресов и имен пользователей будут указанные переменные из файла `defaults/main.yml`

**barman.conf.j2**
```bash
[barman]
barman_home = /var/lib/barman
configuration_files_directory = /etc/barman.d
barman_user = {{ barman_user }}
log_file = /var/log/barman/barman.log
compression = gzip
backup_method = rsync
archiver = on
retention_policy = REDUNDANCY 3
immediate_checkpoint = true
last_backup_maximum_age = 4 DAYS
minimum_redundancy = 1
```

**node1.conf.j2**
```bash
[node1]
description = "backup node1"
ssh_command = ssh {{ master_user }}@{{ master_ip }}
conninfo = host={{ master_ip }} user={{ barman_user }} port=5432 dbname=postgres
retention_policy_mode = auto
retention_policy = RECOVERY WINDOW OF 7 days
wal_retention_policy = main
streaming_archiver = on
path_prefix = /usr/lib/postgresql/14/bin/
create_slot = auto
slot_name = node1
streaming_conninfo = host={{ master_ip }} user={{ barman_user }}
backup_method = postgres
archiver = off
```

#### В каталоге tasks создаём файл main.yml со следующим содержимым: 
```ruby
---
- name: install base tools
  apt:
    name:
      - python3-pexpect        # <-- БЕЗ .noarch
      - python3-psycopg2
      - bash-completion
      - wget
      - acl
    state: present
    update_cache: true

- name: install barman and postgresql packages on barman
  apt:
    name:
      - barman
      - barman-cli
      - postgresql
    state: present
    update_cache: true
  when: ansible_hostname == "barman"

- name: install barman-cli on nodes
  apt:
    name:
      - barman-cli
    state: present
    update_cache: true
  when: ansible_hostname != "barman"

# --- SSH-ключи ---
- name: generate SSH key for postgres
  user:
    name: postgres
    generate_ssh_key: yes
    ssh_key_type: rsa
    ssh_key_bits: 4096
    force: no
  when: ansible_hostname == "node1"

- name: generate SSH key for barman
  user:
    name: barman
    shell: /bin/bash
    generate_ssh_key: yes
    ssh_key_type: rsa
    ssh_key_bits: 4096
    force: no
  when: ansible_hostname == "barman"

# postgres key -> barman
- name: fetch postgres public key
  shell: cat /var/lib/postgresql/.ssh/id_rsa.pub
  register: pg_ssh_key
  changed_when: false
  when: ansible_hostname == "node1"

- name: authorize postgres key on barman
  delegate_to: barman
  authorized_key:
    key: "{{ pg_ssh_key.stdout }}"
    comment: "node1-postgres"
    user: barman
  when: ansible_hostname == "node1"

# barman key -> postgres@node1
- name: fetch barman public key
  shell: cat /var/lib/barman/.ssh/id_rsa.pub
  register: barman_ssh_key
  changed_when: false
  when: ansible_hostname == "barman"

- name: authorize barman key on node1 postgres
  delegate_to: node1
  authorized_key:
    key: "{{ barman_ssh_key.stdout }}"
    comment: "barman"
    user: postgres
  when: ansible_hostname == "barman"

# --- Пользователь barman в PostgreSQL ---
- name: Create barman user
  become_user: postgres
  postgresql_user:
    name: barman
    password: '{{ barman_user_password }}'
    role_attr_flags: SUPERUSER
  when: ansible_hostname == "node1"

# --- pg_hba: barman ---
- name: Add barman permissions to pg_hba (node1)
  lineinfile:
    path: /etc/postgresql/14/main/pg_hba.conf
    line: "host    all           {{ barman_user }}    {{ barman_ip }}/32    scram-sha-256"
    insertafter: '^host    replication'
  when: ansible_hostname == "node1"

- name: Add barman replication permissions to pg_hba (node1)
  lineinfile:
    path: /etc/postgresql/14/main/pg_hba.conf
    line: "host    replication   {{ barman_user }}    {{ barman_ip }}/32    scram-sha-256"
    insertafter: '^host    replication'
  when: ansible_hostname == "node1"

# --- Перезапуск node1 ---
- name: restart postgresql on node1
  service:
    name: postgresql
    state: restarted
  when: ansible_hostname == "node1"

# --- Тестовая БД и таблица ---
- name: Create DB otus
  become_user: postgres
  postgresql_db:
    name: otus
    encoding: UTF-8
    template: template0
    state: present
  when: ansible_hostname == "node1"

- name: Create table test1 in otus
  become_user: postgres
  postgresql_table:
    db: otus
    name: test1
    state: present
  when: ansible_hostname == "node1"

# --- Конфиги barman ---
- name: copy .pgpass
  template:
    src: .pgpass.j2
    dest: /var/lib/barman/.pgpass
    owner: barman
    group: barman
    mode: '0600'
  when: ansible_hostname == "barman"

- name: copy barman.conf
  template:
    src: barman.conf.j2
    dest: /etc/barman.conf
    owner: barman
    group: barman
    mode: '0644'
  when: ansible_hostname == "barman"

- name: copy node1.conf
  template:
    src: node1.conf.j2
    dest: /etc/barman.d/node1.conf
    owner: barman
    group: barman
    mode: '0644'
  when: ansible_hostname == "barman"

- name: barman switch-wal
  become_user: barman
  shell: barman switch-wal node1
  when: ansible_hostname == "barman"

- name: barman cron
  become_user: barman
  shell: barman cron
  when: ansible_hostname == "barman"
```

#### На этом настройка бекапа с помощью Ansible завершена.

## Проверка репликации и резервного копирования

### Репликация

Создадим базу `pg_test` на хосте `node1` и проверим что она появилась на хосте `node2`
**node1**
```bash
root@node1:~# sudo -u postgres psql -c "select * from pg_stat_replication;"
could not change directory to "/root": Permission denied
root@node1:~# psql
psql: error: connection to server on socket "/var/run/postgresql/.s.PGSQL.5432" failed: FATAL:  role "root" does not exist
root@node1:~# sudo -u postgres psql
could not change directory to "/root": Permission denied
psql (14.25 (Ubuntu 14.25-0ubuntu0.22.04.2))
Type "help" for help.

postgres=# CREATE DATABASE pg_test;
CREATE DATABASE
postgres=# \l
                              List of databases
   Name    |  Owner   | Encoding | Collate |  Ctype  |   Access privileges   
-----------+----------+----------+---------+---------+-----------------------
 otus      | postgres | UTF8     | C.UTF-8 | C.UTF-8 | 
 pg_test   | postgres | UTF8     | C.UTF-8 | C.UTF-8 | 
 postgres  | postgres | UTF8     | C.UTF-8 | C.UTF-8 | 
 template0 | postgres | UTF8     | C.UTF-8 | C.UTF-8 | =c/postgres          +
           |          |          |         |         | postgres=CTc/postgres
 template1 | postgres | UTF8     | C.UTF-8 | C.UTF-8 | =c/postgres          +
           |          |          |         |         | postgres=CTc/postgres
(5 rows)

```

**node2**
```bash
root@node2:~# sudo -u postgres psql
could not change directory to "/root": Permission denied
psql (14.25 (Ubuntu 14.25-0ubuntu0.22.04.2))
Type "help" for help.

postgres=# \l
                              List of databases
   Name    |  Owner   | Encoding | Collate |  Ctype  |   Access privileges   
-----------+----------+----------+---------+---------+-----------------------
 otus      | postgres | UTF8     | C.UTF-8 | C.UTF-8 | 
 pg_test   | postgres | UTF8     | C.UTF-8 | C.UTF-8 | 
 postgres  | postgres | UTF8     | C.UTF-8 | C.UTF-8 | 
 template0 | postgres | UTF8     | C.UTF-8 | C.UTF-8 | =c/postgres          +
           |          |          |         |         | postgres=CTc/postgres
 template1 | postgres | UTF8     | C.UTF-8 | C.UTF-8 | =c/postgres          +
           |          |          |         |         | postgres=CTc/postgres
(5 rows)
```

Видим что база появилась на `node2`

Также можно проверить репликацию другим способом: 
На хосте node1 в psql вводим команду: 
```sql
select * from pg_stat_replication;
```
На хосте node2 в psql вводим команду: 
```sql
select * from pg_stat_wal_receiver;
```
Вывод обеих команд должен быть не пустым. 

### Резервное копирование

#### Принудительно переключаем WAL на главном узле

На `node1` выполним:

```sql
SELECT pg_switch_wal();
```
Или выполним на `barman`:

```bash
sudo -u barman barman switch-wal --force --archive node1
```
#### Запустим обработку архивации

```bash
sudo -u barman barman cron
```

Или вручную обработаем WAL:

```bash
sudo -u barman barman archive-wal node1
```
#### Проверяем

```bash
sudo -u barman barman check node1
```
После того как WAL archive покажет OK, можно запускать резервное копирование.


```bash
root@barman:~# sudo -u barman barman check node1                                                                                                                                        
Server node1:                                                                                                                                                                           
        WAL archive: FAILED (please make sure WAL shipping is setup)                                                                                                                    
        PostgreSQL: OK                                                                                                                                                                  
        superuser or standard user with backup privileges: OK                                                                                                                           
        PostgreSQL streaming: OK                                                                                                                                                        
        wal_level: OK                                                                                                                                                                   
        replication slot: OK                                                                                                                                                            
        directories: OK                                                                                                                                                                 
        retention policy settings: OK                                                                                                                                                   
        backup maximum age: FAILED (interval provided: 4 days, latest backup age: No available backups)                                                                                 
        backup minimum size: OK (0 B)                                                                                                                                                   
        wal maximum age: OK (no last_wal_maximum_age provided)                                                                                                                          
        wal size: OK (0 B)                                                                                                                                                              
        compression settings: OK                                                                                                                                                        
        failed backups: OK (there are 0 failed backups)                                                                                                                                 
        minimum redundancy requirements: FAILED (have 0 backups, expected at least 1)                                                                                                   
        pg_basebackup: OK                                                                                                                                                               
        pg_basebackup compatible: OK                                                                                                                                                    
        pg_basebackup supports tablespaces mapping: OK                                                                                                                                  
        systemid coherence: OK (no system Id stored on disk)                                                                                                                            
        pg_receivexlog: OK                                                                                                                                                              
        pg_receivexlog compatible: OK                                                                                                                                                   
        receive-wal running: OK                                                                                                                                                         
        archiver errors: OK                   
root@barman:~# sudo -u barman barman backup node1                                                                                                                                       
ERROR: Impossible to start the backup. Check the log for more details, or run 'barman check node1'                                                                                      
root@barman:~# sudo -u barman barman switch-wal --force --archive node1                     
The WAL file 000000010000000000000004 has been closed on server 'node1'                     
Waiting for the WAL file 000000010000000000000004 from server 'node1' (max: 30 seconds)                                                                                                 
Processing xlog segments from streaming for node1                                                                                                                                       
        000000010000000000000004                                                            
root@barman:~# sudo -u barman barman archive-wal node1                                      
Processing xlog segments from streaming for node1                                           
        no file found
root@barman:~# sudo -u barman barman cron                                                   
Starting WAL archiving for server node1                                                     
root@barman:~# sudo -u barman barman check node1                                            
Server node1:                                 
        PostgreSQL: OK                        
        superuser or standard user with backup privileges: OK                               
        PostgreSQL streaming: OK              
        wal_level: OK                         
        replication slot: OK                  
        directories: OK                       
        retention policy settings: OK                                                       
        backup maximum age: FAILED (interval provided: 4 days, latest backup age: No available backups)                                                                                 
        backup minimum size: OK (0 B)                                                       
        wal maximum age: OK (no last_wal_maximum_age provided)                              
        wal size: OK (0 B)                    
        compression settings: OK              
        failed backups: OK (there are 0 failed backups)                                     
        minimum redundancy requirements: FAILED (have 0 backups, expected at least 1)                                                                                                   
        pg_basebackup: OK                     
        pg_basebackup compatible: OK          
        pg_basebackup supports tablespaces mapping: OK                                      
        systemid coherence: OK (no system Id stored on disk)                                
        pg_receivexlog: OK                    
        pg_receivexlog compatible: OK                                                       
        receive-wal running: OK               
        archiver errors: OK                   
root@barman:~# sudo -u barman barman backup node1                                                                                                                                       
Starting backup using postgres method for server node1 in /var/lib/barman/node1/base/20261230T062938                                                                                    
Backup start at LSN: 0/5000060 (000000010000000000000005, 00000060)                         
Starting backup copy via pg_basebackup for 20261230T062938                                  
WARNING: pg_basebackup does not copy the PostgreSQL configuration files that reside outside PGDATA. Please manually backup the following files:                                         
        /etc/postgresql/14/main/postgresql.conf                                             
        /etc/postgresql/14/main/pg_hba.conf                                                 
        /etc/postgresql/14/main/pg_ident.conf                                               

Copy done (time: less than one second)                                                      
Finalising the backup.                        
This is the first backup for server node1                                                   
WAL segments preceding the current backup have been found:                                  
        000000010000000000000004 from server node1 has been removed                         
Backup size: 33.8 MiB
Backup end at LSN: 0/7000000 (000000010000000000000006, 00000000)                           
Backup completed (start time: 2026-12-30 06:29:38.921592, elapsed time: less than one second)                                                                                           
Processing xlog segments from streaming for node1                                           
        000000010000000000000005              
        000000010000000000000006              
root@barman:~# 
```

#### Попробуем сделать копию на хосте `barman` затем удалить базу на `node1` , потом восстановим копию на `node1` удоставеримся что база вернулась на место.

##### Делаем копию на `barman`

```bash
root@barman:~# barman backup node1                                                                                                                                                      
Starting backup using postgres method for server node1 in /var/lib/barman/node1/base/20261230T195722                                                                                    
Backup start at LSN: 0/7000C70 (000000010000000000000007, 00000C70)                                                                                                                     
Starting backup copy via pg_basebackup for 20261230T195722                                                                                                                              
WARNING: pg_basebackup does not copy the PostgreSQL configuration files that reside outside PGDATA. Please manually backup the following files:                                         
        /etc/postgresql/14/main/postgresql.conf                                                                                                                                         
        /etc/postgresql/14/main/pg_hba.conf                                                                                                                                             
        /etc/postgresql/14/main/pg_ident.conf                                                                                                                                           
                                                                                                                                                                                        
Copy done (time: less than one second)                                                                                                                                                  
Finalising the backup.                                                                                                                                                                  
Backup size: 42.1 MiB                                                                                                                                                                   
Backup end at LSN: 0/9000000 (000000010000000000000008, 00000000)                                                                                                                       
Backup completed (start time: 2026-12-30 19:57:22.144645, elapsed time: 1 second)                                                                                                       
Processing xlog segments from streaming for node1                                                                                                                                       
        000000010000000000000007                                                                                                                                                        
        000000010000000000000008
```

##### Переходим на `node1`, удаляем базу `otus` 
```bash
postgres=# \l                                                                               
                              List of databases                              
   Name    |  Owner   | Encoding | Collate |  Ctype  |   Access privileges   
-----------+----------+----------+---------+---------+-----------------------
 otus      | postgres | UTF8     | C.UTF-8 | C.UTF-8 | 
 pg_test   | postgres | UTF8     | C.UTF-8 | C.UTF-8 | 
 postgres  | postgres | UTF8     | C.UTF-8 | C.UTF-8 |            
 template0 | postgres | UTF8     | C.UTF-8 | C.UTF-8 | =c/postgres          +
           |          |          |         |         | postgres=CTc/postgres
 template1 | postgres | UTF8     | C.UTF-8 | C.UTF-8 | =c/postgres          +
           |          |          |         |         | postgres=CTc/postgres
(5 rows)
                                                                                            
postgres=# DROP DATABASE otus;
DROP DATABASE
postgres=# \l
                              List of databases
   Name    |  Owner   | Encoding | Collate |  Ctype  |   Access privileges   
-----------+----------+----------+---------+---------+-----------------------
 pg_test   | postgres | UTF8     | C.UTF-8 | C.UTF-8 | 
 postgres  | postgres | UTF8     | C.UTF-8 | C.UTF-8 | 
 template0 | postgres | UTF8     | C.UTF-8 | C.UTF-8 | =c/postgres          +
           |          |          |         |         | postgres=CTc/postgres
 template1 | postgres | UTF8     | C.UTF-8 | C.UTF-8 | =c/postgres          +
           |          |          |         |         | postgres=CTc/postgres
(4 rows)
```

##### Возвращаемся на `barman` и восстанавливаем копию.
```bash
root@barman:~# barman list-backup node1                                                                                                                                                 
node1 20261230T195722 - Wed Dec 30 16:57:23 2026 - Size: 42.1 MiB - WAL Size: 0 B
node1 20261230T062938 - Wed Dec 30 03:29:39 2026 - Size: 33.8 MiB - WAL Size: 33.0 KiB
root@barman:~# barman recover node1 20261230T062938 /var/lib/postgresql/14/main/ --remote-ssh-comman "ssh postgres@192.168.57.11"
Starting remote restore for server node1 using backup 20261230T062938
Destination directory: /var/lib/postgresql/14/main/
Remote command: ssh postgres@192.168.57.11
Using safe horizon time for smart rsync copy: 2026-12-30 03:29:38.923551-03:00
Copying the base backup.
Copying required WAL segments.
Generating archive status files
Identify dangerous settings in destination directory.

WARNING
The following configuration files have not been saved during backup, hence they have not been restored.
You need to manually restore them in order to start the recovered PostgreSQL instance:

    postgresql.conf
    pg_hba.conf
    pg_ident.conf

Recovery completed (start time: 2026-12-30 20:01:47.810655, elapsed time: 6 seconds)

Your PostgreSQL server has been successfully prepared for recovery!
```

##### Смотрим что на `node1` все вернулось на место:
```ad-info
Перед тем как проверять нужно обязательно перезапустить `postgresql`
```

```bash
root@node1:~# systemctl restart postgresql
root@node1:~# sudo -u postgres psql                                                          
could not change directory to "/root": Permission denied
psql (14.25 (Ubuntu 14.25-0ubuntu0.22.04.2))
Type "help" for help.

postgres=# \l
                              List of databases
   Name    |  Owner   | Encoding | Collate |  Ctype  |   Access privileges   
-----------+----------+----------+---------+---------+-----------------------
 otus      | postgres | UTF8     | C.UTF-8 | C.UTF-8 | 
 pg_test   | postgres | UTF8     | C.UTF-8 | C.UTF-8 | 
 postgres  | postgres | UTF8     | C.UTF-8 | C.UTF-8 | 
 template0 | postgres | UTF8     | C.UTF-8 | C.UTF-8 | =c/postgres          +
           |          |          |         |         | postgres=CTc/postgres
 template1 | postgres | UTF8     | C.UTF-8 | C.UTF-8 | =c/postgres          +
           |          |          |         |         | postgres=CTc/postgres
(5 rows)
```
# Готово

Получившееся дерево файлов и каталогов:
```bash
.                                                                                
├── ansible      
│   ├── hosts           
│   ├── install_barman
│   │   ├── defaults          
│   │   │   └── main.yml          
│   │   ├── files
│   │   ├── handlers     
│   │   │   └── main.yml
│   │   ├── meta
│   │   │   └── main.yml
│   │   ├── README.md
│   │   ├── tasks
│   │   │   └── main.yml
│   │   ├── templates   
│   │   │   ├── barman.conf.j2                                        
│   │   │   └── node1.conf.j2
│   │   ├── tests
│   │   │   ├── inventory
│   │   │   └── test.yml
│   │   └── vars
│   │       └── main.yml
│   ├── install_postgres
│   │   ├── defaults
│   │   │   └── main.yml
│   │   ├── files
│   │   ├── handlers
│   │   │   └── main.yml
│   │   ├── meta
│   │   │   └── main.yml
│   │   ├── README.md
│   │   ├── tasks
│   │   │   └── main.yml
│   │   ├── templates
│   │   ├── tests
│   │   │   ├── inventory
│   │   │   └── test.yml
│   │   └── vars
│   │       └── main.yml
│   ├── postgres_replication
│   │   ├── defaults
│   │   │   └── main.yml
│   │   ├── files
│   │   ├── handlers
│   │   │   └── main.yml
│   │   ├── meta
│   │   │   └── main.yml
│   │   ├── README.md
│   │   ├── tasks
│   │   │   └── main.yml
│   │   ├── templates
│   │   │   ├── pg_hba.conf.j2
│   │   │   └── postgresql.conf.j2
│   │   ├── tests
│   │   │   ├── inventory
│   │   │   └── test.yml
│   │   └── vars
│   │       └── main.yml
│   └── provision.yml
└── vagrantfile

29 directories, 31 files
```
