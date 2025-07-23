# Bucket Management Examples

This page provides practical examples of using the BucketClaim resource to manage buckets in SeaweedFS clusters.

## Prerequisites

Before creating buckets, ensure you have:
1. A running SeaweedFS cluster managed by the SeaweedFS operator
2. The BucketClaim CRD installed in your cluster
3. Proper permissions to create BucketClaim resources

## Basic Examples

### Simple Bucket Creation

Create a basic bucket with default settings:

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: simple-bucket
  namespace: default
spec:
  bucketName: "my-bucket"
  clusterRef:
    name: "my-seaweed-cluster"
```

### Bucket with Replication

Create a bucket with replication for high availability:

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: replicated-bucket
  namespace: default
spec:
  bucketName: "replicated-bucket"
  clusterRef:
    name: "my-seaweed-cluster"
  replication: "002"  # Replicate to 2 other volume servers
```

### Bucket with TTL

Create a bucket with automatic object expiration:

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: ttl-bucket
  namespace: default
spec:
  bucketName: "temp-storage"
  clusterRef:
    name: "my-seaweed-cluster"
  ttlSec: 3600  # Objects expire after 1 hour
```

### Read-Only Bucket

Create a read-only bucket for archiving:

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: archive-bucket
  namespace: default
spec:
  bucketName: "archive"
  clusterRef:
    name: "my-seaweed-cluster"
  readOnly: true
```

## Advanced Examples

### Bucket with Collection

Create a bucket within a collection for organization:

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: app-data-bucket
  namespace: default
spec:
  bucketName: "user-uploads"
  clusterRef:
    name: "my-seaweed-cluster"
  collection: "app-data"
  replication: "001"
```

### Cross-Namespace Bucket

Create a bucket in a cluster that's in a different namespace:

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: cross-ns-bucket
  namespace: app-namespace
spec:
  bucketName: "app-storage"
  clusterRef:
    name: "seaweed-cluster"
    namespace: "seaweed-system"  # Cluster is in different namespace
  replication: "001"
  collection: "applications"
```

### Production Bucket Configuration

A production-ready bucket with all settings:

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: production-bucket
  namespace: production
  labels:
    environment: production
    app: myapp
spec:
  bucketName: "production-data"
  clusterRef:
    name: "production-seaweed-cluster"
  replication: "002"  # High availability
  collection: "production"
  ttlSec: 2592000  # 30 days
  readOnly: false
```

## Multi-Bucket Setup

### Application with Multiple Buckets

Create multiple buckets for different purposes:

```yaml
# User uploads bucket
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: user-uploads-bucket
  namespace: default
spec:
  bucketName: "user-uploads"
  clusterRef:
    name: "my-seaweed-cluster"
  replication: "001"
  collection: "app-data"
  ttlSec: 604800  # 7 days
---
# Application logs bucket
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: app-logs-bucket
  namespace: default
spec:
  bucketName: "app-logs"
  clusterRef:
    name: "my-seaweed-cluster"
  replication: "000"  # No replication for logs
  collection: "logs"
  ttlSec: 2592000  # 30 days
---
# Backup bucket
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: backup-bucket
  namespace: default
spec:
  bucketName: "backups"
  clusterRef:
    name: "my-seaweed-cluster"
  replication: "002"  # High replication for backups
  collection: "backups"
  readOnly: true
```

## Management Commands

### Create Buckets

```bash
# Create a single bucket
kubectl apply -f bucket-claim.yaml

# Create multiple buckets
kubectl apply -f multi-bucket-setup.yaml
```

### List Buckets

```bash
# List all bucket claims
kubectl get bucketclaims

# List bucket claims in a specific namespace
kubectl get bucketclaims -n default

# List with more details
kubectl get bucketclaims -o wide
```

### Check Bucket Status

```bash
# Get detailed status
kubectl describe bucketclaim my-bucket

# Get status in YAML format
kubectl get bucketclaim my-bucket -o yaml
```

### Delete Buckets

```bash
# Delete a bucket claim
kubectl delete bucketclaim my-bucket

# Delete all bucket claims in a namespace
kubectl delete bucketclaims --all -n default
```

## Best Practices

### Naming Conventions

- Use descriptive bucket names that indicate their purpose
- Include environment or namespace prefixes for clarity
- Avoid special characters in bucket names

### Replication Strategy

- Use `"000"` for temporary or non-critical data
- Use `"001"` for general application data
- Use `"002"` or higher for critical or backup data

### TTL Management

- Set appropriate TTL based on data lifecycle
- Consider regulatory requirements for data retention
- Use shorter TTL for temporary data to save storage

### Collections

- Use collections to organize related buckets
- Group buckets by application, environment, or data type
- Keep collection names consistent across your organization

### Cross-Namespace Considerations

- Ensure proper RBAC permissions for cross-namespace access
- Document cluster references clearly
- Consider using a centralized namespace for shared clusters

## Troubleshooting

### Common Issues

1. **Cluster Not Found**: Ensure the referenced Seaweed cluster exists and is accessible
2. **Permission Denied**: Check RBAC permissions for creating BucketClaim resources
3. **Invalid Bucket Name**: Ensure bucket names follow SeaweedFS naming conventions
4. **Namespace Issues**: Verify namespace permissions for cross-namespace cluster references

### Debugging Commands

```bash
# Check CRD installation
kubectl get crd bucketclaims.seaweed.seaweedfs.com

# Check operator logs
kubectl logs -n seaweedfs-operator-system deployment/seaweedfs-operator-controller-manager

# Check bucket claim events
kubectl get events --field-selector involvedObject.name=my-bucket
```

## Related Resources

- [BucketClaim Resource](https://github.com/nnstd/seaweedfs-operator/wiki/BucketClaim-Resource) - Complete API reference
- [Seaweed Resource](https://github.com/nnstd/seaweedfs-operator/wiki/Seaweed-Resource) - SeaweedFS cluster management
- [Installation Guide](https://github.com/nnstd/seaweedfs-operator/wiki/Installation-Guide) - Operator installation
- [Configuration Reference](https://github.com/nnstd/seaweedfs-operator/wiki/Configuration-Reference) - Detailed configuration options 