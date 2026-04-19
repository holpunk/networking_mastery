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
*   `kubernetes/nginx-loadbalancer-service.yaml`: Exposes the Nginx Deployment using a cloud provider's load balancer. This type is highly dependent on your cloud environment.

### 3. Ingress

Ingress resources define rules for routing external HTTP/HTTPS traffic to Services within the cluster. **Requires an Ingress Controller to be installed in your cluster.**

### 4. Network Policies

*   `kubernetes/deny-all-network-policy.yaml`: A basic Network Policy that denies all ingress traffic to a specific set of Pods. **Requires a CNI plugin that supports Network Policies (e.g., Calico, Cilium).**

## How to Apply These Configurations:

1.  **Create the `kubernetes` directory:**
    ```bash
    mkdir kubernetes
    ```
2.  **Place the `.yaml` files into the `kubernetes` directory.**
3.  **Apply the core application configurations:**
    ```bash
    kubectl apply -f kubernetes/nginx-deployment.yaml
    kubectl apply -f kubernetes/nginx-clusterip-service.yaml
    kubectl apply -f kubernetes/nginx-nodeport-service.yaml
    # If using a cloud provider, apply the LoadBalancer service
    # kubectl apply -f kubernetes/nginx-loadbalancer-service.yaml
    # Apply network policies (ensure your CNI supports them)
    # kubectl apply -f kubernetes/deny-all-network-policy.yaml
    ```
    *Ingress Controllers and their respective Ingress resources are applied separately below.*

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

## Ingress Controller Implementations

This section provides examples of deploying and configuring different Ingress Controllers. For detailed setup instructions and verification steps for each controller, please refer to the `README.md` file within their respective subdirectories.

### NGINX Ingress Controller

The NGINX Ingress Controller is one of the most popular and widely used Ingress Controllers, providing robust features and performance.

*   **Key Features**:
    *   **High Performance**: Leverages NGINX's proven performance and stability.
    *   **Rich Feature Set**: Supports advanced routing, URL rewriting, SSL/TLS termination, authentication, and more via annotations.
    *   **Community Support**: Large and active community, extensive documentation.

For detailed setup and verification, see: [`kubernetes/nginx-ingress-controller/README.md`](kubernetes/nginx-ingress-controller/README.md)

### Traefik Ingress Controller

Traefik is a modern, cloud-native edge router designed for microservices.

*   **Key Features**:
    *   **Auto-discovery**: Automatically detects services in Kubernetes (and other orchestrators) and configures routing rules without restarts.
    *   **Kubernetes Native**: Implements the Kubernetes Ingress API and watches for changes to `Ingress` resources, `Services`, and `Endpoints`.
    *   **Middleware**: Offers a powerful middleware concept for features like authentication, rate limiting, header manipulation, etc.
    *   **Automatic HTTPS**: Integrates with Let's Encrypt for automatic SSL/TLS certificate provisioning and renewal.
    *   **Dashboard**: Provides a web UI for monitoring and configuration visualization.

*   **When to use Traefik**: Ideal for dynamic, microservices-heavy environments where ease of use, auto-discovery, and built-in features like automatic HTTPS are highly valued.

For detailed setup and verification, see: [`kubernetes/traefik-ingress-controller/README.md`](kubernetes/traefik-ingress-controller/README.md)

### HAProxy Ingress Controller

HAProxy is a high-performance, reliable, and widely-used software load balancer and proxy server.

*   **Key Features**:
    *   **High Performance**: Known for its extreme efficiency and ability to handle high traffic volumes with low latency.
    *   **Advanced Load Balancing**: Supports a wide range of sophisticated load balancing algorithms.
    *   **Health Checks**: Robust health checking capabilities to ensure traffic is only sent to healthy backends.
    *   **ACLs**: Highly flexible Access Control Lists for complex routing and traffic manipulation.
    *   **SSL/TLS Termination**: Efficiently handles SSL/TLS offloading.

*   **When to use HAProxy**: When absolute peak performance, fine-grained control over traffic, and complex routing rules are paramount. While traditionally more static, HAProxy-based Ingress Controllers bring its power to the dynamic Kubernetes environment.

For detailed setup and verification, see: [`kubernetes/haproxy-ingress-controller/README.md`](kubernetes/haproxy-ingress-controller/README.md)

### Choosing an Ingress Controller:

The choice between NGINX, Traefik, HAProxy, or other Ingress Controllers (like GCE Ingress, AWS ALB Ingress Controller) often depends on:
*   **Performance requirements**: HAProxy is often cited for raw performance.
*   **Dynamic configuration needs**: Traefik excels here with its auto-discovery.
*   **Feature set**: Each controller offers unique features and annotations.
*   **Cloud environment**: Cloud providers often have their own optimized Ingress Controllers.
*   **Team familiarity**: Using a tool your team already knows can reduce operational overhead.
