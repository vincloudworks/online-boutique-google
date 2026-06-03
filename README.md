# Google Online Boutique - Kubernetes Deployment Guide

## Table of Contents
1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Microservices Breakdown](#microservices-breakdown)
4. [Kubernetes Concepts Used](#kubernetes-concepts-used)
5. [Service Communication Map](#service-communication-map)
6. [Deployment Details](#deployment-details)
7. [Security Features](#security-features)
8. [Resource Requirements](#resource-requirements)
9. [Deployment Instructions](#deployment-instructions)

---

## Overview

Google's **Online Boutique** is a complete 10-tier microservices demo application that simulates a realistic e-commerce platform. It showcases cloud-native architecture patterns using Kubernetes and demonstrates best practices for containerized applications.

### Key Features:
- **Multi-language implementation**: Go, Python, Java, Node.js
- **gRPC communication**: Internal service-to-service communication
- **Pre-built images**: All Docker images are hosted on Google's public registry
- **Production patterns**: Security contexts, resource limits, health checks, graceful shutdown
- **Load generation**: Built-in traffic generator for testing
- **Caching layer**: Redis backend for cart service

---

## Architecture

The application follows a typical e-commerce workflow:

```
User Browser
    ↓
Frontend Service (Web UI on port 8080)
    ↓
├─→ Product Catalog Service (gRPC on 3550)
├─→ Cart Service (gRPC on 7070) → Redis Cache
├─→ Currency Service (gRPC on 7000)
├─→ Recommendation Service (gRPC on 8080)
├─→ Ad Service (gRPC on 9555)
└─→ Checkout Service (gRPC on 5050)
    ├─→ Payment Service (gRPC on 50051)
    ├─→ Email Service (gRPC on 8080)
    ├─→ Shipping Service (gRPC on 50051)
    ├─→ Product Catalog Service
    ├─→ Currency Service
    └─→ Cart Service

Load Generator Pod
    └─→ Frontend Service (HTTP requests)
```

---

## Microservices Breakdown

### 1. **Frontend Service**

**Purpose**: The web user interface for the e-commerce application. Exposes HTTP endpoints and orchestrates requests to backend services.

**Image**: `us-central1-docker.pkg.dev/google-samples/microservices-demo/frontend:v0.10.5`

**Ports**:
- `8080`: HTTP port for web traffic

**Environment Variables**:
- `PORT=8080`: Internal port the frontend listens on
- `PRODUCT_CATALOG_SERVICE_ADDR=productcatalogservice:3550`: Address to fetch product information
- `CURRENCY_SERVICE_ADDR=currencyservice:7000`: Address for currency conversion
- `CART_SERVICE_ADDR=cartservice:7070`: Address for shopping cart operations
- `RECOMMENDATION_SERVICE_ADDR=recommendationservice:8080`: Address for product recommendations
- `SHIPPING_SERVICE_ADDR=shippingservice:50051`: Address for shipping information
- `CHECKOUT_SERVICE_ADDR=checkoutservice:5050`: Address for checkout operations
- `AD_SERVICE_ADDR=adservice:9555`: Address for ad service
- `SHOPPING_ASSISTANT_SERVICE_ADDR=shoppingassistantservice:80`: Address for shopping assistant (optional)
- `ENABLE_PROFILER=0`: Disabled by default for production

**Health Checks**:
- **Readiness Probe**: HTTP GET `/_healthz` on port 8080 with cookie `shop_session-id=x-readiness-probe`
  - Initial delay: 10 seconds
- **Liveness Probe**: HTTP GET `/_healthz` on port 8080 with cookie `shop_session-id=x-liveness-probe`
  - Initial delay: 10 seconds

**Resources**:
- **Requests**: CPU 100m, Memory 64Mi
- **Limits**: CPU 200m, Memory 128Mi

**Services**: 
- **frontend** (ClusterIP): Internal Kubernetes DNS, accessible as `frontend:80` from other pods
- **frontend-external** (LoadBalancer): Exposes frontend externally on port 80

**ServiceAccount**: `frontend` - Provides Kubernetes identity

---

### 2. **Product Catalog Service**

**Purpose**: Manages the product catalog, inventory, and product details. Called by Frontend and Recommendation Service.

**Image**: `us-central1-docker.pkg.dev/google-samples/microservices-demo/productcatalogservice:v0.10.5`

**Ports**:
- `3550`: gRPC port

**Environment Variables**:
- `PORT=3550`: gRPC port
- `DISABLE_PROFILER=1`: Profiler disabled in production

**Health Checks**:
- **Readiness Probe**: gRPC on port 3550
- **Liveness Probe**: gRPC on port 3550

**Resources**:
- **Requests**: CPU 100m, Memory 64Mi
- **Limits**: CPU 200m, Memory 128Mi

**Service**: `productcatalogservice` (ClusterIP on port 3550)

**ServiceAccount**: `productcatalogservice`

---

### 3. **Cart Service**

**Purpose**: Manages shopping cart operations. Stores cart data in Redis for persistence and speed.

**Image**: `us-central1-docker.pkg.dev/google-samples/microservices-demo/cartservice:v0.10.5`

**Ports**:
- `7070`: gRPC port

**Environment Variables**:
- `REDIS_ADDR=redis-cart:6379`: Connection string to Redis cache

**Health Checks**:
- **Readiness Probe**: gRPC on port 7070 with 15-second initial delay
- **Liveness Probe**: gRPC on port 7070 with 15-second initial delay and 10-second period

**Resources**:
- **Requests**: CPU 200m, Memory 64Mi
- **Limits**: CPU 300m, Memory 128Mi

**Service**: `cartservice` (ClusterIP on port 7070)

**ServiceAccount**: `cartservice`

**Dependencies**: Requires `redis-cart` service

---

### 4. **Redis Cart (Cache Backend)**

**Purpose**: Provides in-memory data store for cart service. Stores user shopping carts with fast access.

**Image**: `redis:alpine` - Official Redis Alpine Linux image

**Ports**:
- `6379`: Redis port

**Health Checks**:
- **Readiness Probe**: TCP socket on port 6379 with 5-second period
- **Liveness Probe**: TCP socket on port 6379 with 5-second period

**Volumes**:
- `redis-data` (emptyDir): Temporary storage that persists within pod lifetime but is lost on restart

**Resources**:
- **Requests**: CPU 70m, Memory 200Mi
- **Limits**: CPU 125m, Memory 256Mi

**Service**: `redis-cart` (ClusterIP on port 6379)

**Note**: Uses `emptyDir` volume - data is ephemeral and not persistent across pod restarts

---

### 5. **Currency Service**

**Purpose**: Provides currency conversion rates. Called by Frontend and Checkout Service.

**Image**: `us-central1-docker.pkg.dev/google-samples/microservices-demo/currencyservice:v0.10.5`

**Ports**:
- `7000`: gRPC port

**Environment Variables**:
- `PORT=7000`: gRPC port
- `DISABLE_PROFILER=1`: Profiler disabled

**Health Checks**:
- **Readiness Probe**: gRPC on port 7000
- **Liveness Probe**: gRPC on port 7000

**Termination Grace Period**: 5 seconds (allows graceful shutdown)

**Resources**:
- **Requests**: CPU 100m, Memory 64Mi
- **Limits**: CPU 200m, Memory 128Mi

**Service**: `currencyservice` (ClusterIP on port 7000)

**ServiceAccount**: `currencyservice`

---

### 6. **Checkout Service**

**Purpose**: Orchestrates the checkout process. Coordinates with Payment, Email, Shipping, and Cart services.

**Image**: `us-central1-docker.pkg.dev/google-samples/microservices-demo/checkoutservice:v0.10.5`

**Ports**:
- `5050`: gRPC port

**Environment Variables**:
- `PORT=5050`: gRPC port
- `PRODUCT_CATALOG_SERVICE_ADDR=productcatalogservice:3550`: Get product details
- `SHIPPING_SERVICE_ADDR=shippingservice:50051`: Calculate shipping
- `PAYMENT_SERVICE_ADDR=paymentservice:50051`: Process payment
- `EMAIL_SERVICE_ADDR=emailservice:5000`: Send confirmation email
- `CURRENCY_SERVICE_ADDR=currencyservice:7000`: Convert currency
- `CART_SERVICE_ADDR=cartservice:7070`: Access shopping cart

**Health Checks**:
- **Readiness Probe**: gRPC on port 5050
- **Liveness Probe**: gRPC on port 5050

**Resources**:
- **Requests**: CPU 100m, Memory 64Mi
- **Limits**: CPU 200m, Memory 128Mi

**Service**: `checkoutservice` (ClusterIP on port 5050)

**ServiceAccount**: `checkoutservice`

---

### 7. **Shipping Service**

**Purpose**: Calculates shipping costs and provides shipping information.

**Image**: `us-central1-docker.pkg.dev/google-samples/microservices-demo/shippingservice:v0.10.5`

**Ports**:
- `50051`: gRPC port

**Environment Variables**:
- `PORT=50051`: gRPC port
- `DISABLE_PROFILER=1`: Profiler disabled

**Health Checks**:
- **Readiness Probe**: gRPC on port 50051 with 5-second period
- **Liveness Probe**: gRPC on port 50051

**Resources**:
- **Requests**: CPU 100m, Memory 64Mi
- **Limits**: CPU 200m, Memory 128Mi

**Service**: `shippingservice` (ClusterIP on port 50051)

**ServiceAccount**: `shippingservice`

---

### 8. **Payment Service**

**Purpose**: Processes payment transactions. Called only during checkout.

**Image**: `us-central1-docker.pkg.dev/google-samples/microservices-demo/paymentservice:v0.10.5`

**Ports**:
- `50051`: gRPC port

**Environment Variables**:
- `PORT=50051`: gRPC port
- `DISABLE_PROFILER=1`: Profiler disabled

**Health Checks**:
- **Readiness Probe**: gRPC on port 50051
- **Liveness Probe**: gRPC on port 50051

**Resources**:
- **Requests**: CPU 100m, Memory 64Mi
- **Limits**: CPU 200m, Memory 128Mi

**Service**: `paymentservice` (ClusterIP on port 50051)

**ServiceAccount**: `paymentservice`

---

### 9. **Email Service**

**Purpose**: Sends transactional emails (order confirmations, etc.).

**Image**: `us-central1-docker.pkg.dev/google-samples/microservices-demo/emailservice:v0.10.5`

**Ports**:
- `8080`: gRPC port (internal) - exposed as port 5000 in service

**Environment Variables**:
- `PORT=8080`: gRPC port
- `DISABLE_PROFILER=1`: Profiler disabled

**Health Checks**:
- **Readiness Probe**: gRPC on port 8080 with 5-second period
- **Liveness Probe**: gRPC on port 8080 with 5-second period

**Resources**:
- **Requests**: CPU 100m, Memory 64Mi
- **Limits**: CPU 200m, Memory 128Mi

**Service**: `emailservice` 
- Service port: `5000`
- Container port: `8080`
- This port mapping allows internal services to use port 5000 while the pod listens on 8080

**ServiceAccount**: `emailservice`

---

### 10. **Recommendation Service**

**Purpose**: Provides product recommendations based on browsing/purchase history.

**Image**: `us-central1-docker.pkg.dev/google-samples/microservices-demo/recommendationservice:v0.10.5`

**Ports**:
- `8080`: gRPC port

**Environment Variables**:
- `PORT=8080`: gRPC port
- `PRODUCT_CATALOG_SERVICE_ADDR=productcatalogservice:3550`: Fetch product information
- `DISABLE_PROFILER=1`: Profiler disabled

**Health Checks**:
- **Readiness Probe**: gRPC on port 8080 with 5-second period
- **Liveness Probe**: gRPC on port 8080 with 5-second period

**Termination Grace Period**: 5 seconds

**Resources**:
- **Requests**: CPU 100m, Memory 220Mi (higher memory due to recommendation algorithms)
- **Limits**: CPU 200m, Memory 450Mi

**Service**: `recommendationservice` (ClusterIP on port 8080)

**ServiceAccount**: `recommendationservice`

---

### 11. **Ad Service**

**Purpose**: Provides contextual advertisements throughout the application.

**Image**: `us-central1-docker.pkg.dev/google-samples/microservices-demo/adservice:v0.10.5`

**Ports**:
- `9555`: gRPC port

**Environment Variables**:
- `PORT=9555`: gRPC port

**Health Checks**:
- **Readiness Probe**: gRPC on port 9555
  - Initial delay: 20 seconds
  - Period: 15 seconds
- **Liveness Probe**: gRPC on port 9555
  - Initial delay: 20 seconds
  - Period: 15 seconds

**Termination Grace Period**: 5 seconds

**Resources**:
- **Requests**: CPU 200m, Memory 180Mi
- **Limits**: CPU 300m, Memory 300Mi

**Service**: `adservice` (ClusterIP on port 9555)

**ServiceAccount**: `adservice`

---

### 12. **Load Generator**

**Purpose**: Simulates real user traffic by making HTTP requests to the frontend service. Essential for load testing and performance validation.

**Image**: `us-central1-docker.pkg.dev/google-samples/microservices-demo/loadgenerator:v0.10.5`

**Replicas**: 1

**Environment Variables**:
- `FRONTEND_ADDR=frontend:80`: Address of frontend service
- `USERS=10`: Number of concurrent virtual users
- `RATE=1`: Requests per second per user

**Init Container**: `frontend-check`
- **Purpose**: Waits for frontend to be ready before load generator starts
- **Image**: `busybox:latest`
- **Logic**:
  - Attempts to reach frontend HTTP endpoint
  - Retries up to 12 times with 10-second intervals
  - Waits up to 120 seconds total before failing
  - Ensures frontend is operational before generating traffic

**Termination Grace Period**: 5 seconds

**Resources**:
- **Requests**: CPU 300m, Memory 256Mi
- **Limits**: CPU 500m, Memory 512Mi

**ServiceAccount**: `loadgenerator`

**Restart Policy**: Always (pod restarts automatically on failure)

**Note**: Load generator has higher resource requirements as it continuously generates traffic

---

## Kubernetes Concepts Used

### 1. **Deployment**
- Manages Pod replicas and ensures they're running
- Enables rolling updates and rollbacks
- Example: Each microservice is a Deployment

### 2. **Service**
- Provides stable DNS names and load balancing
- **ClusterIP** (default): Only accessible within the cluster (e.g., `currencyservice:7000`)
- **LoadBalancer**: Exposes service externally (e.g., `frontend-external`)

### 3. **ServiceAccount**
- Provides Kubernetes identity for each service
- Enables RBAC (Role-Based Access Control) in enterprise deployments
- Each service has its own ServiceAccount

### 4. **Init Containers**
- Run before main containers start
- Used by load generator to wait for dependencies
- Example: `frontend-check` waits for frontend readiness

### 5. **Security Contexts**
- Pod-level: `fsGroup`, `runAsUser`, `runAsNonRoot`, `runAsGroup`
- Container-level: `allowPrivilegeEscalation`, `capabilities.drop`, `privileged`, `readOnlyRootFilesystem`

### 6. **Health Checks**
- **Readiness Probe**: Indicates if pod is ready to handle traffic
- **Liveness Probe**: Indicates if pod should be restarted
- Supported types: HTTP, gRPC, TCP

### 7. **Resource Management**
- **Requests**: Guaranteed resources for scheduling
- **Limits**: Maximum resources the pod can consume

### 8. **Volumes**
- **emptyDir**: Temporary storage for Redis cache data

---

## Service Communication Map

```
FRONTEND (8080)
├─ HTTP ──→ Load Generator (startup check)
├─ gRPC ──→ Product Catalog (3550)
├─ gRPC ──→ Cart Service (7070)
├─ gRPC ──→ Currency Service (7000)
├─ gRPC ──→ Recommendation Service (8080)
├─ gRPC ──→ Ad Service (9555)
└─ gRPC ──→ Checkout Service (5050)

CHECKOUT SERVICE (5050)
├─ gRPC ──→ Product Catalog (3550)
├─ gRPC ──→ Shipping Service (50051)
├─ gRPC ──→ Payment Service (50051)
├─ gRPC ──→ Email Service (5000→8080)
├─ gRPC ──→ Currency Service (7000)
└─ gRPC ──→ Cart Service (7070)

CART SERVICE (7070)
└─ TCP ──→ Redis (6379)

RECOMMENDATION SERVICE (8080)
└─ gRPC ──→ Product Catalog (3550)

LOAD GENERATOR
└─ HTTP ──→ Frontend (80)
```

---

## Deployment Details

### Security Posture

All containers enforce strict security contexts:

```yaml
securityContext:
  fsGroup: 1000              # Run as non-root user group 1000
  runAsGroup: 1000           # Set primary group
  runAsNonRoot: true         # Enforce non-root execution
  runAsUser: 1000            # Run as user ID 1000
  allowPrivilegeEscalation: false  # Cannot gain privileges
  capabilities:
    drop:
      - ALL                  # Drop all Linux capabilities
  privileged: false          # Not privileged mode
  readOnlyRootFilesystem: true # Read-only root filesystem
```

### Service Discovery

Kubernetes DNS automatically creates service names:
- `<service-name>.<namespace>.svc.cluster.local`
- Within same namespace, use shorthand: `<service-name>:<port>`
- Example: `productcatalogservice:3550`

### Graceful Shutdown

Services use `terminationGracePeriodSeconds: 5` to allow:
- Finishing in-flight requests
- Closing connections gracefully
- After 5 seconds, pod is forcibly terminated

---

## Resource Requirements

### Total Cluster Requirements (All Pods Running):

| Service | CPU Request | Memory Request | CPU Limit | Memory Limit |
|---------|------------|----------------|-----------|--------------|
| Frontend | 100m | 64Mi | 200m | 128Mi |
| Product Catalog | 100m | 64Mi | 200m | 128Mi |
| Cart Service | 200m | 64Mi | 300m | 128Mi |
| Redis | 70m | 200Mi | 125m | 256Mi |
| Currency Service | 100m | 64Mi | 200m | 128Mi |
| Checkout | 100m | 64Mi | 200m | 128Mi |
| Shipping | 100m | 64Mi | 200m | 128Mi |
| Payment | 100m | 64Mi | 200m | 128Mi |
| Email | 100m | 64Mi | 200m | 128Mi |
| Recommendation | 100m | 220Mi | 200m | 450Mi |
| Ad Service | 200m | 180Mi | 300m | 300Mi |
| Load Generator | 300m | 256Mi | 500m | 512Mi |
| **TOTAL** | **1.57** | **1.37Gi** | **2.55** | **2.95Gi** |

**Minimum cluster requirements**: 2 CPU cores, 4GB RAM (with buffer)

---

## Deployment Instructions

### Prerequisites
- Kubernetes cluster (1.20+) - can be local (Docker Desktop, Minikube, Kind) or cloud
- `kubectl` command-line tool configured
- Network connectivity to Google Container Registry

### Deploy the Stack

```bash
# Apply all resources from the manifest
kubectl apply -f boutique-stack.yaml

# Verify all pods are running
kubectl get pods

# Watch pod status in real-time
kubectl get pods -w

# Check service endpoints
kubectl get services
```

### Access the Application

```bash
# Get the LoadBalancer external IP (may take a few minutes to assign)
kubectl get service frontend-external

# Once assigned, access via: http://<EXTERNAL-IP>
# On local clusters without LoadBalancer support, use port-forward:
kubectl port-forward svc/frontend 8080:80

# Then access: http://localhost:8080
```

### Verify Service Communication

```bash
# Check if services can communicate
# Open a shell in any pod
kubectl exec -it <pod-name> -- sh

# Inside pod, test connectivity to other services
# Example: from frontend pod, test cart service
wget -O- http://cartservice:7070
```

### Monitor the Application

```bash
# View logs from specific service
kubectl logs -f deployment/frontend

# Get events (useful for debugging)
kubectl get events --sort-by='.lastTimestamp'

# Describe a pod for detailed information
kubectl describe pod <pod-name>

# Check resource usage
kubectl top pods
kubectl top nodes
```

### Clean Up

```bash
# Remove all resources
kubectl delete -f boutique-stack.yaml

# Verify deletion
kubectl get pods
kubectl get services
```

---

## Key Architecture Decisions

### 1. **gRPC for Internal Communication**
- **Why**: Low latency, language-agnostic protocol buffers, binary format
- **Impact**: Efficient service-to-service communication
- **Port Convention**: Different services use different ports to prevent conflicts

### 2. **Redis for Cart Storage**
- **Why**: Fast in-memory access for frequently modified data
- **Note**: ephemeral storage - not persisted to disk
- **Alternative**: For production, use managed Redis (Cloud Memorystore, ElastiCache)

### 3. **emptyDir Volume for Redis**
- **Why**: Demo/testing purposes
- **Limitation**: Data lost on pod restart
- **Production**: Use PersistentVolumeClaim with durable storage backend

### 4. **Load Generator as a Pod**
- **Advantage**: Runs inside cluster, realistic network latency
- **Alternative**: External load testing tools (k6, JMeter, Locust)

### 5. **Multiple Service Definitions**
- **frontend** (ClusterIP): Internal service discovery
- **frontend-external** (LoadBalancer): External user access
- **Why**: Separates internal and external traffic patterns

---

## Troubleshooting Guide

### Pods Not Starting

```bash
# Check pod status and events
kubectl describe pod <pod-name>

# Common issues:
# - Image pull errors: Check registry access
# - Insufficient resources: Check cluster capacity (kubectl top nodes)
# - Health check failures: Check probe configuration
```

### Service Communication Failures

```bash
# Verify service DNS
kubectl get service <service-name>
kubectl get endpoints <service-name>

# Test connectivity from pod
kubectl exec -it <pod-name> -- ping <service-name>
```

### Load Generator Not Generating Traffic

```bash
# Check load generator pod
kubectl logs deployment/loadgenerator

# Verify frontend is ready
kubectl describe pod -l app=frontend
```

### High Memory Usage

```bash
# Check actual resource usage
kubectl top pods --sort-by=memory

# Review resource limits in manifest
# Consider increasing limits in deployment spec
```

---

## Production Considerations

### 1. **Persistence**
- Replace `emptyDir` with PersistentVolumeClaim
- Implement database backups

### 2. **Scaling**
- Set `replicas > 1` for high-availability
- Use Horizontal Pod Autoscaler (HPA) based on metrics

### 3. **Networking**
- Implement Network Policies for security
- Use Service Mesh (Istio) for advanced traffic management

### 4. **Observability**
- Add Prometheus metrics scraping
- Implement distributed tracing (Jaeger)
- Centralize logs (ELK Stack, Cloud Logging)

### 5. **Security**
- Implement Pod Security Policies / Pod Security Standards
- Use private container registries
- Enable audit logging
- Implement RBAC roles for each ServiceAccount

### 6. **Resource Management**
- Set resource quotas per namespace
- Implement quality of service (QoS) classes
- Use cluster autoscaling for dynamic capacity

### 7. **Updates & Maintenance**
- Use GitOps (ArgoCD) for declarative deployments
- Implement blue-green or canary deployments
- Regular security patching of base images

---

## Summary

The **Online Boutique** manifest is a production-grade example of:
- ✅ Microservices architecture
- ✅ Kubernetes best practices
- ✅ Security hardening
- ✅ Service discovery and communication
- ✅ Health checking and resilience
- ✅ Resource management
- ✅ Multi-language orchestration

This stack is ideal for learning Kubernetes concepts, testing monitoring solutions, or demonstrating cloud-native architecture patterns.

---

**Last Updated**: June 2026  
**Source**: [Google Cloud Platform - Microservices Demo](https://github.com/GoogleCloudPlatform/microservices-demo)
