# Docker Compose lab for Hadoop, Spark and Hive

I use this lab to bring up a small data platform locally and check each service independently.

| Component | Role |
| --- | --- |
| HDFS and YARN | Store files and manage cluster resources |
| Hive and PostgreSQL | Query tables and keep their metadata |
| Kafka and ZooKeeper | Run a local message broker |
| Spark | Run distributed processing jobs |
| Airflow | Schedule tasks and inspect runs |
| MySQL and Sqoop | Test relational data imports |

This is an isolated coursework environment. The configuration contains public lab passwords. Never reuse them on a real system. The original Compose file publishes ports on all host interfaces. Use an isolated environment and keep the services off public networks.

## First start

Run these commands from the repository root with Docker Compose v2 or newer. Stop any other lab using the same ports first, including the weather project.

```bash
docker compose config --quiet
docker compose up -d namenode datanode hive-metastore-postgresql postgres-airflow hive-hdfs-init hive-schema-init
docker compose ps -a
docker compose logs --tail 30 hive-hdfs-init hive-schema-init
```

Wait for both initialization jobs to exit successfully. If either fails, inspect the logs before continuing.

```bash
docker compose up -d
docker compose ps -a
docker compose logs --tail 50 hive-metastore hive-server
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
- Kafka broker (inside the Compose network): kafka:29092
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

## Stopping and troubleshooting

Use `docker compose stop` to pause services and `docker compose start` to resume them. The bind mounts under `data/` contain local state. Back up that directory before changing storage settings.

If the metastore fails, inspect `docker compose logs hive-metastore-postgresql hive-schema-init` and check permissions on the PostgreSQL data directory. For HDFS startup issues, check `docker compose logs namenode datanode hive-hdfs-init`. Keep existing database files intact while diagnosing startup problems.
