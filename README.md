# dc-nextcloud
A docker-compose based repository to check deployment of Nextcloud Files and connectors (i.e. OnlyOffice, Euro Office, Collabora) with basic backend services (Redis, Postgresql).

These Nextcloud apps are installed by default during setup:
- [calendar](https://apps.nextcloud.com/apps/calendar)
- [spreed](https://apps.nextcloud.com/apps/spreed) (aka Nextcloud Talk - audio/video conferencing, web meetings and text chat)
- [deck](https://apps.nextcloud.com/apps/deck) (kanban style organization tool)
- [tasks](https://apps.nextcloud.com/apps/tasks)
- [forms](https://apps.nextcloud.com/apps/forms) (surveys, polls and questionnaires creation)
- [groupfolders](https://apps.nextcloud.com/apps/groupfolders)
- [user_ldap](https://apps.nextcloud.com/apps/user_ldap)

It integrates with OnlyOffice, Euro Office and Collabora Document Servers. The compose also includes a ZAP Proxy for vulnerability scanning, used also in the github acion for automatic security report generation.

## How to run the project (fast)

Initialize `.env` file, using the `make init-environment` command, then edit the file to set passwords and other credential values.

Add the following to the system `hosts` file:
```
127.0.0.1  nextcloud.local
```

Generate the (self-signed) certificates for nginx, using the `make create-certificates` command.

Launch `make start-onlyoffice` to run the docker compose project with Nextcloud and Onlyoffice (more options listed in the next section).

Log in the local Nextcloud instance using <https://nextcloud.local>, as `admin` or `test` user (both have `my-n3xtcl0u4` as password).


## Makefile options
- `make init-environment` initializes `.env` file, to be customized for technical passwords and secrets
- `make create-certificates` creates self signed certificates for https usage on nginx (run once then forget it)
- `make start-onlyoffice` starts docker compose with Nextcloud and OnlyOffice
- `make stop-onlyoffice` stops docker compose with Nextcloud and OnlyOffice
- `make reset-onlyoffice` deletes docker compose with Nextcloud and OnlyOffice (services, volumes and network)
- `make start-euro-office` starts docker compose with Nextcloud and Euro Office
- `make stop-euro-office` stops docker compose with Nextcloud and Euro Office
- `make reset-euro-office` deletes docker compose with Nextcloud and Euro Office (services, volumes and network)
- `make start-collabora` starts docker compose with Nextcloud and Collabora
- `make stop-collabora` stops docker compose with Nextcloud and Collabora
- `make reset-collabora` deletes docker compose with Nextcloud and Collabora (services, volumes and network)
- `make start` starts docker compose with Nextcloud only (no document server)
- `make stop` stops docker compose with Nextcloud only
- `make reset` deletes docker compose with Nextcloud only (services, volumes and network)
- `make clean` clears everything for any of the described solutions (OnlyOffice, Euro Office, Collabora)
- `make update` updates all the project docker images, currently useful to test latest releases


## Docker images references and versions:
- <https://hub.docker.com/_/nextcloud> 35
- <https://hub.docker.com/r/onlyoffice/documentserver> 10.0
- <https://github.com/Euro-Office/DocumentServer/releases> v9.3.10
- <https://hub.docker.com/r/collabora/code> 26.04.7.1.1 
- <https://hub.docker.com/_/redis> 8-alpine
- <https://hub.docker.com/_/postgres> 18
- <https://hub.docker.com/_/nginx> 1.31-alpine-slim
- <https://hub.docker.com/r/zaproxy/zap-stable> 2.17.1

## Inspiring references:
- <https://github.com/ONLYOFFICE/docker-onlyoffice-nextcloud>
- <https://www.heyvaldemar.com/install-nextcloud-with-onlyoffice-using-docker-compose/>
- <https://helpcenter.onlyoffice.com/installation/docs-nextcloud-proxy.aspx>
- <https://help.nextcloud.com/t/docker-nextcloud-onlyoffice-let-s-encrypt-nginx-samba-cron/113030>
- <https://github.com/Destripador/docker-nextcloud-onlyoffice>

## TODO List
- Integration with LDAP server for centralized users / group management (eg. using <https://hub.docker.com/r/osixia/openldap>) is under development
- Add a mail server for Nextcloud notifications (eg. using <https://hub.docker.com/r/mailserver/docker-mailserver/>)
