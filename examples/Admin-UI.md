# SeaweedFS with Admin UI

This example demonstrates how to deploy SeaweedFS with the Admin UI for cluster management and monitoring.

## Overview

The SeaweedFS Admin UI provides a web-based interface for:
- Monitoring cluster health and performance
- Managing volumes and collections
- Viewing system metrics and logs
- Performing administrative tasks

## Basic Admin UI Configuration

### Simple Admin UI Setup

Add admin UI to an existing SeaweedFS cluster:

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: Seaweed
metadata:
  name: seaweed-with-admin
  namespace: default
spec:
  version: "3.67"
  
  # Core components
  master:
    replicas: 1
  volume:
    replicas: 3
  filer:
    replicas: 1
    s3: true
  
  # Admin UI configuration
  admin:
    replicas: 1
    port: 23646
    adminUser: "admin"
    adminPassword: "admin123"
    service:
      type: ClusterIP
```

### Production Admin UI Configuration

A more secure and robust admin UI setup:

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: Seaweed
metadata:
  name: production-seaweed-admin
  namespace: seaweedfs-system
  labels:
    environment: production
    app: seaweedfs
spec:
  version: "3.67"
  
  # Enable metrics for admin UI
  metrics:
    enabled: true
    metricsPort: 5555
  
  # Core components
  master:
    replicas: 3
    resources:
      requests:
        cpu: 250m
        memory: 256Mi
      limits:
        cpu: 500m
        memory: 512Mi
  
  volume:
    replicas: 5
    resources:
      requests:
        cpu: 500m
        memory: 1Gi
      limits:
        cpu: 1000m
        memory: 2Gi
    storageClassName: "fast-ssd"
  
  filer:
    replicas: 2
    resources:
      requests:
        cpu: 250m
        memory: 512Mi
      limits:
        cpu: 500m
        memory: 1Gi
    s3: true
    persistence:
      enabled: true
      mountPath: "/data"
      resources:
        requests:
          storage: 10Gi
  
  # Admin UI with enhanced configuration
  admin:
    replicas: 1
    port: 23646
    adminUser: "admin"
    # Use secret for password
    adminPasswordSecretRef:
      name: admin-password-secret
      key: password
    dataDir: "/data/admin"
    persistence:
      enabled: true
      mountPath: "/data"
      resources:
        requests:
          storage: 5Gi
      accessModes:
        - ReadWriteOnce
      storageClassName: "fast-ssd"
    resources:
      requests:
        cpu: 100m
        memory: 128Mi
      limits:
        cpu: 200m
        memory: 256Mi
```

## Secure Admin UI with TLS

### TLS Configuration

Configure admin UI with TLS for secure access:

```yaml
apiVersion: seaweed.seaweedfs.com/v1
kind: Seaweed
metadata:
  name: secure-admin-ui
  namespace: default
spec:
  version: "3.67"
  
  # Core components
  master:
    replicas: 1
  volume:
    replicas: 3
  filer:
    replicas: 1
    s3: true
  
  # Admin UI with TLS
  admin:
    replicas: 1
    port: 23646
    adminUser: "admin"
    adminPassword: "secure-password"
    
    # TLS configuration
    tls:
      enabled: true
      certificateSecretRef:
        name: admin-tls-secret
        mapping:
          cert: tls.crt
          key: tls.key
          ca: ca.crt
```

### Create TLS Secret

```bash
# Create TLS secret
kubectl create secret tls admin-tls-secret \
  --cert=admin.crt \
  --key=admin.key \
  --namespace=default

# Create CA secret (optional)
kubectl create secret generic admin-ca-secret \
  --from-file=ca.crt \
  --namespace=default
```

## Password Management

### Using Kubernetes Secrets

Create a secret for the admin password:

```bash
# Create password secret
kubectl create secret generic admin-password-secret \
  --from-literal=password=secure-password123 \
  --namespace=default
```

Reference the secret in the configuration:

```yaml
admin:
  adminPasswordSecretRef:
    name: admin-password-secret
    key: password
```

## Deployment Steps

### 1. Create the Cluster

```bash
# Apply the configuration
kubectl apply -f seaweed-with-admin.yaml
```

### 2. Monitor Deployment

```bash
# Check admin UI pod
kubectl get pods -l app.kubernetes.io/component=admin

# Check admin UI service
kubectl get svc -l app.kubernetes.io/component=admin

# Watch admin UI logs
kubectl logs -l app.kubernetes.io/component=admin -f
```

### 3. Access Admin UI

```bash
# Port forward to admin UI
kubectl port-forward svc/seaweed-with-admin-admin 23646:23646

# Or get LoadBalancer IP
kubectl get svc seaweed-with-admin-admin
```

## Admin UI Features

### Dashboard

The admin UI dashboard provides:
- Cluster overview and health status
- Volume server information
- Master server status
- Filer server status
- System metrics and performance data

### Volume Management

- View all volumes and their status
- Monitor volume usage and performance
- Manage volume assignments
- View volume server details

### Collection Management

- Create and manage collections
- View collection statistics
- Monitor collection performance

### System Monitoring

- Real-time metrics and graphs
- Performance monitoring
- Resource usage tracking
- Log viewing and analysis

## Accessing Admin UI

### Local Access

```bash
# Port forward
kubectl port-forward svc/seaweed-with-admin-admin 23646:23646

# Access in browser
open http://localhost:23646
```

## Monitoring and Metrics

### Enable Metrics

```bash
# Enable metrics if not already enabled
kubectl patch seaweed seaweed-with-admin --type='merge' -p='
spec:
  metrics:
    enabled: true
'
```

### Access Metrics

```bash
# Port forward metrics endpoint
kubectl port-forward svc/seaweed-with-admin-master 5555:5555

# Access Prometheus metrics
curl http://localhost:5555/metrics
```

### Grafana Dashboard

The admin UI can be integrated with Grafana for advanced monitoring:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: seaweedfs-monitor
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: seaweed
  endpoints:
  - port: metrics
    interval: 30s
```

## Security Best Practices

### 1. Use Strong Passwords

```yaml
admin:
  adminPassword: "complex-password-with-special-chars-123!"
```

### 2. Enable TLS

```yaml
admin:
  tls:
    enabled: true
    certificateSecretRef:
      name: admin-tls-secret
```

### 3. Use Network Policies

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: admin-ui-network-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/component: admin
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: monitoring
    ports:
    - protocol: TCP
      port: 23646
```

## Troubleshooting

### Common Issues

#### 1. Admin UI Not Accessible

```bash
# Check service status
kubectl get svc -l app.kubernetes.io/component=admin

# Check pod status
kubectl get pods -l app.kubernetes.io/component=admin

# Check logs
kubectl logs -l app.kubernetes.io/component=admin
```

#### 2. Authentication Issues

```bash
# Check password secret
kubectl get secret admin-password-secret

# Verify password configuration
kubectl describe seaweed seaweed-with-admin
```

#### 3. TLS Issues

```bash
# Check TLS secret
kubectl get secret admin-tls-secret

# Check certificate validity
kubectl get secret admin-tls-secret -o yaml | grep -A 5 tls.crt
```

### Debug Commands

```bash
# Check admin UI configuration
kubectl describe seaweed seaweed-with-admin

# Check admin UI events
kubectl get events --field-selector involvedObject.name=seaweed-with-admin

# Test admin UI connectivity
kubectl run test-pod --image=busybox --rm -it --restart=Never -- wget -O- http://seaweed-with-admin-admin:23646
```

## Cleanup

```bash
# Delete the cluster
kubectl delete seaweed seaweed-with-admin

# Delete secrets
kubectl delete secret admin-password-secret
kubectl delete secret admin-tls-secret

# Delete ingress
kubectl delete ingress admin-ui-ingress
```

## Next Steps

- [SeaweedFS with Backup](https://github.com/nnstd/seaweedfs-operator/wiki/Backup-Configuration) - Configure backup
- [Bucket Management](https://github.com/nnstd/seaweedfs-operator/wiki/Bucket-Management) - Create buckets
- [Basic Cluster](https://github.com/nnstd/seaweedfs-operator/wiki/Basic-Cluster) - Basic cluster setup
- [Configuration Reference](https://github.com/nnstd/seaweedfs-operator/wiki/Configuration-Reference) - Advanced configuration

## Related Resources

- [Seaweed Resource](https://github.com/nnstd/seaweedfs-operator/wiki/Seaweed-Resource) - Complete API reference
- [Installation Guide](https://github.com/nnstd/seaweedfs-operator/wiki/Installation-Guide) - Operator installation
- [Quick Start](https://github.com/nnstd/seaweedfs-operator/wiki/Quick-Start) - Getting started guide 