# NGINX Ingress Controller Setup

This directory contains the necessary Kubernetes YAML files to deploy the NGINX Ingress Controller and an example Ingress resource to expose the `nginx-clusterip-service`.

## Files in this Directory:

*   `nginx-ingress-controller-deployment.yaml`: Defines the Deployment for the NGINX Ingress Controller Pods.
*   `nginx-ingress-controller-service.yaml`: Defines the Service (typically LoadBalancer type for external access) for the NGINX Ingress Controller.
*   `nginx-ingress-serviceaccount.yaml`: Defines the ServiceAccount used by the NGINX Ingress Controller Pods.
*   `nginx-ingress-clusterrole.yaml`: Defines the ClusterRole with necessary permissions for the controller to watch Ingress resources, Services, Endpoints, etc.
*   `nginx-ingress-clusterrolebinding.yaml`: Binds the ClusterRole to the ServiceAccount.
*   `nginx-ingressclass.yaml`: Defines the IngressClass resource for NGINX, allowing Ingress resources to specify this controller.
*   `nginx-ingress.yaml`: An example Ingress resource that uses the `nginx` IngressClass to route traffic for `nginx.example.com` to the `nginx-clusterip-service`.

## Setup Steps:

To fully configure the NGINX Ingress Controller and expose the Nginx application:

1.  **Ensure Nginx Application is Deployed:**
    Make sure you have deployed the base Nginx application and its ClusterIP Service from the main `kubernetes` directory:
    ```bash
    kubectl apply -f ../nginx-deployment.yaml
    kubectl apply -f ../nginx-clusterip-service.yaml
    ```

2.  **Deploy NGINX Ingress Controller Components:**
    Apply the RBAC, IngressClass, Deployment, and Service for the NGINX Ingress Controller. It's generally good practice to apply RBAC first.
    ```bash
    kubectl apply -f nginx-ingress-serviceaccount.yaml
    kubectl apply -f nginx-ingress-clusterrole.yaml
    kubectl apply -f nginx-ingress-clusterrolebinding.yaml
    kubectl apply -f nginx-ingressclass.yaml
    kubectl apply -f nginx-ingress-controller-deployment.yaml
    kubectl apply -f nginx-ingress-controller-service.yaml
    ```

3.  **Deploy the NGINX Ingress Resource:**
    Once the controller is running, deploy the Ingress resource that tells the NGINX controller how to route traffic to your Nginx application.
    ```bash
    kubectl apply -f nginx-ingress.yaml
    ```

## Verification:

1.  **Check NGINX Ingress Controller Pods:**
    ```bash
    kubectl get pods -l app.kubernetes.io/name=ingress-nginx
    ```
    You should see one or more running pods.

2.  **Check NGINX Ingress Controller Service:**
    ```bash
    kubectl get svc nginx-ingress-controller-service
    ```
    Note the `EXTERNAL-IP` for the LoadBalancer service. This is the IP address you'll use to access your application. If it shows `<pending>`, your cloud provider is still provisioning the load balancer.

3.  **Check IngressClass:**
    ```bash
    kubectl get ingressclass nginx
    ```
    Ensure the `nginx` IngressClass is present.

4.  **Check Ingress Resource:**
    ```bash
    kubectl get ingress nginx-ingress
    ```
    The `ADDRESS` column should show the external IP of your NGINX Ingress Controller.

5.  **Test Access:**
    *   **Update your `/etc/hosts` file** (or DNS) to map `nginx.example.com` to the `EXTERNAL-IP` obtained from `nginx-ingress-controller-service`.
    *   Open your web browser and navigate to `http://nginx.example.com`. You should see the Nginx welcome page.
