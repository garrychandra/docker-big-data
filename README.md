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
- ResourceManager UI: http://localhost:8088
- Spark Master UI: http://localhost:8080
- Spark Worker UI: http://localhost:8081
- Airflow UI: http://localhost:8090

## Notes

- Runtime data under `data/` is ignored by Git.
- If Hive startup ever races HDFS, re-run:

```bash
docker compose up -d --force-recreate hive-hdfs-init hive-metastore hive-server
```
