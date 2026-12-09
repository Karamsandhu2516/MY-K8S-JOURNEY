# Kubernetes Operators: CRDs, Custom Resources and Reconciliation

## 1. What is a Kubernetes Operator?

A **Kubernetes Operator** is a software component that uses Kubernetes APIs and controller logic to **automate the lifecycle of an application or system**.

An operator typically combines four things:

| Piece | Role |
|---|---|
| **Custom Resource Definition (CRD)** | Defines a new Kubernetes API resource type |
| **Custom Resource (CR)** | Describes the **desired state** of one instance of that type |
| **Controller** | Watches resources and reconciles actual state with desired state |
| **Reconciliation loop** | Repeatedly checks and corrects the state of the system |

Example: managing a PostgreSQL database. Without an operator you may have to manage by hand:

- Database deployment and configuration
- Persistent storage
- Database users and settings
- Backups and recovery
- Replication and failover
- Version upgrades

A PostgreSQL operator can automate some or many of these operations, depending on its capabilities and configuration.

---

## 2. Why do we need Operators?

Kubernetes already manages Pods, Deployments, Services and other built-in resources. But application-specific operations need extra logic.

A Deployment controller can make sure the right number of Pods exist. It does **not** understand database replication, backup consistency, database-specific failover or safe schema migration.

An operator **encodes application-specific operational knowledge** (the work a human operator or SRE would do) as software.

Common use cases:

- Database lifecycle management
- Backup and restore automation
- Certificate management
- Monitoring stack management
- Message broker administration
- Application upgrades
- Machine learning platform operations
- Cloud infrastructure provisioning

Operators are especially useful for **stateful and complex applications** that need ongoing operational management.

Well-known examples: the Prometheus Operator, cert-manager, Strimzi (Kafka) and CloudNativePG (PostgreSQL).

---

## 3. How an Operator works

```
User creates a Custom Resource
          │
          ▼
Kubernetes API Server
          │
          ▼
Custom Resource stored (in etcd)
          │
          ▼
Operator controller watches for changes
          │
          ▼
Reconciliation loop
          │
          ▼
Create / Update / Delete resources
          │
          ▼
Observe actual state
          │
          ▼
Update status, and retry if needed
```

An operator **continuously** works toward the desired state. It does not run a script once and exit.

Example: you create a custom resource asking for three replicas. The operator creates a Deployment with three replicas and watches whether the application reaches the expected state. If you later change the desired configuration, the operator reconciles the new state.

---

## 4. The reconciliation loop

The reconciliation loop is the **core concept behind Kubernetes controllers and operators**.

It compares:

- **Desired state:** what the user requested
- **Actual state:** what currently exists in the cluster

The controller then takes action to **reduce the difference**.

| Desired state | Actual state | Possible controller action |
|---|---|---|
| 3 replicas | 1 replica | Request 3 replicas |
| Application enabled | Deployment missing | Create the Deployment |
| New configuration | Old configuration | Update managed resources |
| Application removed | Managed resources still exist | Perform configured cleanup |

Controllers are designed to **reconcile repeatedly and tolerate retries**. They must not assume that every event is delivered exactly once or that every operation succeeds right away. They also have to handle failures, permission problems, API errors and resources that are temporarily unavailable.

---

## 5. Under the hood: how it really works

### 5.1 What a CRD does

When you apply a CRD, the API server starts **serving a new REST endpoint** for it. After that, `kubectl` can create, read, update and delete the custom resource like any built-in resource:

```
Built-in:   /api/v1/namespaces/<ns>/pods
Custom:     /apis/apps.example.com/v1/namespaces/<ns>/webapps
```

- The API server stores each custom resource in **etcd**.
- The CRD can include a **schema**, so the API server **validates** custom resources and rejects invalid ones.
- The CRD can enable a **status subresource**, so controllers update `status` separately from `spec`.

A CRD alone only gives you **storage and validation**. It doesn't make anything happen.

### 5.2 What the controller does

A controller is a program (usually running as a Pod in the cluster) built around these parts:

```
API server ──(watch)──► Informer / cache ──► Work queue ──► Reconcile function
                                                               │
                              creates / updates / deletes ◄───┘
                              Deployments, Services, Secrets ...
```

| Part | Purpose |
|---|---|
| **Informer and cache** | Watches the API server for changes and keeps a local copy, so the controller doesn't poll constantly |
| **Work queue** | Collects "this object changed" items, de-duplicates them and retries failures |
| **Reconcile function** | Reads the desired state, compares it with reality and fixes the difference |

### 5.3 Level-triggered, not edge-triggered

A controller doesn't act on "the event that just happened". On every reconcile it looks at the **current state** and decides what is needed. That makes it resilient: if the controller was down for an hour, it simply catches up when it restarts.

The reconcile function should be **idempotent**: running it ten times with the same inputs gives the same result as running it once.

### 5.4 Details real operators handle

| Mechanism | Purpose |
|---|---|
| **Owner references** | Managed objects (such as the Deployment) point to their custom resource, so deleting the custom resource lets Kubernetes **garbage collect** them |
| **Finalizers** | Let the controller run cleanup (for example, remove an external resource) **before** the custom resource is actually deleted |
| **Status and conditions** | Report what the operator observed (`Ready`, `Degraded`, and so on) |
| **Events** | Human-readable messages visible in `kubectl describe` |
| **Leader election** | When several operator replicas run, only one reconciles at a time |
| **RBAC** | The operator's Service Account needs permissions for everything it manages (Day 18 and 19) |

---

## 6. Operator vs Controller vs CRD

These terms are related, but they aren't interchangeable.

| Term | Meaning |
|---|---|
| **CRD** | Defines a custom resource type in the Kubernetes API |
| **Controller** | Watches Kubernetes resources and reconciles actual state toward desired state |
| **Operator** | A controller-based approach that manages an application's **operational lifecycle**, commonly using CRDs and custom resources |

A CRD without a controller can store and validate custom resource objects, but it **cannot implement the application's behavior** on its own.

An operator usually combines a **custom API + controller logic + application-specific operational knowledge**.

> Every operator contains a controller, but not every controller is an operator. The Deployment controller is a controller, but it has no application-specific knowledge.

---

## 7. Operator architecture

A typical operator includes:

- CRD definitions
- Custom resource instances
- The operator controller, running in the cluster
- Deployments, StatefulSets, Services, Secrets and ConfigMaps that the operator manages
- Status reporting and Kubernetes events
- RBAC permissions for the resources it manages

Operators can be installed with **Helm**, **OLM (Operator Lifecycle Manager)**, a vendor-provided installation process, or manually created manifests.

Operators are commonly written with frameworks such as **Kubebuilder**, **Operator SDK** (Go), or libraries in other languages. The exact architecture depends on the operator and the application it manages.

---

## 8. Lab files

The labs use the manifests already in this folder, so they are not repeated here:

| File | Purpose |
|---|---|
| `webapp-crd.yaml` | CRD that defines the `WebApp` resource (`webapps.apps.example.com`) |
| `webapp.yaml` | A `WebApp` custom resource named `demo-webapp` (image `nginx:1.28`, 2 replicas) |

---

## 9. Lab environment and prerequisites

You need a working Kubernetes cluster and `kubectl`.

```bash
kubectl cluster-info
kubectl get nodes
kubectl version
kubectl config current-context
```

Create a working directory:

```bash
mkdir -p ~/operator-lab
cd ~/operator-lab
```

> **Important:** the first labs are a **learning simulation**, not a production operator. They show what reconciliation means **by doing it manually**, before you install a real operator. A real operator runs controller code that watches resources and reconciles changes automatically.

---

## 10. Lab 1: Create a Custom Resource Definition

We'll create a custom resource called **WebApp**. It describes a web application with a requested replica count and container image.

```bash
kubectl apply -f webapp-crd.yaml
```

Wait for the API to be registered:

```bash
kubectl wait \
  --for=condition=Established \
  crd/webapps.apps.example.com \
  --timeout=60s
```

Verify:

```bash
kubectl get crd webapps.apps.example.com
kubectl api-resources --api-group=apps.example.com
```

You have now defined the custom API used in this example. Kubernetes can now store `WebApp` objects.

---

## 11. Lab 2: Create a Custom Resource

```bash
kubectl apply -f webapp.yaml
```

Expected output:

```
webapp.apps.example.com/demo-webapp created
```

Inspect it:

```bash
kubectl get webapps
kubectl describe webapp demo-webapp
kubectl get webapp demo-webapp -o yaml
```

At this point Kubernetes **stores** the custom resource, but **no Deployment is created**.

**Why?** We created a CRD and a custom resource, but we haven't installed a **controller** to reconcile the `WebApp` resource.

> This is the key distinction between **defining an API** and **implementing an operator**.

```
CRD + CR  =  desired state stored in the API
Controller  =  the part that acts on it
```

---

## 12. Lab 3: Simulate reconciliation manually

Now we perform the action a simple operator might take: create a Deployment using the desired state from the custom resource.

Read the desired configuration:

```bash
kubectl get webapp demo-webapp \
  -o jsonpath='{.spec.image}{"\n"}{.spec.replicas}{"\n"}'
```

Expected output:

```
nginx:1.28
2
```

Create a Deployment from those values:

```bash
kubectl create deployment demo-webapp \
  --image=nginx:1.28 \
  --replicas=2
```

Verify:

```bash
kubectl get deployment demo-webapp
kubectl get pods -l app=demo-webapp
```

This shows the relationship between the **desired state in a custom resource** and the **Kubernetes resources a controller could manage**.

But it's still a **manual action**. Kubernetes will not synchronize the `WebApp` custom resource with the Deployment. If you change the custom resource, the Deployment won't change unless a controller implements that behavior.

---

## 13. Lab 4: Change the desired state

Update the custom resource to request three replicas:

```bash
kubectl patch webapp demo-webapp \
  --type=merge \
  -p '{"spec":{"replicas":3}}'
```

Verify the custom resource:

```bash
kubectl get webapp demo-webapp \
  -o jsonpath='{.spec.replicas}{"\n"}'
```

Output:

```
3
```

Now check the Deployment:

```bash
kubectl get deployment demo-webapp
```

It **still has two replicas**, because no real controller exists.

Simulate what a controller would do:

```bash
kubectl scale deployment demo-webapp --replicas=3
kubectl get deployment demo-webapp
kubectl get pods -l app=demo-webapp
```

This illustrates the purpose of reconciliation: **the Deployment should eventually reflect the desired state declared in the WebApp resource.**

A real operator would **detect the change and perform the update itself**, with no manual scaling command.

---
![operators output](images/output.png)





## 15. What a real operator does differently

| In our manual lab | In a real operator |
|---|---|
| You read the `WebApp` and create the Deployment yourself | The controller **watches** `WebApp` objects and creates the Deployment automatically |
| You run `kubectl scale` after changing the spec | The controller sees the spec change and **updates** the Deployment |
| The Deployment is left behind after deleting the `WebApp` | **Owner references or finalizers** clean up |
| Someone deletes the Deployment and it isn't recreated | The controller **notices drift and recreates it** |
| No status on the `WebApp` | The controller writes **status and conditions** |

A good next step is to install a real operator (for example cert-manager or a database operator) and compare it with this lab. Check the operator's own documentation for the supported installation steps.

---

## 16. Common issues

| Symptom | Likely cause |
|---|---|
| `no matches for kind "WebApp"` | The CRD isn't applied yet or isn't `Established`. Apply the CRD first and wait. |
| Custom resource created but nothing happens | No controller is running. A CRD and CR alone don't act. |
| Custom resource rejected with a validation error | It doesn't match the CRD's schema (wrong field or type) |
| `kubectl get webapps` finds nothing | Wrong namespace, or the resource is namespaced and you're looking elsewhere |
| Operator Pod runs but creates nothing | Missing RBAC permissions, check the operator logs for `forbidden` errors |
| Operator Pod in `CrashLoopBackOff` | Check `kubectl logs` and whether its CRDs are installed |
| Deleting the CRD removed all custom resources | Expected. **Deleting a CRD deletes all objects of that type** |
| Custom resource stuck in `Terminating` | A finalizer is waiting for the controller to finish cleanup |

---

## 17. Cleanup

```bash
kubectl delete deployment demo-webapp --ignore-not-found
kubectl delete webapp demo-webapp --ignore-not-found
kubectl delete crd webapps.apps.example.com
```

Delete the custom resources **before** the CRD. Deleting the CRD removes every custom resource of that type.

---

## 18. Interview questions

**1. What is a Kubernetes Operator?**
A controller-based automation that manages the lifecycle of an application, usually using CRDs and custom resources and encoding operational knowledge.

**2. What is a CRD?**
A definition that adds a new resource type to the Kubernetes API. The API server stores and validates objects of that type.

**3. What is the difference between a CRD and an operator?**
A CRD only defines and stores the API. An operator adds a controller that acts on those resources.

**4. What is the reconciliation loop?**
The process of repeatedly comparing desired and actual state and acting to close the difference.

**5. Why must reconcile logic be idempotent?**
Events can be repeated or retried, so running it again with the same inputs must be safe and give the same result.

**6. Why can't a Deployment replace an operator for a database?**
A Deployment keeps Pods running but doesn't understand backups, replication, failover or upgrades.

**7. What happens if you create a custom resource and no controller is installed?**
It is stored, and nothing else happens.

**8. What are owner references and finalizers used for?**
Owner references let Kubernetes garbage collect managed objects. Finalizers let a controller run cleanup before deletion completes.

**9. What happens to custom resources when you delete their CRD?**
All objects of that type are deleted.

**10. Controller vs operator?**
Every operator contains a controller, but a controller isn't necessarily an operator. Operators package application-specific operational knowledge.

---

## 19. Key takeaways

- An **operator** automates an application's lifecycle using a **CRD, custom resources and a controller**.
- A **CRD** defines the API. A **custom resource** states the desired state. The **controller** makes it real.
- The **reconciliation loop** compares desired and actual state and keeps correcting the difference.
- Controllers are **level-triggered and idempotent**, and they must tolerate retries and failures.
- A CRD and CR without a controller are **only stored data**.
- Real operators add owner references, finalizers, status reporting, events, RBAC and leader election.
- Operators are most valuable for **stateful, complex applications** such as databases and message brokers.
- Delete custom resources **before** the CRD.