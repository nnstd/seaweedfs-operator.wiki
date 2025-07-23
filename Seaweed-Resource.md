# Seaweed Resource

The `Seaweed` resource is the main custom resource for managing SeaweedFS clusters in Kubernetes.

## Overview

The `Seaweed` resource allows you to declaratively manage SeaweedFS clusters with components like Master, Volume, Filer, and Admin UI. It provides comprehensive configuration options for deployment, scaling, and monitoring.

## API Reference

### SeaweedSpec

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `image` | string | No | - | Container image for SeaweedFS |
| `version` | string | No | - | SeaweedFS version |
| `metrics` | *MetricsSpec | No | - | Metrics configuration |
| `master` | *MasterSpec | No | - | Master server configuration |
| `volume` | *VolumeSpec | No | - | Volume server configuration |
| `filer` | *FilerSpec | No | - | Filer server configuration |
| `filerBackup` | *FilerBackupSpec | No | - | Filer backup configuration |
| `admin` | *AdminSpec | No | - | Admin UI configuration |
| `schedulerName` | string | No | - | Kubernetes scheduler name |
| `pvReclaimPolicy` | *corev1.PersistentVolumeReclaimPolicy | No | - | PV reclaim policy |
| `imagePullPolicy` | corev1.PullPolicy | No | - | Image pull policy |
| `imagePullSecrets` | []corev1.LocalObjectReference | No | - | Image pull secrets |
| `enablePVReclaim` | *bool | No | - | Enable PVC reclaim |
| `hostNetwork` | *bool | No | - | Enable host networking |
| `affinity` | *corev1.Affinity | No | - | Pod affinity rules |
| `nodeSelector` | map[string]string | No | - | Node selector |
| `annotations` | map[string]string | No | - | Pod annotations |
| `tolerations` | []corev1.Toleration | No | - | Pod tolerations |
| `statefulSetUpdateStrategy` | appsv1.StatefulSetUpdateStrategyType | No | - | StatefulSet update strategy |
| `storage` | *StorageSpec | No | - | Storage configuration |
| `hostSuffix` | *string | No | - | Host suffix for ingresses |

## Components

### MasterSpec
Configuration for SeaweedFS master servers:
- `replicas`: Number of master replicas (minimum 1)
- `service`: Service configuration
- `config`: Raw TOML configuration
- `metricsPort`: Prometheus metrics port
- `volumePreallocate`: Enable volume preallocation
- `volumeSizeLimitMB`: Volume size limit
- `garbageThreshold`: Garbage collection threshold
- `pulseSeconds`: Pulse interval
- `defaultReplication`: Default replication setting

### VolumeSpec
Configuration for SeaweedFS volume servers:
- `replicas`: Number of volume replicas (minimum 1)
- `service`: Service configuration
- `storageClassName`: Storage class for volumes
- `metricsPort`: Prometheus metrics port
- `compactionMBps`: Compaction speed
- `fileSizeLimitMB`: File size limit
- `fixJpgOrientation`: Fix JPEG orientation
- `idleTimeout`: Idle timeout
- `maxVolumeCounts`: Maximum volume counts
- `minFreeSpacePercent`: Minimum free space percentage

### FilerSpec
Configuration for SeaweedFS filer servers:
- `replicas`: Number of filer replicas (minimum 1)
- `service`: Service configuration
- `config`: Raw TOML configuration
- `metricsPort`: Prometheus metrics port
- `persistence`: Persistence configuration
- `maxMB`: Maximum file size
- `s3`: Enable S3 compatibility

### AdminSpec
Configuration for SeaweedFS admin UI:
- `replicas`: Number of admin replicas (minimum 1)
- `service`: Service configuration
- `port`: Admin server port (default: 23646)
- `masters`: Comma-separated master servers
- `dataDir`: Data directory
- `adminUser`: Admin username (default: "admin")
- `adminPassword`: Admin password
- `adminPasswordSecretRef`: Admin password secret reference
- `persistence`: Persistence configuration
- `tls`: TLS configuration

## Examples

### Basic SeaweedFS Cluster

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: Seaweed
metadata:
  name: basic-seaweed
  namespace: default
spec:
  version: "3.67"
  master:
    replicas: 1
  volume:
    replicas: 3
  filer:
    replicas: 1
    s3: true
```

### SeaweedFS with Admin UI

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: Seaweed
metadata:
  name: seaweed-with-admin
  namespace: default
spec:
  version: "3.67"
  master:
    replicas: 3
  volume:
    replicas: 5
  filer:
    replicas: 2
    s3: true
  admin:
    replicas: 1
    adminUser: "admin"
    adminPassword: "secret"
```

### SeaweedFS with Backup

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: Seaweed
metadata:
  name: seaweed-with-backup
  namespace: default
spec:
  version: "3.67"
  master:
    replicas: 3
  volume:
    replicas: 5
  filer:
    replicas: 2
    s3: true
  filerBackup:
    replicas: 1
    sink:
      s3:
        enabled: true
        region: "us-west-2"
        bucket: "seaweedfs-backup"
        directory: "backups"
```

## Usage

1. Create a SeaweedFS cluster:
   ```bash
   kubectl apply -f config/samples/seaweed_v1_seaweed.yaml
   ```

2. Check cluster status:
   ```bash
   kubectl get seaweed basic-seaweed
   ```

3. View detailed information:
   ```bash
   kubectl describe seaweed basic-seaweed
   ```

## Storage Configuration

### StorageSpec
- `storageClassName`: Storage class for all components
- `volumeServerDiskCount`: Number of disks per volume server

### PersistenceSpec
- `enabled`: Enable persistence
- `existingClaim`: Use existing PVC
- `mountPath`: Volume mount path (default: "/data")
- `subPath`: Subdirectory to mount
- `accessModes`: Volume access modes
- `resources`: Volume resource requirements
- `storageClassName`: Storage class for the volume

## Monitoring

### MetricsSpec
- `enabled`: Enable metrics (default: false)
- `metricsPort`: Metrics port (default: 5555)

The operator automatically creates ServiceMonitor resources when metrics are enabled and Prometheus Operator is installed.

## Networking

### ServiceSpec
- `type`: Service type (ClusterIP, NodePort, LoadBalancer)
- `annotations`: Service annotations
- `loadBalancerIP`: Load balancer IP
- `clusterIP`: Cluster IP

### Ingress
The operator can automatically create ingress resources for components when `hostSuffix` is specified.

## Security

### TLS Configuration
Admin UI supports TLS with certificate secrets or file paths.

### Authentication
Admin UI supports basic authentication with username/password or secret references.

## Related Resources

- [BucketClaim Resource](https://github.com/nnstd/seaweedfs-operator/wiki/BucketClaim-Resource) - Bucket management
- [Installation Guide](https://github.com/nnstd/seaweedfs-operator/wiki/Installation-Guide) - How to install the operator
- [Configuration Reference](https://github.com/nnstd/seaweedfs-operator/wiki/Configuration-Reference) - Detailed configuration options