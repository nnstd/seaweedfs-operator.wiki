# BucketClaim Resource

The `BucketClaim` resource allows you to create and manage buckets in SeaweedFS clusters through Kubernetes custom resources.

## Overview

A `BucketClaim` represents a request to create a bucket in a SeaweedFS cluster. It provides a declarative way to manage buckets with various configuration options like replication, collection, TTL, and read-only settings.

## API Reference

### BucketClaimSpec

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `bucketName` | string | Yes | - | Name of the bucket to be created |
| `clusterRef` | ClusterReference | Yes | - | Reference to the Seaweed cluster |
| `replication` | string | No | "000" | Replication setting for the bucket |
| `collection` | string | No | - | Collection setting for the bucket |
| `ttlSec` | *int32 | No | - | TTL in seconds for objects in the bucket |
| `readOnly` | bool | No | false | Whether the bucket should be read-only |

### ClusterReference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Name of the Seaweed cluster |
| `namespace` | string | No | Namespace of the Seaweed cluster (defaults to BucketClaim namespace) |

### BucketClaimStatus

| Field | Type | Description |
|-------|------|-------------|
| `phase` | BucketClaimPhase | Current phase of the bucket claim |
| `message` | string | Additional information about the current phase |
| `conditions` | []metav1.Condition | Latest observations of the bucket claim state |
| `bucketInfo` | *BucketInfo | Information about the created bucket |
| `lastUpdateTime` | *metav1.Time | Timestamp of the last status update |

### BucketClaimPhase

- `Pending`: Bucket claim is pending
- `Creating`: Bucket is being created
- `Ready`: Bucket is ready
- `Failed`: Bucket creation failed

## Examples

### Basic BucketClaim

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: example-bucket-claim
  namespace: default
spec:
  bucketName: "example-bucket"
  clusterRef:
    name: "example-seaweed-cluster"
  replication: "001"
  collection: "example-collection"
  ttlSec: 86400  # 24 hours
  readOnly: false
```

### Cross-Namespace BucketClaim

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: cross-namespace-bucket-claim
  namespace: app-namespace
spec:
  bucketName: "cross-namespace-bucket"
  clusterRef:
    name: "seaweed-cluster"
    namespace: "seaweed-system"  # Different namespace
  replication: "002"
  collection: "cross-namespace-collection"
  ttlSec: 604800  # 7 days
  readOnly: true
```

## Usage

1. Create a BucketClaim resource using kubectl:
   ```bash
   kubectl apply -f config/samples/seaweed_v1_bucketclaim.yaml
   ```

2. Check the status of the BucketClaim:
   ```bash
   kubectl get bucketclaim example-bucket-claim
   ```

3. View detailed information:
   ```bash
   kubectl describe bucketclaim example-bucket-claim
   ```

## Field Descriptions

### bucketName
The name of the bucket to be created in the SeaweedFS cluster. This must be unique within the cluster.

### clusterRef
Reference to the SeaweedFS cluster where the bucket should be created. The cluster must exist and be accessible.

### replication
The replication setting for the bucket. This follows SeaweedFS replication format:
- `"000"`: No replication (default)
- `"001"`: Replicate to one other volume server
- `"002"`: Replicate to two other volume servers
- etc.

### collection
Optional collection name for the bucket. Collections allow grouping related buckets together.

### ttlSec
Time-to-live in seconds for objects stored in the bucket. After this time, objects will be automatically deleted.

### readOnly
Whether the bucket should be read-only. When true, objects can be read but not written or deleted.

## Status Fields

### phase
The current phase of the bucket claim lifecycle:
- `Pending`: The claim is waiting to be processed
- `Creating`: The bucket is being created in the SeaweedFS cluster
- `Ready`: The bucket has been successfully created and is available
- `Failed`: The bucket creation failed

### message
Human-readable message providing additional context about the current phase or any errors.

### conditions
Array of conditions that describe the current state of the bucket claim, including:
- `Ready`: Whether the bucket is ready for use
- `Failed`: Whether the bucket creation failed
- `Progressing`: Whether the bucket is being created

### bucketInfo
Detailed information about the created bucket, including:
- `name`: The bucket name
- `replication`: The replication setting
- `collection`: The collection setting
- `ttlSec`: The TTL setting
- `readOnly`: Whether the bucket is read-only
- `createdAt`: When the bucket was created

## Notes

- The BucketClaim resource is currently a placeholder implementation without underlying actions
- The controller logic for actually creating buckets in SeaweedFS clusters needs to be implemented
- The resource follows the same patterns as the existing Seaweed resource for consistency

## Related Resources

- [Seaweed Resource](Seaweed-Resource.md) - Main SeaweedFS cluster resource
- [Bucket Management Examples](examples/Bucket-Management.md) - Practical examples
- [Configuration Reference](Configuration-Reference.md) - Detailed configuration options 