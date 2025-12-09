# Kafka 3-Broker Cluster Setup

A fully configured Apache Kafka cluster with 3 brokers running in Docker containers using KRaft mode (no ZooKeeper required).

## Prerequisites

Before running this cluster, ensure you have:

1. **Docker Desktop** installed and running
   - Download: https://www.docker.com/products/docker-desktop
   - Minimum version: Docker 20.10+

2. **Docker Compose** (included with Docker Desktop)
   - Verify: `docker-compose --version`

3. **Available Ports**: 9092, 9093, 9094
   - These must be free on your system

---

## Quick Start

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd Kafka-cluster
```

### 2. Start the Cluster
```bash
docker-compose up -d
```

Wait 15-20 seconds for all brokers to start.

### 3. Verify Cluster is Running
```bash
docker ps --filter "name=kafka-broker"
```

You should see 3 containers running:
- kafka-broker-1
- kafka-broker-2
- kafka-broker-3

### 4. Test the Cluster

**Send a test message:**
```bash
echo "Hello from my machine!" | docker exec -i kafka-broker-1 /opt/kafka/bin/kafka-console-producer.sh --topic demo-topic --bootstrap-server kafka-1:29092
```

**Receive the message:**
```bash
docker exec kafka-broker-2 /opt/kafka/bin/kafka-console-consumer.sh --topic demo-topic --bootstrap-server kafka-2:29093 --from-beginning --max-messages 1
```

If you see your message, **it's working!** ✅

---

## Usage

### Interactive Producer (Terminal 1)
```bash
docker exec -it kafka-broker-1 /opt/kafka/bin/kafka-console-producer.sh --topic demo-topic --bootstrap-server kafka-1:29092
```
Type messages and press Enter to send them.

### Interactive Consumer (Terminal 2)
```bash
docker exec -it kafka-broker-2 /opt/kafka/bin/kafka-console-consumer.sh --topic demo-topic --bootstrap-server kafka-2:29093
```
Messages will appear here in real-time.

Press `Ctrl+C` to exit.

---

## Stop the Cluster

```bash
docker-compose down
```

To remove all data volumes as well:
```bash
docker-compose down -v
```

---

## Troubleshooting

### Port Already in Use
If you get "port already in use" errors:

**On Mac/Linux:**
```bash
lsof -ti:9092,9093,9094 | xargs kill -9
pkill -9 -f kafka
```

**On Windows (PowerShell):**
```powershell
Get-Process -Name java | Stop-Process -Force
```

Then restart: `docker-compose up -d`

### Docker Not Running
Make sure Docker Desktop is running. Look for the Docker icon in your system tray/menu bar.

### Brokers Not Starting
Check logs:
```bash
docker logs kafka-broker-1
docker logs kafka-broker-2
docker logs kafka-broker-3
```

### Still Having Issues?
1. Stop everything: `docker-compose down -v`
2. Restart Docker Desktop
3. Start fresh: `docker-compose up -d`

---

## Cluster Details

- **Brokers**: 3 (kafka-broker-1, kafka-broker-2, kafka-broker-3)
- **Mode**: KRaft (no ZooKeeper)
- **Replication Factor**: 3
- **Ports**:
  - Broker 1: localhost:9092
  - Broker 2: localhost:9093
  - Broker 3: localhost:9094

---

## Advanced Commands

See [DEMO_COMMANDS.md](DEMO_COMMANDS.md) for more commands including:
- Creating/deleting topics
- Viewing cluster status
- Managing consumer groups
- Reading broker logs

---

## Architecture

```
Producer → Broker 1 (port 9092)
              ↓
         [Replication across 3 brokers]
              ↓
         Broker 2 (port 9093) → Consumer
```

Messages sent to any broker are automatically replicated across all 3 brokers for fault tolerance.

---

## What to Commit to Git

Include these files:
- ✅ `docker-compose.yml`
- ✅ `README.md`
- ✅ `DEMO_COMMANDS.md`
- ✅ `.gitignore` (see below)

**DO NOT commit:**
- ❌ Kafka data directories
- ❌ Log files
- ❌ Downloaded Kafka binaries

---

## Notes

- First run will download Docker images (~800MB)
- Each broker uses ~1GB RAM
- Data is persisted in Docker volumes
- Use `docker-compose down -v` to reset everything

---

**Created by**: [Your Name]
**Date**: December 2025
**Kafka Version**: 4.1.1
