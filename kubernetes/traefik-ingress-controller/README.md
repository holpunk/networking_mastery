# Traefik Ingress Controller Setup

This directory contains the necessary Kubernetes YAML files to deploy the Traefik Ingress Controller and an example Ingress resource to expose the `nginx-clusterip-service`.

## Files in this Directory:

*   `traefik-deployment.yaml`: Defines the Deployment for the Traefik Ingress Controller Pods.
*   `traefik-service.yaml`: Defines the Service (typically LoadBalancer type for external access) for the Traefik Ingress Controller.
*   `traefik-serviceaccount.yaml`: Defines the ServiceAccount used by the Traefik Ingress Controller Pods.
*   `traefik-clusterrole.yaml`: Defines the ClusterRole with necessary permissions for the controller to watch Ingress resources, Services, Endpoints, etc.
*   `traefik-clusterrolebinding.yaml`: Binds the ClusterRole to the ServiceAccount.
*   `traefik-ingressclass.yaml`: Defines the IngressClass resource for Traefik, allowing Ingress resources to specify this controller.
*   `traefik-nginx-ingress.yaml`: An example Ingress resource that uses the `traefik` IngressClass to route traffic for `nginx.traefik.example.com` to the `nginx-clusterip-service`.

## Setup Steps:

To fully configure the Traefik Ingress Controller and expose the Nginx application:

1.  **Ensure Nginx Application is Deployed:**
    Make sure you have deployed the base Nginx application and its ClusterIP Service from the main `kubernetes` directory:
    ```bash
    kubectl apply -f ../nginx-deployment.yaml
    kubectl apply -f ../nginx-clusterip-service.yaml
    ```

2.  **Deploy Traefik Ingress Controller Components:**
    Apply the RBAC, IngressClass, Deployment, and Service for the Traefik Ingress Controller. It's generally good practice to apply RBAC first.
    ```bash
    kubectl apply -f traefik-serviceaccount.yaml
    kubectl apply -f traefik-clusterrole.yaml
    kubectl apply -f traefik-clusterrolebinding.yaml
    kubectl apply -f traefik-ingressclass.yaml
    kubectl apply -f traefik-deployment.yaml
    kubectl apply -f traefik-service.yaml
    ```

3.  **Deploy the Traefik Ingress Resource:**
    Once the controller is running, deploy the Ingress resource that tells the Traefik controller how to route traffic to your Nginx application.
    ```bash
    kubectl apply -f traefik-nginx-ingress.yaml
    ```

## Verification:

1.  **Check Traefik Ingress Controller Pods:**
    ```bash
    kubectl get pods -l app=traefik
    ```
    You should see one or more running pods.

2.  **Check Traefik Ingress Controller Service:**
    ```bash
    kubectl get svc traefik-ingress-service
    ```
    Note the `EXTERNAL-IP` for the LoadBalancer service. This is the IP address you'll use to access your application. If it shows `<pending>`, your cloud provider is still provisioning the load balancer.

3.  **Check IngressClass:**
    ```bash
    kubectl get ingressclass traefik
    ```
    Ensure the `traefik` IngressClass is present.

4.  **Check Ingress Resource:**
    ```bash
    kubectl get ingress nginx-traefik-ingress
    ```
    The `ADDRESS` column should show the external IP of your Traefik Ingress Controller.

5.  **Test Access:**
    *   **Update your `/etc/hosts` file** (or DNS) to map `nginx.traefik.example.com` to the `EXTERNAL-IP` obtained from `traefik-ingress-service`.
    *   Open your web browser and navigate to `http://nginx.traefik.example.com`. You should see the Nginx welcome page.
    *   You can also access the Traefik dashboard (if enabled) via the `admin` port, usually `http://<EXTERNAL-IP>:8080`.

## Potential Issues and Improvements:

This setup is designed for learning and simplicity. For a production environment, consider the following:

1.  **Security of Traefik Dashboard (`--api.insecure=true` and exposed admin port)**:
    *   The `traefik-deployment.yaml` uses `--api.insecure=true`, which exposes the Traefik dashboard and API without authentication.
    *   The `traefik-service.yaml` exposes the `admin` port (8080) via a `LoadBalancer`, making the insecure API externally accessible.
    *   **Recommendation**: For production, disable `--api.insecure=true` and configure proper authentication (e.g., Basic Auth middleware) for the dashboard. Access the dashboard through a secured Ingress rule or `kubectl port-forward`. Remove the `admin` port from the `LoadBalancer` service.

2.  **High Availability (`replicas: 1`)**:
    *   The `traefik-deployment.yaml` configures only one replica (`replicas: 1`). This creates a single point of failure.
    *   **Recommendation**: For high availability in production, increase the number of replicas to at least 2 or more.

3.  **Resource Management (Missing `resources`)**:
    *   The `traefik-deployment.yaml` is missing `resources` (CPU and memory requests and limits) for the Traefik container.
    *   **Recommendation**: Define appropriate `resources` to ensure stable operation, prevent resource exhaustion, and allow Kubernetes to schedule pods effectively.

4.  **Robustness (Missing Liveness and Readiness Probes)**:
    *   The `traefik-deployment.yaml` lacks `livenessProbe` and `readinessProbe` definitions.
    *   **Recommendation**: Add `livenessProbe` to automatically restart unhealthy containers and `readinessProbe` to ensure traffic is only sent to fully initialized and ready Traefik instances.

5.  **Deprecated API Group in ClusterRole**:
    *   The `traefik-clusterrole.yaml` includes the deprecated `extensions` API group for `ingresses`. While `networking.k8s.io` is also present, it's good practice to remove deprecated API group references.
    *   **Recommendation**: Remove `extensions` from the `apiGroups` list for `ingresses` in `traefik-clusterrole.yaml`.
