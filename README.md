# Kubernetes MongoDB + Mongo Express Setup

## Overview

This project sets up:

* A MongoDB database inside a Kubernetes cluster
* A Mongo Express UI to interact with the database
* Secure credential handling using Kubernetes Secrets
* Internal and external services for communication

---

## 1. Create MongoDB Deployment

Start by defining a MongoDB Deployment YAML file.

This will run a MongoDB container inside the cluster.

---

## 2. Handle Credentials Securely

Since deployment files are usually committed to a repository, **do not hardcode usernames and passwords**.

Instead, use **Kubernetes Secrets**.

---

## 3. Create a Secret

Encode your credentials using base64:

```bash
echo -n 'username' | base64
```

Example output:

```
dXNlcm5hbWU=
```

For password:

```bash
echo -n 'password' | base64
```

Example output:

```
cGFzc3dvcmQ=
```

---

## 4. Apply Secret to Cluster

Create a Secret YAML file using the encoded values and apply it:

```bash
kubectl apply -f mongodb-secret.yaml
```

---

## 5. Create MongoDB Service

Create a **ClusterIP Service** for MongoDB so it can be accessed internally within the cluster.

This allows other pods (like Mongo Express) to communicate with MongoDB using the service name.

---

## 6. Deploy Mongo Express

Create a Deployment for Mongo Express and configure environment variables using the secret:

* `ME_CONFIG_MONGODB_ADMINUSERNAME`
* `ME_CONFIG_MONGODB_ADMINPASSWORD`
* `ME_CONFIG_MONGODB_SERVER` (should point to MongoDB service)

---

## 7. Expose Mongo Express Externally

Create a Service of type **LoadBalancer**:

```yaml
type: LoadBalancer
```

### What this does:

* Assigns an **external IP address** (in cloud environments)
* Opens a **NodePort** on each node
* Routes external traffic to the Mongo Express pod

---

## 8. Understanding Networking

### ClusterIP

* Internal IP used inside the cluster
* Used for pod-to-pod communication

### NodePort

* Opens a port on every node
* Allows external access via:

  ```
  <NodeIP>:<NodePort>
  ```

### LoadBalancer

* Provides both:

  * External IP (public access)
  * Internal ClusterIP
* Internally still uses NodePort

---

## 9. Minikube Notes

In Minikube:

* External IP will show as `<pending>`
* To access the service, run:

```bash
minikube service mongo-express-service
```

This opens the service in your browser.

---

## 10. Verify Services

Example output:

```
mongo-express-service   LoadBalancer   10.109.124.203   <pending>   8081:30000/TCP
```

* `8081` → Service port
* `30000` → NodePort (external access)

---

## 11. Restart Deployments (if needed)

If credentials or configs change:

```bash
kubectl rollout restart deployment mongo-express
kubectl rollout restart deployment mongodb
```

---

## 12. Troubleshooting

If login fails:

* Double-check username/password in Secret
* Ensure environment variables match Secret keys
* Restart deployments after updating secrets

---

## Summary

* Use **Secrets** for sensitive data
* Use **ClusterIP** for internal services (MongoDB)
* Use **LoadBalancer** for external access (Mongo Express)
* In Minikube, use `minikube service` to access apps

---
