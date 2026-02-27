# RelayNet Kubernetes Operator

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28%2B-blue)](https://kubernetes.io/)

> Production-grade Kubernetes operator for RelayNet messaging infrastructure.

## Overview

The RelayNet Operator automates deployment, scaling, and management of RelayNet clusters on Kubernetes. Deploy enterprise messaging infrastructure with a single YAML manifest.

## Features

- **Automated Provisioning**: One-command cluster creation
- **Self-Healing**: Automatic pod recovery and rebalancing
- **Horizontal Scaling**: Scale based on CPU, memory, or message throughput
- **Rolling Updates**: Zero-downtime version upgrades
- **Backup & Restore**: Automated snapshots to S3/GCS/Azure Blob
- **Monitoring**: Built-in Prometheus metrics and Grafana dashboards

## Quick Start

### Prerequisites

- Kubernetes 1.28+
- kubectl configured
- cert-manager (for TLS)

### Installation

```bash
# Install operator
kubectl apply -f https://github.com/RelayNetIO/relaynet-operator/releases/latest/download/install.yaml

# Verify installation
kubectl wait --for=condition=ready pod -l app=relaynet-operator -n relaynet-system
```

### Create a Cluster

```yaml
apiVersion: relaynet.io/v1
kind: RelayNetCluster
metadata:
  name: production
  namespace: relaynet
spec:
  version: "1.2.0"
  replicas: 5
  resources:
    requests:
      memory: "4Gi"
      cpu: "2"
    limits:
      memory: "8Gi"
      cpu: "4"
  persistence:
    enabled: true
    storageClass: "fast-ssd"
    size: "100Gi"
  ingress:
    enabled: true
    tls: true
  monitoring:
    enabled: true
    prometheus: true
```

```bash
kubectl apply -f cluster.yaml

# Wait for cluster ready
kubectl wait --for=condition=ready relaynetcluster production -n relaynet
```

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                        │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              RelayNet Operator                         │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────┐       │  │
│  │  │ Watcher  │  │ Reconciler│  │ Helm Manager │       │  │
│  │  └──────────┘  └──────────┘  └──────────────┘       │  │
│  └───────────────────────────────────────────────────────┘  │
│                          │                                   │
│  ┌───────────────────────┼───────────────────────────────┐  │
│  │              RelayNet Namespace                        │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐           │  │
│  │  │  Node 1  │  │  Node 2  │  │  Node N  │           │  │
│  │  │  (Pod)   │  │  (Pod)   │  │  (Pod)   │           │  │
│  │  └──────────┘  └──────────┘  └──────────┘           │  │
│  │       │               │               │              │  │
│  │  ┌────┴────┐     ┌────┴────┐     ┌────┴────┐       │  │
│  │  │  PVC    │     │  PVC    │     │  PVC    │       │  │
│  │  └─────────┘     └─────────┘     └─────────┘       │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Custom Resources

### RelayNetCluster

Complete cluster specification with node configuration, persistence, and networking.

### RelayNetTopic

Declarative topic management:

```yaml
apiVersion: relaynet.io/v1
kind: RelayNetTopic
metadata:
  name: events
  namespace: relaynet
spec:
  clusterRef:
    name: production
  partitions: 12
  replicationFactor: 3
  retention:
    time: 168h
    size: 100Gi
```

### RelayNetUser

Authentication and authorization:

```yaml
apiVersion: relaynet.io/v1
kind: RelayNetUser
metadata:
  name: app-consumer
  namespace: relaynet
spec:
  clusterRef:
    name: production
  permissions:
    - topic: "events.*"
      operations: ["read"]
    - topic: "commands"
      operations: ["write"]
```

## Operations

### Scaling

```bash
# Scale to 7 nodes
kubectl patch relaynetcluster production -n relaynet --type merge -p '{"spec":{"replicas":7}}'

# Autoscale based on CPU
kubectl apply -f - <<EOF
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: relaynet-hpa
  namespace: relaynet
spec:
  scaleTargetRef:
    apiVersion: relaynet.io/v1
    kind: RelayNetCluster
    name: production
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
EOF
```

### Backup

```yaml
apiVersion: relaynet.io/v1
kind: RelayNetBackup
metadata:
  name: nightly
  namespace: relaynet
spec:
  clusterRef:
    name: production
  schedule: "0 2 * * *"
  retention: 30
  destination:
    s3:
      bucket: relaynet-backups
      region: us-east-1
```

## Monitoring

### Prometheus Metrics

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: relaynet
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: relaynet
  endpoints:
  - port: metrics
    interval: 15s
```

### Grafana Dashboard

Import dashboard ID `relaynet-operator` or apply:

```bash
kubectl apply -f https://raw.githubusercontent.com/RelayNetIO/relaynet-operator/main/grafana/dashboard.yaml
```

## Development

```bash
# Clone repository
git clone https://github.com/RelayNetIO/relaynet-operator.git
cd relaynet-operator

# Install dependencies
make deps

# Run locally
make run

# Run tests
make test

# Build image
make docker-build
```

## Documentation

- [Installation Guide](https://relaynet.io/docs/operator/installation)
- [Configuration Reference](https://relaynet.io/docs/operator/configuration)
- [Troubleshooting](https://relaynet.io/docs/operator/troubleshooting)

## License

Apache 2.0 - See [LICENSE](LICENSE)
