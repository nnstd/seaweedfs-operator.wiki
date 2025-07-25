# BucketClaim Resource

The `BucketClaim` resource allows you to create and manage S3-compatible buckets in SeaweedFS clusters through Kubernetes custom resources.

## Overview

A `BucketClaim` represents a request to create an S3-compatible bucket in a SeaweedFS cluster. It provides a declarative way to manage buckets with various configuration options like quotas, versioning, object locking, and automatic S3 credentials generation.

## API Reference

### BucketClaimSpec

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `bucketName` | string | Yes | - | Name of the bucket to be created |
| `region` | string | No | - | Region of the bucket to be created |
| `quota` | BucketQuota | No | - | Quota configuration for the bucket |
| `versioningEnabled` | bool | No | false | Whether versioning is enabled for the bucket |
| `objectLock` | BucketObjectLock | No | - | Object lock configuration for the bucket |
| `clusterRef` | ClusterReference | Yes | - | Reference to the Seaweed cluster |
| `secret` | BucketSecretSpec | No | - | Secret configuration for S3 credentials |

### BucketQuota

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `size` | int64 | Yes | Size of the quota |
| `unit` | string | Yes | Unit of the quota (e.g., "GB", "MB", "TB") |
| `enabled` | bool | Yes | Whether the quota is enabled |

### BucketObjectLock

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `enabled` | bool | No | false | Whether object lock is enabled |
| `mode` | string | No | "GOVERNANCE" | Mode of the object lock ("GOVERNANCE" or "COMPLIANCE") |
| `duration` | int32 | No | - | Duration of the object lock in days |

### BucketSecretSpec

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `enabled` | bool | No | true | Whether to create a secret with S3 credentials |
| `name` | string | No | - | Name of the secret to create (if empty, will use bucket name) |
| `type` | corev1.SecretType | No | "Opaque" | Secret type to create |
| `labels` | map[string]string | No | - | Additional labels to add to the secret |
| `annotations` | map[string]string | No | - | Additional annotations to add to the secret |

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
| `secretInfo` | *BucketSecretInfo | Information about the created secret |
| `lastUpdateTime` | *metav1.Time | Timestamp of the last status update |

### BucketClaimPhase

- `Pending`: Bucket claim is pending
- `Creating`: Bucket is being created
- `Ready`: Bucket is ready
- `Failed`: Bucket creation failed

### BucketInfo

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Name of the bucket |
| `createdAt` | *metav1.Time | Creation timestamp |

### BucketSecretInfo

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Name of the created secret |
| `namespace` | string | Namespace of the created secret |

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
  region: "us-west-1"
  clusterRef:
    name: "example-seaweed-cluster"
  quota:
    size: 100
    unit: "GB"
    enabled: true
  versioningEnabled: true
  secret:
    enabled: true
    name: "example-bucket-credentials"
```

### BucketClaim with Object Lock

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: BucketClaim
metadata:
  name: secure-bucket-claim
  namespace: default
spec:
  bucketName: "secure-bucket"
  region: "us-east-1"
  clusterRef:
    name: "seaweed-cluster"
  quota:
    size: 500
    unit: "GB"
    enabled: true
  versioningEnabled: true
  objectLock:
    enabled: true
    mode: "COMPLIANCE"
    duration: 365  # 1 year
  secret:
    enabled: true
    labels:
      app: "secure-app"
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
  quota:
    size: 1
    unit: "TB"
    enabled: true
  secret:
    enabled: true
    type: "kubernetes.io/basic-auth"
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

4. Access the created S3 credentials:
   ```bash
   kubectl get secret example-bucket-credentials -o yaml
   ```

## Field Descriptions

### bucketName
The name of the S3-compatible bucket to be created in the SeaweedFS cluster. This must be unique within the cluster and follow S3 bucket naming conventions.

### region
The region where the bucket should be created. This is used for S3 API compatibility.

### quota
Configuration for bucket quotas to limit storage usage:
- `size`: The size limit of the quota
- `unit`: The unit of measurement (e.g., "GB", "MB", "TB")
- `enabled`: Whether the quota is enforced

### versioningEnabled
When enabled, maintains multiple versions of objects in the bucket, allowing you to preserve, retrieve, and restore every version of every object.

### objectLock
Configuration for object lock (WORM - Write Once Read Many):
- `enabled`: Whether object lock is enabled
- `mode`: Lock mode ("GOVERNANCE" for temporary holds, "COMPLIANCE" for regulatory compliance)
- `duration`: Lock duration in days

### clusterRef
Reference to the SeaweedFS cluster where the bucket should be created. The cluster must exist and be accessible.

### secret
Configuration for automatic S3 credentials generation:
- `enabled`: Whether to create a Kubernetes secret with S3 credentials
- `name`: Name of the secret (defaults to bucket name if not specified)
- `type`: Kubernetes secret type
- `labels`/`annotations`: Additional metadata for the secret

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
- `createdAt`: When the bucket was created

### secretInfo
Information about the created S3 credentials secret:
- `name`: The secret name
- `namespace`: The secret namespace

## S3 Credentials

When `secret.enabled` is true, the operator automatically creates a Kubernetes secret containing S3 credentials for the bucket. The secret includes:

- `access-key-id`: S3 access key ID
- `secret-access-key`: S3 secret access key
- `endpoint`: S3 endpoint URL
- `region`: S3 region

These credentials can be used by applications to access the bucket via S3-compatible APIs.

## Object Lock Modes

- **GOVERNANCE**: Allows users with special permissions to override the lock
- **COMPLIANCE**: Prevents any user from overriding the lock, including the root user

## Notes

- The BucketClaim resource is fully implemented with complete bucket lifecycle management
- Buckets are created as S3-compatible collections in SeaweedFS
- Automatic cleanup occurs when BucketClaim resources are deleted
- S3 credentials are automatically generated and managed as Kubernetes secrets
- The resource supports cross-namespace cluster references

## Related Resources

- [Seaweed Resource](Seaweed-Resource.md) - Main SeaweedFS cluster resource
- [Bucket Management Examples](examples/Bucket-Management.md) - Practical examples
- [Configuration Reference](Configuration-Reference.md) - Detailed configuration options 