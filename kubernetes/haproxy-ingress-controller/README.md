# HAProxy Ingress Controller Setup

This directory contains the necessary Kubernetes YAML files to deploy the HAProxy Ingress Controller and an example Ingress resource to expose the `nginx-clusterip-service`.

## Files in this Directory:

*   `haproxy-ingress-controller-deployment.yaml`: Defines the Deployment for the HAProxy Ingress Controller Pods.
*   `haproxy-ingress-service.yaml`: Defines the Service (typically LoadBalancer type for external access) for the HAProxy Ingress Controller.
*   `haproxy-ingress-serviceaccount.yaml`: Defines the ServiceAccount used by the HAProxy Ingress Controller Pods.
*   `haproxy-ingress-clusterrole.yaml`: Defines the ClusterRole with necessary permissions for the controller to watch Ingress resources, Services, Endpoints, etc.
*   `haproxy-ingress-clusterrolebinding.yaml`: Binds the ClusterRole to the ServiceAccount.
*   `haproxy-ingressclass.yaml`: Defines the IngressClass resource for HAProxy, allowing Ingress resources to specify this controller.
*   `haproxy-nginx-ingress.yaml`: An example Ingress resource that uses the `haproxy` IngressClass to route traffic for `nginx.haproxy.example.com` to the `nginx-clusterip-service`.

## Setup Steps:

To fully configure the HAProxy Ingress Controller and expose the Nginx application:

1.  **Ensure Nginx Application is Deployed:**
    Make sure you have deployed the base Nginx application and its ClusterIP Service from the main `kubernetes` directory:
    ```bash
    kubectl apply -f ../nginx-deployment.yaml
    kubectl apply -f ../nginx-clusterip-service.yaml
    ```

2.  **Deploy HAProxy Ingress Controller Components:**
    Apply the RBAC, IngressClass, Deployment, and Service for the HAProxy Ingress Controller. It's generally good practice to apply RBAC first.
    ```bash
    kubectl apply -f haproxy-ingress-serviceaccount.yaml
    kubectl apply -f haproxy-ingress-clusterrole.yaml
    kubectl apply -f haproxy-ingress-clusterrolebinding.yaml
    kubectl apply -f haproxy-ingressclass.yaml
    kubectl apply -f haproxy-ingress-controller-deployment.yaml
    kubectl apply -f haproxy-ingress-service.yaml
    ```

3.  **Deploy the HAProxy Ingress Resource:**
    Once the controller is running, deploy the Ingress resource that tells the HAProxy controller how to route traffic to your Nginx application.
    ```bash
    kubectl apply -f haproxy-nginx-ingress.yaml
    ```

## Verification:

1.  **Check HAProxy Ingress Controller Pods:**
    ```bash
    kubectl get pods -l app.kubernetes.io/name=haproxy-ingress
    ```
    You should see one or more running pods.

2.  **Check HAProxy Ingress Controller Service:**
    ```bash
    kubectl get svc haproxy-ingress-service
    ```
    Note the `EXTERNAL-IP` for the LoadBalancer service. This is the IP address you'll use to access your application. If it shows `<pending>`, your cloud provider is still provisioning the load balancer.

3.  **Check IngressClass:**
    ```bash
    kubectl get ingressclass haproxy
    ```
    Ensure the `haproxy` IngressClass is present.

4.  **Check Ingress Resource:**
    ```bash
    kubectl get ingress nginx-haproxy-ingress
    ```
    The `ADDRESS` column should show the external IP of your HAProxy Ingress Controller.

5.  **Test Access:**
    *   **Update your `/etc/hosts` file** (or DNS) to map `nginx.haproxy.example.com` to the `EXTERNAL-IP` obtained from `haproxy-ingress-service`.
    *   Open your web browser and navigate to `http://nginx.haproxy.example.com`. You should see the Nginx welcome page.
