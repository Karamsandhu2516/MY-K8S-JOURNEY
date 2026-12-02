# Day 21: Pod Security Admission (PSA)

![Pod Security Admission diagram](psa-diagram.png)

## 1. What is Pod Security Admission?

**Pod Security Admission (PSA)** is a built-in Kubernetes **admission controller** that enforces Pod security requirements when workloads are **created or updated**.

It prevents Pods from running with unsafe configurations, such as privileged containers or other settings that violate the security policy applied to their **namespace**.

Example: in a production cluster, you want to make sure application teams can't deploy containers that run as root or request excessive privileges.

PSA uses three predefined security levels:

| Level | Meaning |
|---|---|
| **Privileged** | Unrestricted. For workloads that genuinely need broad privileges |
| **Baseline** | Prevents known privilege escalations while allowing common container workloads |
| **Restricted** | Stronger requirements that follow security-hardening best practices |

PSA is **built into Kubernetes**. You don't need to install a separate admission webhook.

---

## 2. Why do we need Pod Security Admission?

On Day 20 we learned how **Security Contexts** configure individual Pods and containers. But setting secure options manually in every manifest isn't enough: a developer can forget a setting or deploy an unsafe workload by accident.

PSA lets cluster administrators **enforce security policy at the namespace level**.

Real-world use cases:

- Preventing privileged containers in application namespaces.
- Enforcing restricted workload configurations.
- Separating development and production security requirements.
- Warning developers about workloads that violate a security standard.
- Blocking non-compliant workloads before they run.

Example policy per namespace (an illustration, not a rule):

| Namespace | Security policy |
|---|---|
| `development` | Baseline enforcement |
| `testing` | Restricted warnings and auditing |
| `production` | Restricted enforcement |

The right configuration depends on your workloads and operational needs.

> **Security Context vs PSA:** a Security Context **sets** the security options on a Pod. PSA **checks** that Pods meet a standard. PSA doesn't change your manifest.

---

## 3. How it works under the hood

PSA runs as a **validating admission plugin inside the kube-apiserver**.

```
kubectl apply (create/update a Pod)
   │
   ▼
Authentication   Who are you?
   │
   ▼
Authorization    Are you allowed to create Pods here? (RBAC)
   │
   ▼
Admission        Pod Security Admission:
   │               1. Look up the Pod's NAMESPACE LABELS
   │               2. Find the level for each mode (enforce / audit / warn)
   │               3. Check the Pod spec against that standard
   ▼
Result: stored  /  stored with a warning  /  rejected (403 Forbidden)
```

Key points:

- The policy lives in **labels on the namespace**, in the form `pod-security.kubernetes.io/<mode>: <level>`.
- PSA **validates only**. It never rewrites a Pod to make it compliant.
- The three modes are evaluated **independently**, each with its own level.
- If no label is set for a mode, that mode isn't applied (a namespace with no labels is effectively `privileged`, unless the cluster has defaults configured).
- **Existing Pods are not evicted** when you add or change a label. It affects Pods that are created or updated afterward.
- Updates that don't change security-relevant fields don't trigger a violation.
- Cluster admins can configure **exemptions** (certain users, namespaces or runtime classes) in the API server's admission configuration. System namespaces are commonly exempted.

### Workloads like Deployments

`enforce` rejects **Pods**. If you create a **Deployment** in an enforcing namespace, the Deployment itself is accepted, but its ReplicaSet can't create the Pods. You then see a Deployment with 0 ready replicas and the errors in `kubectl describe replicaset` or `kubectl get events`. The `warn` and `audit` modes do check workload templates, so you often get a warning at apply time.

### Version pinning

Each mode can pin the policy version with a label like `pod-security.kubernetes.io/<mode>-version`. The default is `latest`, which is why the messages in the lab output say `baseline:latest` and `restricted:latest`. Pinning keeps behavior stable across cluster upgrades.

---

## 4. The three Pod Security Standards

| Standard | Purpose |
|---|---|
| **Privileged** | No restrictions |
| **Baseline** | Blocks known privilege escalations; supports common application workloads |
| **Restricted** | Strict hardening best practices |

### 1. Privileged (least restrictive)

- Allows workloads without the restrictions of Baseline or Restricted.
- For workloads that genuinely need extensive privileges, such as some infrastructure and system-level components (CNI plugins, node agents).
- Use carefully: it provides the least security restriction.

### 2. Baseline (moderate)

- **Prohibits privileged containers.**
- Restricts dangerous host settings such as host namespaces (`hostNetwork`, `hostPID`, `hostIPC`) and host path volumes.
- Limits Linux capabilities that can be added.
- A reasonable starting point for general-purpose workloads.

### 3. Restricted (strongest)

Everything in Baseline, plus:

| Requirement | Meaning |
|---|---|
| **No privilege escalation** | `allowPrivilegeEscalation` must be `false` |
| **Drop capabilities** | Containers must drop `ALL` capabilities (adding back only a very small allowed set) |
| **Run as non-root** | `runAsNonRoot` must be `true` |
| **Seccomp profile** | Must be `RuntimeDefault` or `Localhost` |
| **Limited volume types** | Only a safe set of volume types is allowed |

The exact requirements depend on the policy version being enforced. Restricted may need extra configuration before existing applications comply, and many images that run as root (including the default NGINX image) **won't pass** unchanged.

> **Important:** Restricted is not a switch that secures a Pod. PSA **validates** a workload against the standard. It does not fix an insecure manifest.

### What each level blocks

| Setting | Privileged | Baseline | Restricted |
|---|---|---|---|
| Privileged container | Allowed | **Blocked** | **Blocked** |
| Host namespaces, host paths | Allowed | **Blocked** | **Blocked** |
| Root user | Allowed | Allowed | **Blocked** |
| Privilege escalation | Allowed | Allowed | **Blocked** |
| Unrestricted capabilities | Allowed | Partly limited | **Blocked** |
| Missing seccomp profile | Allowed | Allowed | **Blocked** |

> Remember: **Privileged, Baseline and Restricted** are the three *standards*. **enforce, audit and warn** are the *modes* that decide how Kubernetes applies them.

---

## 5. The three modes

The modes are configured independently, and each can use a different level.

| Mode | Behavior |
|---|---|
| **enforce** | **Rejects** Pods that violate the selected standard |
| **audit** | Allows the request, but records violations in the **audit log** annotations (if API auditing is configured) |
| **warn** | Allows the request, but returns a **warning to the client** |

Example: a namespace can **enforce `baseline`** while **warning about `restricted`** violations. Teams then discover issues before moving to a stricter policy.

Label format:

```
pod-security.kubernetes.io/<mode>: <level>
```

- Modes: `enforce`, `audit`, `warn`
- Levels: `privileged`, `baseline`, `restricted`
- Optional: `pod-security.kubernetes.io/<mode>-version` to pin a Kubernetes minor version

### Safe rollout strategy

1. Start with **`warn`** and **`audit`** at the target level.
2. Review the warnings and fix the workloads.
3. Add **`enforce`** once the warnings stop.

Preview the effect of a stricter label on existing Pods without applying it:

```bash
kubectl label --dry-run=server --overwrite namespace psa-baseline \
  pod-security.kubernetes.io/enforce=restricted
```

The server prints warnings for existing Pods that would violate the new level.

---

## 6. Lab files

This lab uses the manifests already in this folder, so they are not repeated here:

| File | Purpose |
|---|---|
| `baseline-pod.yaml` | A normal NGINX Pod (`baseline-nginx`) in `psa-baseline` |
| `privileged-pod.yaml` | A BusyBox Pod (`privileged-pod`) with `privileged: true` in `psa-baseline` |

---

## 7. Lab environment

### Step 1: Check the Kubernetes version

```bash
kubectl version
```

PSA is stable and enabled by default starting with Kubernetes **1.25**. Older or customized clusters may need extra configuration.

### Step 2: Create the lab namespaces

```bash
kubectl create namespace psa-privileged
kubectl create namespace psa-baseline
kubectl create namespace psa-restricted
kubectl get namespaces
```

We'll apply different policies to these namespaces. In this lab we use `psa-baseline`.

---

## 8. Lab 1: Apply the Baseline policy

### Step 1: Label the namespace

```bash
kubectl label namespace psa-baseline \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/warn=restricted
```

What the three labels mean:

- **enforce=baseline**: reject Pods that break Baseline.
- **audit=restricted**: record Restricted violations in audit annotations (if audit logging is configured).
- **warn=restricted**: warn the client about Restricted violations.

### Step 2: Verify the labels

```bash
kubectl get namespace psa-baseline --show-labels
```

You should see the three `pod-security.kubernetes.io` labels.

### Step 3: Deploy a normal Pod

```bash
kubectl apply -f baseline-pod.yaml
kubectl get pods -n psa-baseline
```

A standard NGINX Pod passes Baseline, so the Pod is **created**. But because the namespace also has `warn=restricted`, you get a **warning** like this:

```
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false
(container "nginx" must set securityContext.allowPrivilegeEscalation=false),
unrestricted capabilities (container "nginx" must set securityContext.capabilities.drop=["ALL"]),
runAsNonRoot != true (pod or container "nginx" must set securityContext.runAsNonRoot=true),
seccompProfile (pod or container "nginx" must set securityContext.seccompProfile.type
to "RuntimeDefault" or "Localhost")
pod/baseline-nginx created
```

How to read it:

| Part of the message | Meaning |
|---|---|
| `Warning:` | It's a **warning**, not an error. The Pod was still created (`pod/baseline-nginx created`) |
| `restricted:latest` | The policy that **would** be violated: the Restricted standard, latest version (from `warn=restricted`) |
| `allowPrivilegeEscalation != false` | The container doesn't forbid privilege escalation |
| `capabilities.drop=["ALL"]` | The container doesn't drop all Linux capabilities |
| `runAsNonRoot != true` | The container isn't set to run as non-root |
| `seccompProfile` | No seccomp profile is set |

This is the "enforce Baseline, warn about Restricted" pattern doing exactly what it is meant to do.

> **Admission success and application readiness are separate.** The API can accept a Pod that later fails to schedule or run.

---

## 9. Lab 2: Block a privileged container

A **privileged container** receives extensive privileges from the container runtime and can weaken the isolation between the container and its host.

```bash
kubectl apply -f privileged-pod.yaml
```

Expected: Kubernetes **rejects** the Pod because a privileged container violates Baseline:

```
Error from server (Forbidden): error when creating "privileged-pod.yaml": pods "privileged-pod"
is forbidden: violates PodSecurity "baseline:latest": privileged
(container "app" must not set securityContext.privileged=true)
```

How to read it:

- **`Forbidden`**: admission rejected the request (an `enforce` result).
- **`baseline:latest`**: the standard that was violated.
- **`privileged (container "app" must not set securityContext.privileged=true)`**: exactly what's wrong and which container.

Compare the two results:

| Pod | Result | Why |
|---|---|---|
| `baseline-nginx` | Created, with a warning | Passes Baseline (enforce). Fails Restricted, so only a warning (warn) |
| `privileged-pod` | **Rejected** | Fails Baseline, which is enforced |

---

## 10. Troubleshooting from this lab: Pod stuck in Pending

In the lab output, `baseline-nginx` stayed `Pending` for a long time with `NODE` showing `<none>`. **That was not a PSA problem.** PSA had already admitted the Pod (`created`). The Pod was Pending because of **scheduling**.

The cause was a node taint:

```bash
kubectl describe node k8s-worker-1 | grep -A3 "Taints:"
```

```
Taints:             dedicated=demo:NoSchedule
```

A `NoSchedule` taint stops Pods without a matching toleration from being scheduled on that node (Day 15). After removing the taint, the Pod scheduled and became `Running`:

```bash
kubectl taint nodes k8s-worker-1 dedicated-
kubectl get pods -n psa-baseline
```

This is the "admission success vs readiness" point in practice: **admission** (PSA) and **scheduling** (taints, resources) are different stages.

Debug order for a stuck Pod:

1. `kubectl describe pod <pod> -n <ns>`: check the Events section.
2. Was it **rejected** (Forbidden: admission problem) or **created but Pending** (scheduling problem)?
3. If Pending: check taints, node selectors, resources and PVCs.

---

## 11. Common issues

| Symptom | Likely cause |
|---|---|
| `Error from server (Forbidden): ... violates PodSecurity` | The Pod breaks the **enforced** level. Fix the Pod spec or relax the label |
| `Warning: would violate PodSecurity ...` but the Pod is created | A `warn` (or audit) level is stricter than the enforced one. Informational |
| Pod created but `Pending` | Scheduling issue (taints, resources, selectors), not PSA |
| Deployment shows 0 ready Pods, no error on `apply` | `enforce` blocked the **Pods** the ReplicaSet creates. Check `kubectl describe rs` and events |
| Existing Pods still run after adding an enforce label | Labels affect new and updated Pods, not Pods already running |
| App fails under Restricted: `runAsNonRoot` or permission errors | The image runs as root. Use a non-root image or configure the user and filesystem permissions |
| Label has no effect | Typo in the label key or value, or PSA disabled on an older or customized cluster |
| System component blocked | Don't enforce strict levels on system namespaces; exemptions are configured by admins |

---

## 12. Cleanup

```bash
kubectl delete namespace psa-privileged psa-baseline psa-restricted
```

If you tainted a node for testing and haven't removed it yet:

```bash
kubectl taint nodes k8s-worker-1 dedicated-
```

---

## 13. PSA vs other policy tools

| Tool | Notes |
|---|---|
| **Pod Security Admission** | Built in. Three fixed standards, namespace labels, validate only |
| **PodSecurityPolicy (PSP)** | The old mechanism. **Removed in Kubernetes 1.25**, replaced by PSA |
| **ValidatingAdmissionPolicy**, **Kyverno**, **OPA Gatekeeper** | Custom, fine-grained policies (and, with some tools, mutation) when the three standards aren't enough |

PSA is simple and broad. Use the other tools when you need custom rules.

---

## 14. Interview questions

**1. What is Pod Security Admission?**
A built-in admission controller that validates Pods against the Pod Security Standards using namespace labels.

**2. What are the three Pod Security Standards?**
Privileged, Baseline and Restricted.

**3. What are the three modes?**
`enforce` (reject), `audit` (record in the audit log) and `warn` (warn the client).

**4. Does PSA modify Pods to make them secure?**
No. It only validates. It never rewrites a manifest.

**5. How do you configure PSA for a namespace?**
With labels in the form `pod-security.kubernetes.io/<mode>: <level>`.

**6. What replaced PodSecurityPolicy?**
Pod Security Admission, which is stable and on by default from Kubernetes 1.25.

**7. Difference between a Security Context and PSA?**
A Security Context sets security options on Pods and containers. PSA checks that Pods meet a security standard.

**8. A Deployment is accepted but no Pods appear in an enforcing namespace. Why?**
`enforce` rejects the Pods the ReplicaSet creates, not the Deployment itself. Check ReplicaSet events.

**9. How do you roll out a stricter policy safely?**
Start with `warn` and `audit`, fix the warnings, then enable `enforce`. Preview with `kubectl label --dry-run=server`.

**10. Does adding an enforce label evict running Pods?**
No. It only affects Pods that are created or updated afterwards.

---

## 15. Key takeaways

- **PSA** is a built-in admission controller that enforces Pod security standards **per namespace** using labels.
- Three standards: **Privileged, Baseline, Restricted**. Three modes: **enforce, audit, warn**.
- PSA **validates only**. A Security Context is what actually sets the secure options.
- A common pattern is **enforce baseline, warn and audit restricted**, then tighten over time.
- `enforce` blocks **Pods**, so for Deployments the failure shows up at the ReplicaSet.
- Existing Pods aren't evicted by new labels.
- **Admission and scheduling are separate stages.** A Pending Pod that was `created` is a scheduling problem, not a PSA one.
- For custom rules beyond the three standards, use ValidatingAdmissionPolicy, Kyverno or OPA Gatekeeper.

---

## 16. Lab output

My terminal output from this lab: namespace labeled, a normal Pod admitted with a Restricted warning, the Pending issue caused by a node taint and its fix, and the privileged Pod rejected by Baseline.

![Lab output](output.png)