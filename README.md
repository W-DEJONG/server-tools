# Server tools

This package contains scripts for installing and maintaining Debian web servers.

Supported Debian releases: **12 (bookworm)** and **13 (trixie)**.

Laravel Forge servers on Ubuntu 22.04 or 24.04 can send logs to an existing monitoring server. Install this package there and run `server-tool install alloy --forge`. Later updates are `server-tool self-update`. The API key file is the one written on the monitoring server at `/etc/server-tool/monitoring-api.key`.

The entry command is `server-tool`.

Usage:
```shell
# Basic command
server-tool <command> [-y]

# Command help (no root required)
server-tool
server-tool help
server-tool help <command>
server-tool help app-structure
server-tool help install
server-tool help install <package>

# Skip confirmation prompts
server-tool <command> -y

# Self maintenance
server-tool self-install
server-tool self-update

# Initial server configuration
server-tool init-server
server-tool init-server -y

# Install application packages
server-tool install <package> [<version> ...] [<package> ...] [-y]

# Available packages
server-tool install nginx
server-tool install php
server-tool install php -y 8.4 8.5
server-tool update-php
server-tool update-php -y
server-tool check-php-upload-progress --check
server-tool check-php-upload-progress
server-tool check-php-upload-progress -y
server-tool check-default-host --check
server-tool check-default-host
server-tool check-default-host -y
server-tool install npm
server-tool install npm -y 24
server-tool install npm -y 22 24
# node/npm/npx follow .nvmrc (major); without it, the highest installed LTS is used
server-tool install cachetool
server-tool install composer
server-tool install composer --version 2.8.12
server-tool install composer -y
server-tool install mariadb-server
server-tool install mariadb-client
server-tool install mysql
server-tool install mysql-client
server-tool install postgresql
server-tool install postgresql -y 17 18
server-tool install memcached
server-tool install redis
server-tool install mongodb
server-tool install docker
server-tool install meilisearch
# k6 v0.55.0 with the AMQP module, installed as /usr/local/bin/k6-amqp
server-tool install k6
server-tool install k6 -y
server-tool install monitoring -d grafana.example.com -e admin@example.com
server-tool install monitoring -d grafana.example.com -e admin@example.com -y
server-tool install alloy --url https://grafana.example.com --api-key-file /root/monitoring-api.key
server-tool install alloy --url https://grafana.example.com --api-key-file /root/monitoring-api.key -y
# Alloy also discovers Docker container logs when Docker is installed (alloy joins the docker group).
# Laravel Forge on Ubuntu 22.04 or 24.04. Copy the monitoring API key onto that server first.
server-tool install alloy --url https://grafana.example.com --api-key-file /root/monitoring-api.key --forge
server-tool install alloy --url https://grafana.example.com --api-key-file /root/monitoring-api.key --forge -y
# On the monitoring server itself (reads /etc/server-tool/monitoring.conf)
server-tool install alloy --monitoring
server-tool install alloy --monitoring -y
server-tool update-grafana
server-tool update-grafana -y
server-tool update-monitoring
server-tool update-monitoring -y
server-tool update-probes
server-tool update-probes -y
# Upgrade the Meilisearch data to the installed engine version (backs up first)
server-tool upgrade-meilisearch
server-tool upgrade-meilisearch -y
# Start Meilisearch with an empty database instead (reindex afterwards)
server-tool upgrade-meilisearch --reset -y
server-tool install aws
server-tool install aws my-backups
server-tool install aws my-backups -y
server-tool install postgresql redis php 8.4 -y

# Install web application users and folders
server-tool create-user <username> [-p <php-version>] [-y]
server-tool create-sudo-user <username> [-k <ssh-public-key-or-file>] [--no-password] [-y]
server-tool show-ssh-key <username>
server-tool delete-user <username> [-y]
server-tool create-app <username> <application> [-u] [-d <db_name>] [-t pgsql|mysql] [--host <host>] [--port <port>] [--admin-user <user>] [--admin-password <password>] [--user-host <mysql-user-host>] [-p <php-version>] [--nginx strict|legacy] [--http-port <port>] [-y]
server-tool create-app testdev demo -u -d mijnapp -p 8.4 -y
server-tool create-app testdev demo -u -d mijnapp -t mysql -y
server-tool create-app testdev demo -d mijnapp -t mysql --host db.internal --admin-user root -y
server-tool create-app testdev demo -d mijnapp -t pgsql --host db.internal --admin-user postgres -y
server-tool create-app testdev demo --nginx legacy -y
server-tool create-app testdev demo --http-port 8080 -y
server-tool list-apps
server-tool list-apps -v
server-tool status
server-tool delete-app <username> <application> [-y]
server-tool rename-app <username> <application> <new_name> [--keep-domain] [-y]
server-tool switch-php <username> <application> [-p <php-version>] [-y]
server-tool switch-nginx <username> <application> [-m strict|legacy] [-y]
server-tool switch-nginx testdev demo -m strict -y
server-tool switch-nginx testdev demo -m legacy -y
server-tool enable-ssl <username> <application> [-d <domain>] [-e <email>] [--self-signed] [--renew] [-y]
server-tool add-domain <username> <application> <domain> [-y]
server-tool list-domains <username> <application>
server-tool remove-domain <username> <application> <domain> [-y]
server-tool add-redirect <username> <application> <from> <to> [-y]
server-tool add-redirect <username> <application> --www <apex> [-y]
server-tool add-redirect <username> <application> --to-www <apex> [-y]
server-tool list-redirects <username> <application>
server-tool remove-redirect <username> <application> <from> [-y]
server-tool check-certbot-renew [-y]
server-tool enable-basic-auth <username> <application> <auth_user> [-r <realm>] [--except <path>] [-y]
server-tool enable-basic-auth testdev demo tester -r Staging --except /webhooks --except /up -y
server-tool toggle-basic-auth <username> <application> [-y]
server-tool toggle-basic-auth testdev demo -y
server-tool disable-ssh-password [-y]
server-tool create-horizon <username> <application> [-p <php-version>] [-n <numprocs>] [-y]
server-tool start-horizon <username> <application> [--restart] [-y]
server-tool stop-horizon <username> <application> [--disable] [-y]
server-tool list-horizons [<username> [<application>]]
server-tool create-queue <username> <application> [-p <php-version>] [-n <numprocs>] [-q <queue>] [-c <connection>] [--tries <n>] [--timeout <seconds>] [--sleep <seconds>] [-y]
server-tool start-queue <username> <application> [--restart] [-y]
server-tool stop-queue <username> <application> [--disable] [-y]
server-tool list-queues [<username> [<application>]]
server-tool list-jobs [<username> [<application>]]
server-tool apply-cron <username> <application> [-y]
server-tool enable-scheduler <username> <application> [-p <php-version>] [-y]
server-tool disable-scheduler <username> <application> [-y]
server-tool create-db <db_name> [-t pgsql|mysql] [--host <host>] [--port <port>] [--admin-user <user>] [--admin-password <password>] [--user-host <mysql-user-host>] [-y]
server-tool create-db mijnapp -t mysql --host db.internal --admin-user root
server-tool create-db mijnapp -t pgsql --host db.internal --admin-user postgres
# omit --admin-password to be prompted (like mysql -p)
server-tool dump-db <username> <application> [<target-folder>] [-y]
server-tool restore-db <username> <application> <file> [-y]
server-tool backup-app <username> <application> [-y]
server-tool backup-app testdev demo -y
server-tool backup-app <username> <application> --enable [-y]
server-tool backup-app <username> <application> --disable [-y]
server-tool test-backup [-y]
# /etc/server-tool/backup.conf is written by: server-tool install aws <bucket>
# S3_BUCKET=my-backups
# S3_REGION=eu-central-1
# SERVER_NAME=web-1
server-tool create-github-runner <url> <token> [-n <name>] [-l <labels>] [-u <username>] [-y]
server-tool create-github-runner https://github.com/my-org AAAA -n web-1 -l deploy -y
# Multiple isolated runners can share the same Linux user; use a unique name for each runner.
server-tool create-github-runner https://github.com/my-org BBBB -n web-2 -l test -u github-runner -y
server-tool list-github-runners [<username>]
server-tool list-github-runners github-runner
server-tool restart-github-runners [<name>] [-y]
server-tool restart-github-runners -y
server-tool restart-github-runners web-1 -y
server-tool delete-github-runner -n <name> [-u <username>] [-t <removal-token>] [-y]
server-tool delete-github-runner -n web-2 -u github-runner -t CCCC -y
```

Install:
```shell

# Clone and install server tools repo
cd /usr/local/lib
git clone git@github.com/W-DEJONG/server-tools
ln -s /usr/local/lib/server-tools/server-tool /usr/local/bin/server-tool
```

Testing with Docker:
```shell
# Start Debian 12 and 13 test servers (systemd, repo mounted live)
docker compose up -d --build

# Interactive shell on Debian 12 or 13
docker compose exec bookworm bash
docker compose exec trixie bash

# Inside the container, server-tool is on PATH
server-tool init-server -y
server-tool install php -y 8.5

# Automated smoke test
docker compose exec bookworm /usr/local/lib/server-tools/docker/smoke-test.sh
docker compose exec trixie /usr/local/lib/server-tools/docker/smoke-test.sh

docker compose down
```

Nginx in the test containers is published on `localhost:8080` (bookworm) and `localhost:8081` (trixie).
