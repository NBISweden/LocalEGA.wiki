Table of Contents
- [Default Configuration file](#default-configuration-file)
- [Environment Variables](#environment-variables)
  - [LocalEGA](#localega)
  - [CEGA](#cega)
  - [Other Variables](#other-variables)

## Default Configuration File

```
[DEFAULT]
# log = /path/to/logger.yml or keyword (like 'default', 'debug', 'logstash', 'silent' or 'logger')
log = nope

[ingestion]
path = /ega/inbox/%(user_id)s
staging = /ega/staging

#decrypt_cmd = gpg --decrypt %(file)s
decrypt_cmd = python -u -m lega.openpgp %(file)s

[vault]
path = /ega/vault

## Connecting to Local Broker
[broker]
enable_ssl = no
host = ega_mq
port = 5672
username = guest
password = guest
vhost = /
connection_attempts = 2
heartbeat = 0

[postgres]
host = localhost
port = 5432
user = admin
password = secret
db = lega
try = 1
try_interval = 1

[keyserver]
endpoint_pgp = https://ega-keys/retrieve/pgp/%s
endpoint_rsa = https://ega-keys/active/rsa
ssl_certfile = /etc/ega/ssl.cert
ssl_keyfile = /etc/ega/ssl.key
host = 0.0.0.0
port = 443
health_endpoint = /health
# for now we default it to health endpoint until we provide an /info or status endpoint
status_endpoint = /health

[eureka]
endpoint = http://localhost:8761 # The port for Spring Eureka server is 8761
interval = 20 # in seconds
```

## Environment Variables

### LocalEGA

| Variable                     | Default Value                      | Description                |
|------------------------------|------------------------------------|----------------------------|
| `DB_INSTANCE`                | `ega-db`                             | used by Postgres and Inbox |
| `MQ_INSTANCE`                | `ega-mq`                             | used by Worker and Vault   |
| `KEYSERVER_INSTANCE`         | `ega-keys`                           | used by Worker             |
| `INGESTION_PATH`             | `/ega/inbox/%(user_id)s`             |                            |
| `INGESTION_STAGING`          | `/ega/staging`                       |                            |
| `INGESTION_DECRYPT_CMD`      | `python -u -m lega.openpgp %(file)s` |                            |
| `VAULT_PATH`                 | `/ega/vault`                         |                            |
| `BROKER_ENABLE_SSL`          | `no`                                 |                            |
| `BROKER_HOST`                | `ega_mq`                             |                            |
| `BROKER_PORT`                | `5672`                               |                            |
| `BROKER_USERNAME`            |                                      |                            |
| `BROKER_PASSWORD`            |                                      |                            |
| `BROKER_VHOST`               | `/`                                  |                            |
| `BROKER_HEARTBEAT`           | `0`                                  |                            |
| `BROKER_CONNECTION_ATTEMPTS` | `2`                                  |                            |
| `POSTGRES_HOST`              | `localhost`                          |                            |
| `POSTGRES_PORT`              | `5432`                               |                            |
| `POSTGRES_USER`              |                                      |                            |
| `POSTGRES_PASSWORD`          |                                      |                            |
| `POSTGRES_DB`                | `lega`                               |                            |
| `POSTGRES_TRY`               | `1`                                  |                            |
| `POSTGRES_TRY_INTERVAL`      | `1`                                  |                            |
| `KEYSERVER_ENDPOINT_PGP`     | `https://ega-keys/retrieve/pgp/%s`   |                            |
| `KEYSERVER_ENDPOINT_RSA`     | `https://ega-keys/active/rsa`        |                            |
| `KEYSERVER_SSL_CERTFILE`     | `/etc/ega/ssl.cert`                  |                            |
| `KEYSERVER_SSL_KEYFILE`      | `/etc/ega/ssl.key`                   |                            |
| `KEYSERVER_HOST`             | `0.0.0.0`                            |                            |
| `KEYSERVER_PORT`             | `443`                                |                            |
| `KEYSERVER_HEALTH_ENDPOINT`  | `/health`                            |                            |
| `KEYSERVER_STATUS_ENDPOINT`  | `/health`                            |                            |
| `EUREKA_ENDPOINT`            | `http://localhost:8761`              |                            |
| `EUREKA_INTERVAL`            | `20`                                 |                            |

### CEGA

| Variable                    | Description                                                           |
|-----------------------------|-----------------------------------------------------------------------|
| `CEGA_MQ_USER`              | User used by LocalEGA instance to identify at the CEGA Message Broker |
| `CEGA_MQ_PASSWORD`          |                                                                       |
| `CEGA_REST_PASSWORD`        | Currently used in the form `CEGA_REST_{INSTANCE}_PASSWORD`            |
| `CEGA_ENDPOINT`             |                                                                       |
| `CEGA_ENDPOINT_CREDS`       |                                                                       |
| `CEGA_ENDPOINT_JSON_PASSWD` |                                                                       |
| `CEGA_ENDPOINT_JSON_PUBKEY` |                                                                       |

### Other Variables

| Variable                    | Description                                                           |
|-----------------------------|-----------------------------------------------------------------------|
| `PGP_PASSPHRASE`            |                                                                       |
| `PGP_NAME`                  |                                                                       |
| `PGP_COMMENT`               |                                                                       |
| `PGP_EMAIL`                 |                                                                       |
| `SSL_SUBJ`                  |                                                                       |
| `MINIO_ACCESS_KEY`          |                                                                       |
| `MINIO_SECRET_KEY`          |                                                                       |
| `DOCKER_PORT_inbox`         |                                                                       |
| `DOCKER_PORT_mq`            |                                                                       |
| `DOCKER_PORT_minio`         |                                                                       |
| `DOCKER_PORT_kibana`        |                                                                       |
```