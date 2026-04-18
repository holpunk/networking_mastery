# Kubernetes Networking Concepts

This repository demonstrates fundamental Kubernetes networking concepts through example configuration files.

## Concepts Covered:

1.  **Pod Networking**: How Pods communicate with each other.
2.  **Service Networking**: Exposing applications within and outside the cluster.
    *   `ClusterIP`
    *   `NodePort`
    *   `LoadBalancer` (conceptual, as it depends on cloud provider)
3.  **Ingress**: Layer 7 routing for external access.
4.  **Network Policies**: Securing communication between Pods.

## Setup and Usage:

To follow along, you will need:
*   A running Kubernetes cluster (e.g., Minikube, Docker Desktop Kubernetes, GKE, EKS, AKS).
*   `kubectl` configured to connect to your cluster.

### 1. Pod Networking (Implicit)

When you deploy Pods, Kubernetes ensures they can communicate. Each Pod gets its own IP address. We'll see this in action when we deploy our application.

### 2. Service Networking

We will deploy a simple Nginx web server and expose it using different Service types.

#### a. Deployment
*   `kubernetes/nginx-deployment.yaml`: Defines a Deployment for an Nginx web server.

#### b. ClusterIP Service
*   `kubernetes/nginx-clusterip-service.yaml`: Exposes the Nginx Deployment internally within the cluster.

#### c. NodePort Service
*   `kubernetes/nginx-nodeport-service.yaml`: Exposes the Nginx Deployment on a static port on each Node, making it accessible from outside the cluster.

#### d. LoadBalancer Service (Conceptual)
*   `kubernetes/nginx-loadbalancer-service.yaml`: (Will be created) Exposes the Nginx Deployment using a cloud provider's load balancer. This type is highly dependent on your cloud environment.

### 3. Ingress

*   `kubernetes/nginx-ingress.yaml`: (Will be created) Defines an Ingress resource to route external HTTP/HTTPS traffic to our Nginx Service. **Requires an Ingress Controller to be installed in your cluster.**

### 4. Network Policies

*   `kubernetes/deny-all-network-policy.yaml`: (Will be created) A basic Network Policy that denies all ingress traffic to a specific set of Pods. **Requires a CNI plugin that supports Network Policies (e.g., Calico, Cilium).**

## How to Apply These Configurations:

1.  **Create the `kubernetes` directory:**
    ```bash
    mkdir kubernetes
    ```
2.  **Place the `.yaml` files into the `kubernetes` directory.**
3.  **Apply the configurations in order:**
    ```bash
    kubectl apply -f kubernetes/nginx-deployment.yaml
    kubectl apply -f kubernetes/nginx-clusterip-service.yaml
    kubectl apply -f kubernetes/nginx-nodeport-service.yaml
    # If using a cloud provider, apply the LoadBalancer service
    # kubectl apply -f kubernetes/nginx-loadbalancer-service.yaml
    # If you have an Ingress Controller, apply the Ingress
    # kubectl apply -f kubernetes/nginx-ingress.yaml
    # Apply network policies (ensure your CNI supports them)
    # kubectl apply -f kubernetes/deny-all-network-policy.yaml
    ```

## Verification:

*   Check Pods: `kubectl get pods`
*   Check Services: `kubectl get services`
*   Check Ingress: `kubectl get ingress`
*   Test access:
    *   From within the cluster (e.g., using `kubectl exec` into another Pod) for ClusterIP.
    *   Using Node IP and NodePort for NodePort Service.
    *   Using LoadBalancer IP for LoadBalancer Service.
    *   Using Ingress hostname for Ingress.

---
This `README.md` will be updated as we add more files.
