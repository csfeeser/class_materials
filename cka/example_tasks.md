## Task: Create an HPA with scale-down stabilization

In the **default** namespace, create a **HorizontalPodAutoscaler** named **`garnet-hpa`** that targets the Deployment **`garnet-web`**.

Requirements:

* Use **`autoscaling/v2`**
* Set **minimum replicas** to **1**
* Set **maximum replicas** to **4**
* Configure CPU-based scaling so the HPA targets **50% average CPU utilization**
* Configure scale-down behavior so:

  * `spec.behavior.scaleDown.stabilizationWindowSeconds` is set to **30**

---

## Task: Update a ConfigMap and restart a Deployment

In the **default** namespace, an existing Deployment named **`ember-api`** consumes configuration data from a ConfigMap named **`ember-config`**.

A required configuration change has been identified.

Requirements:

* Edit the ConfigMap **`ember-config`** so that the following key has the specified value:

  ```
  FEATURE_FLAG=true
  ```

* Apply the change without recreating the Deployment

* Restart the application by:

  * Scaling the Deployment **`ember-api`** to **0** replicas
  * Scaling the Deployment back to **1** replica

After completing the update, verify that the change is effective by running the following command:

```
curl http://localhost:8080
```

The command should return output indicating that the configuration change was applied successfully.

---

## Task: Create and attach a PersistentVolumeClaim

In the **default** namespace, there is an existing **PersistentVolume** available in the cluster and an existing Deployment named **`onyx-app`**.

The application requires persistent storage.

Requirements:

* Create a **PersistentVolumeClaim** named **`onyx-pvc`**
* The PVC must:

  * Bind to the **existing PersistentVolume**
  * Use the **same `storageClassName`** as the existing PersistentVolume
* Do not modify the PersistentVolume

Update the Deployment **`onyx-app`** so that:

* The PVC **`onyx-pvc`** is mounted into the Pod
* The volume is mounted at:

  ```
  /data
  ```

Ensure that:

* The PVC is in **Bound** state
* The Pod for **`onyx-app`** is running and ready

---

## Task: Add a sidecar container to read application logs

In the **default** namespace, there is an existing Deployment named **`cinder-app`**.
The primary application container writes log output to the following file:

```
/var/log/app.log
```

You are required to expose this log output via a sidecar container.

Requirements:

* Modify the Deployment **`cinder-app`** to include a **sidecar container**

* The sidecar container must:

  * Use the **`busybox`** image
  * Run the following command:

    ```
    tail -n 1 /var/log/app.log
    ```

* Create a shared volume so that:

  * Both containers have access to the same log file
  * The volume is mounted at **`/var/log`** in both containers

* Use an **`emptyDir`** volume for log sharing

Ensure that:

* The Pod is running successfully
* Running `kubectl logs <pod-name> -c <sidecar-container>` displays log output from the application

---

## Task: Fix a Deployment with unschedulable Pods due to resource requests

In the **default** namespace, there is an existing Deployment named **`brimstone-worker`** configured with **3 replicas**.

Only **2 out of 3** Pods are running. The remaining Pod is not starting because the resource **requests** are too high for the available cluster capacity.

Requirements:

* Modify the Deployment **`brimstone-worker`** so that **all 3 replicas** can be scheduled and run successfully
* Adjust **resource requests** to a value that allows scheduling while still keeping sensible node overhead available for system components
* Do not change the replica count

Ensure that:

* All **3 Pods** are in **Running** and **Ready** state
* No Pods remain in **Pending** due to insufficient resources

---
## Task: Select and apply the correct NetworkPolicy

There are two existing namespaces: **`saffron-frontend`** and **`saffron-backend`**.

* A frontend Deployment named **`web`** is running in namespace **`saffron-frontend`**
* A backend Deployment named **`api`** is running in namespace **`saffron-backend`**

The frontend must be able to communicate with the backend, and all other traffic to the backend should remain blocked.

A directory on the workstation contains three NetworkPolicy manifests:

```
/home/student/netpol/
```

Requirements:

* Inspect the existing workloads and labels in both namespaces (for example using `kubectl describe`)
* Review the three NetworkPolicy manifests in `/home/student/netpol/`
* Choose and apply the single manifest that:

  * Allows traffic from the **frontend** workload to the **backend** workload
  * Is not overly permissive (does not allow all sources)
  * Is not overly restrictive (does not block required frontend → backend communication)

Apply the chosen NetworkPolicy to the correct namespace.

Ensure that:

* Frontend Pods can successfully connect to the backend Service
* Unrelated Pods from other namespaces cannot access the backend

---

## Task: Expose an existing Deployment using a NodePort Service

In the **default** namespace, there is an existing Deployment named **`ember-nginx`** running an **nginx** container.

The application is currently running but is not exposed.

Requirements:

* Edit the Deployment **`ember-nginx`** so that the container explicitly defines:

  * `containerPort: 80`
* Create a Service named **`ember-nginx-svc`** that:

  * Is of type **`NodePort`**
  * Exposes port **80**
  * Targets the container's port **80**
* Do not change the container image or command

Ensure that:

* The Deployment Pods are running and ready
* The Service correctly routes traffic to the nginx Pods

---

## Task: Create an Ingress to expose an existing Service

In the **default** namespace, there is an existing Service named **`opal-svc`** that listens on port **80**.

Create an Ingress resource to expose this Service.

Requirements:

* Create an Ingress named **`opal-ingress`**
* Do not assume a specific Ingress controller
* Configure a rule that routes HTTP traffic from:

  * Path `/`
  * To Service **`opal-svc`** on port **80**
* Use default Ingress behavior for all unspecified fields

Ensure that:

* The Ingress object is created successfully
* The Ingress correctly forwards traffic to the Service

---

## Task: Create and set a default StorageClass

Create a **StorageClass** named **`local-path`**.

Requirements:

* The StorageClass must:

  * Use `volumeBindingMode: WaitForFirstConsumer`
* Set **`local-path`** as the **default StorageClass** for the cluster
* Do not modify or delete any existing StorageClasses

Ensure that:

* The StorageClass **`local-path`** exists
* It is marked as the default StorageClass
* New PersistentVolumeClaims without a `storageClassName` will use **`local-path`**

---

## Task: Identify cert-manager CustomResourceDefinitions

The cluster has **cert-manager** installed, which has created several **CustomResourceDefinitions (CRDs)**.

Requirements:

* Identify the CRDs created by cert-manager

* Use the following command to list the CRDs:

  ```
  kubectl get crd
  ```

* Filter the output to include **only cert-manager–related CRDs**

* Save the resulting output to the following file:

  ```
  /home/student/cert-manager-crds.txt
  ```

Ensure that:

* The file **`/home/student/cert-manager-crds.txt`** exists
* It contains the names of the cert-manager CRDs exactly as returned by the command

---

## Task: Replace an existing Ingress with Gateway API resources

In the **default** namespace, there is an existing Ingress named **`opal-ingress`** that exposes an existing Service.

You must migrate this configuration from **Ingress** to **Gateway API**.

Requirements:

* Inspect the existing Ingress **`opal-ingress`** and identify:

  * The host name
  * The path rule(s)
  * The backend Service name
  * The backend Service port

* Create a **Gateway** named **`opal-gw`** that:

  * Uses an existing `gatewayClassName` available in the cluster
  * Provides an HTTP listener on port **80**
  * Uses the following hostname on the listener:

    ```
    host.something.com
    ```

* Create an **HTTPRoute** named **`opal-web-route`** that:

  * Attaches to the Gateway **`opal-gw`**
  * Matches requests for:

    * Host `host.something.com`
    * Path prefix `/web`
  * Routes traffic to Service **`web`** on port **80**

* After verifying correct behavior, delete the original Ingress **`opal-ingress`**

Verify the migration by running the following command:

```
curl -H "Host: host.something.com" http://<GATEWAY_ADDRESS>:80/web
```

Ensure that:

* The Gateway and HTTPRoute are created successfully
* Requests routed through the Gateway reach the **`web`** Service on port **80**
* The original Ingress is removed after validation

---

## Task: Render and install a Helm chart without installing CRDs

A Helm chart repository URL is provided. You must add the repository and deploy a chart from it.

Requirements:

* Add the provided Helm repository and update local chart information

* From the repository, use the chart **`<chart-name>`** at version **`<chart-version>`**

* Render the chart templates locally and save the rendered output to the following file:

  ```
  /home/student/<chart-name>-<chart-version>.yaml
  ```

* Install the chart as a Helm release named **`<release-name>`** into namespace **`<namespace>`**

* Ensure that **CustomResourceDefinitions (CRDs) are not installed** as part of the chart installation

Notes:

* The rendered template file is for inspection and record purposes only
* Use Helm configuration or flags as appropriate to prevent CRD installation

Ensure that:

* The rendered template file exists at the specified location
* The Helm release is installed in the correct namespace
* The workload becomes ready
* No CRDs from the chart are created during the installation

---

## Task: Replace the cluster CNI with a secure alternative

The cluster is currently using an outdated CNI plugin that has been identified as a security risk.

You must install a new CNI plugin to restore reliable Pod networking and support NetworkPolicies.

Two CNI options are provided on the workstation:

* **Flannel** manifest:

  ```
  /home/student/cni/flannel.yaml
  ```
* **Calico** manifest:

  ```
  /home/student/cni/calico.yaml
  ```

Requirements:

* Choose and install **one** of the provided CNIs

* The selected CNI must:

  * Allow **Pod-to-Pod communication**
  * Support **Kubernetes NetworkPolicies**

* Install the version specified in the task:

  ```
  <CNI_VERSION>
  ```

* Do not install both CNIs

Ensure that:

* Cluster networking is functional (Pods can communicate)
* NetworkPolicies are enforceable
* Nodes return to **Ready** state and system Pods are running normally

---

## Task: Create a PriorityClass and assign it to an existing Deployment

The cluster is under resource pressure and Pods may be evicted.

You must ensure a specific workload has higher scheduling priority than other user workloads.

Requirements:

* Create a **PriorityClass** named **`ember-priority`**
* The PriorityClass value must be **one digit lower than the value used by existing user-created PriorityClasses**

  * Determine the existing user-created PriorityClass value(s) in the cluster
  * Set **`ember-priority`** to a value **1 lower** than those values
* Do not modify any existing PriorityClasses
* Update the existing Deployment **`ember-api`** in the **default** namespace to use the new PriorityClass:

  * Set `spec.template.spec.priorityClassName: ember-priority`

Notes:

* After applying this change, it is expected that lower-priority Pods from other Deployments may be **evicted**.

Ensure that:

* The PriorityClass **`ember-priority`** exists with the correct value
* New Pods created by Deployment **`ember-api`** use **`ember-priority`**
* The Deployment **`ember-api`** becomes Running and Ready after the update

---

## Task: Prepare a Linux node for Kubernetes installation

You are preparing a Linux machine to be used as a Kubernetes node.

Requirements:

* Install the container runtime package **`cri-dockerd`** using the provided Debian package
* Ensure required kernel networking parameters are configured for Kubernetes

Configure the following sysctl settings:

```
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.conf.all.forwarding = 1
```

* Persist these settings by creating or updating the file:

  ```
  /etc/sysctl.d/k8s.conf
  ```

* Apply the changes so they take effect immediately

Ensure that:

* The **`cri-dockerd`** package is installed successfully
* The required sysctl values are set and persisted
* The system is correctly configured for Kubernetes networking

---

## Task: Restore a broken single-node cluster after migration

A single-node Kubernetes cluster named **`ember`** is not functioning after a migration.

Notes:

* The previous cluster used an **external etcd**.

Requirements:

* Restore the Kubernetes control plane so that the cluster becomes functional again
* Ensure that `kubectl get nodes` succeeds and shows the node as **Ready**

Ensure that:

* The Kubernetes API server is reachable
* Control plane components are running
* `kubectl get pods -A` returns successfully
