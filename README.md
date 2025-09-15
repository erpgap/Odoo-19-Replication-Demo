# Test Odoo db_replica setup

## Youtube Video

https://youtu.be/4Z3lQfl-KNY

## Create cluster

```bash
docker compose down -v && docker compose up -d && docker compose logs -f
```

## Create user that will run the Odoo instance (DD)

```bash
PGPASSWORD=postgres psql -h 127.0.0.1 -p 5433 -U postgres -d postgres -c "CREATE ROLE dd LOGIN PASSWORD 'dd' CREATEDB CREATEROLE;"
```

## Run Odoo

On your local/docker host, just use this odoo.conf

```bash
odoo-bin -c odoo.conf
```

## Check replica

```bash
PGPASSWORD=dd  psql -h 127.0.0.1 -p 5434 -U dd -d v19_test_cluster -c "SELECT id, login FROM res_users;"
```
