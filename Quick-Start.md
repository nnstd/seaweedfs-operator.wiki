# Quick Start Guide

This guide will help you get started with the SeaweedFS operator and create your first bucket using the BucketClaim resource.

## Prerequisites

- Kubernetes cluster (v1.19+)
- kubectl configured to access your cluster
- Helm (optional, for installation)

## Installation

### Option 1: Using Helm (Recommended)

```bash
# Add the SeaweedFS operator Helm repository
helm repo add seaweedfs-operator https://seaweedfs.github.io/seaweedfs-operator
helm repo update

# Install the operator
helm install seaweedfs-operator seaweedfs-operator/operator \
  --namespace seaweedfs-operator-system \
  --create-namespace
```

### Option 2: Using kubectl

```bash
# Install CRDs
kubectl apply -f https://raw.githubusercontent.com/seaweedfs/seaweedfs-operator/main/config/crd/bases/seaweed.seaweedfs.com_seaweeds.yaml
kubectl apply -f https://raw.githubusercontent.com/seaweedfs/seaweedfs-operator/main/config/crd/bases/seaweed.seaweedfs.com_bucketclaims.yaml

# Install the operator
kubectl apply -f https://raw.githubusercontent.com/seaweedfs/seaweedfs-operator/main/config/default/kustomization.yaml
```

## Create Your First SeaweedFS Cluster

1. Create a basic SeaweedFS cluster:

```yaml
# basic-cluster.yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: Seaweed
metadata:
  name: my-first-cluster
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

```bash
kubectl apply -f basic-cluster.yaml
```

2. Wait for the cluster to be ready:

```bash
kubectl get seaweed my-first-cluster
kubectl get pods -l app.kubernetes.io/name=seaweed
```

## Create Your First Bucket

1. Create a BucketClaim resource:

```yaml
# my-first-bucket.yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: my-first-bucket
  namespace: default
spec:
  bucketName: "my-bucket"
  clusterRef:
    name: "my-first-cluster"
  replication: "001"
```

```bash
kubectl apply -f my-first-bucket.yaml
```

2. Check the bucket status:

```bash
kubectl get bucketclaim my-first-bucket
kubectl describe bucketclaim my-first-bucket
```

## Verify Everything is Working

1. Check all resources:

```bash
# Check SeaweedFS cluster
kubectl get seaweed

# Check BucketClaim
kubectl get bucketclaim

# Check all pods
kubectl get pods -l app.kubernetes.io/name=seaweed
```

2. Access the SeaweedFS cluster:

```bash
# Port forward to access the filer
kubectl port-forward svc/my-first-cluster-filer 8888:8888

# In another terminal, test S3 access
curl -X GET http://localhost:8888/s3/my-bucket/
```

## Next Steps

### Create More Buckets

Try creating different types of buckets:

```yaml
# Temporary storage bucket
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: temp-storage
  namespace: default
spec:
  bucketName: "temp-files"
  clusterRef:
    name: "my-first-cluster"
  ttlSec: 3600  # 1 hour
  replication: "000"
---
# Backup bucket
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: backup-storage
  namespace: default
spec:
  bucketName: "backups"
  clusterRef:
    name: "my-first-cluster"
  replication: "002"  # High replication
  readOnly: true
```

### Scale Your Cluster

Update your SeaweedFS cluster to add more resources:

```bash
kubectl patch seaweed my-first-cluster --type='merge' -p='
spec:
  volume:
    replicas: 5
  filer:
    replicas: 2
'
```

### Enable Monitoring

Add metrics to your cluster:

```bash
kubectl patch seaweed my-first-cluster --type='merge' -p='
spec:
  metrics:
    enabled: true
'
```

## Cleanup

When you're done experimenting:

```bash
# Delete bucket claims
kubectl delete bucketclaim --all

# Delete SeaweedFS cluster
kubectl delete seaweed my-first-cluster

# Uninstall operator (if using Helm)
helm uninstall seaweedfs-operator -n seaweedfs-operator-system
```

## Troubleshooting

### Common Issues

1. **CRD not found**: Ensure you've installed the CRDs first
2. **Pods not starting**: Check resource limits and storage classes
3. **Bucket not created**: Verify the SeaweedFS cluster is running

### Useful Commands

```bash
# Check operator logs
kubectl logs -n seaweedfs-operator-system deployment/seaweedfs-operator-controller-manager

# Check events
kubectl get events --sort-by='.lastTimestamp'

# Check CRDs
kubectl get crd | grep seaweed
```

## What's Next?

- Read the [BucketClaim Resource](BucketClaim-Resource.md) documentation
- Explore [Bucket Management Examples](examples/Bucket-Management.md)
- Learn about [Advanced Configuration](Configuration-Reference.md)
- Check out the [Seaweed Resource](Seaweed-Resource.md) for cluster management

## Support

- [GitHub Issues](https://github.com/seaweedfs/seaweedfs-operator/issues)
- [Documentation](https://github.com/seaweedfs/seaweedfs-operator/tree/main/docs)
- [SeaweedFS Documentation](https://github.com/seaweedfs/seaweedfs) 