# Docker Big Data Stack Runbook

This project runs Hadoop (HDFS/YARN), Hive, Kafka, Spark, Airflow, MySQL, and Sqoop using Docker Compose.

## Must-Have Files

These files are required to bring the stack up reliably:

- `docker-compose.yml`
- `config/hadoop/core-site.xml`
- `config/hadoop/hadoop.env`
- `config/hive/hive-site.xml`

## Start The Stack

From the project root:

```bash
docker compose up -d
```

## Fresh Start Guide (New Clone)

Use this when running the project for the first time in a new directory.

1. Start from project root and make sure old containers are gone:

```bash
docker compose down
```

2. Clean metastore and Airflow Postgres data folders for a true first boot.
This resets local metadata state:

```powershell
Remove-Item -Recurse -Force .\data\postgres\* -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force .\data\airflow\postgres\* -ErrorAction SilentlyContinue
```

3. Start core dependencies first:

```bash
docker compose up -d namenode datanode hive-metastore-postgresql postgres-airflow hive-hdfs-init hive-schema-init
```

4. Start Hive services and then the rest of the stack:

```bash
docker compose up -d hive-metastore hive-server
docker compose up -d
```

5. Verify:

```bash
docker compose ps
docker logs --tail 80 hive-metastore
docker logs --tail 80 hive-server
```

## Quick Health Checks

```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
docker inspect -f "{{.State.Status}} {{.State.Health.Status}}" namenode
docker inspect -f "{{.State.Status}} {{.State.Health.Status}}" resourcemanager
```

## Hive Check

Use HiveServer2 on port 10000:

```bash
docker exec -it hive-server /opt/hive/bin/beeline -u "jdbc:hive2://localhost:10000/default" -n hive -e "show databases;"
```

## Useful Service URLs

- NameNode UI: http://localhost:9870
- DataNode UI: http://localhost:9864
- ResourceManager UI: http://localhost:8088
- NodeManager UI: http://localhost:8042
- Job History UI: http://localhost:8188
- HiveServer2 Web UI: http://localhost:10002
- Spark Master UI: http://localhost:8080
- Spark Worker UI: http://localhost:8081
- Airflow UI: http://localhost:8090
- Kafka broker (client TCP endpoint): localhost:9092
- Kafka broker (internal TCP endpoint): localhost:29092
- MySQL (for Sqoop source DB, TCP endpoint): localhost:3306

## Kafka and Sqoop Checks (No Web UI)

Kafka and Sqoop do not expose browser dashboards in this stack by default.

Check Kafka topics:

```bash
docker exec -it kafka kafka-topics --bootstrap-server localhost:9092 --list
```

Check Sqoop installation:

```bash
docker exec -it sqoop sqoop version
```

Optional Sqoop source connectivity check:

```bash
docker exec -it sqoop bash -lc "sqoop list-databases --connect jdbc:mysql://mysql:3306 --username sqoop --password sqoop123"
```

## Notes

- Runtime data under `data/` is ignored by Git.
- If `hive-metastore-postgresql` restarts with `initdb: directory "/var/lib/postgresql/data" exists but is not empty`, clean `data/postgres` and start again.
- Hive schema init now runs automatically via `hive-schema-init` during startup.
- If Hive startup ever races HDFS, re-run:

```bash
docker compose up -d --force-recreate hive-hdfs-init hive-metastore hive-server
```
