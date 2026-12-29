# 01. Manual Pod Scheduling in Kubernetes

**Level:** Beginner to advanced  
**CKA relevance:** Workloads & Scheduling  
**Interview focus:** kube-scheduler, `spec.nodeName`, Binding API, placement trade-offs

## Table of Contents

1. [What is manual scheduling?](#1-what-is-manual-scheduling)
2. [Real-life example](#2-real-life-example)
3. [Why and when do we use it?](#3-why-and-when-do-we-use-it)
4. [Architecture and flow](#4-architecture-and-flow)
5. [Implementation](#5-implementation)
6. [Technical deep dive](#6-technical-deep-dive)
7. [Hands-on labs](#7-hands-on-labs)
8. [Interview questions](#8-interview-questions)
9. [Scenarios and troubleshooting](#9-scenarios-and-troubleshooting)
10. [MCQs](#10-mcqs)
11. [Revision cheat sheet](#11-revision-cheat-sheet)

## 1. What is manual scheduling?

Manual scheduling means assigning a Pod directly to a particular node rather than allowing the normal kube-scheduler placement process to choose a node.

The simplest mechanism is `spec.nodeName`.

**Interview answer:**  
"Manual scheduling is a way to assign a Pod to a specific Kubernetes node by setting `spec.nodeName`. The Pod is already assigned to a node, so it bypasses the normal kube-scheduler selection and binding workflow. The kubelet on the selected node then attempts to make the Pod run."

## 2. Real-life example

A school has several classrooms. Normally, a teacher allocates students to classrooms. If the principal directly assigns one student to Classroom B, that is analogous to specifying `nodeName`.

| Real life | Kubernetes |
|---|---|
| School | Cluster |
| Classroom | Node |
| Student | Pod |
| Teacher allocating students | kube-scheduler |
| Direct assignment | `spec.nodeName` |

## 3. Why and when do we use it?

Useful for controlled experiments, learning, and certain administrative or diagnostic cases. It is usually not the preferred mechanism for normal production application placement.

For production placement policies, prefer scheduler-aware mechanisms such as node affinity, node selectors, taints/tolerations, and resource requests.

Without a manual assignment, a Pod with no `spec.nodeName` is normally considered for scheduling by kube-scheduler, assuming the scheduler is running and the Pod is eligible.

## 4. Architecture and flow

### Normal scheduling

```mermaid
flowchart TD
  A[Create Pod] --> B[kube-apiserver]
  B --> C[Pod persisted in etcd]
  C --> D[kube-scheduler observes unscheduled Pod]
  D --> E[Filter feasible nodes]
  E --> F[Score feasible nodes]
  F --> G[Bind Pod to selected node]
  G --> H[kubelet observes assigned Pod]
  H --> I[Container runtime starts containers]
```

### Manual nodeName assignment

```mermaid
flowchart TD
  A[Create Pod with nodeName] --> B[kube-apiserver]
  B --> C[Pod persisted with node assignment]
  C --> D[kube-scheduler does not select a node]
  D --> E[Selected node kubelet observes Pod]
  E --> F[Container runtime attempts startup]
```

The API server and etcd are still involved. Manual assignment does not bypass the Kubernetes API.

## 5. Implementation

Check nodes:

```bash
kubectl get nodes -o wide
```

Create `nginx-manual.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-manual
spec:
  nodeName: worker-node-1
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

Apply and verify:

```bash
kubectl apply -f nginx-manual.yaml
kubectl get pod nginx-manual -o wide
kubectl describe pod nginx-manual
```

The `NODE` column should show `worker-node-1`.

Generate a starting manifest imperatively:

```bash
kubectl run nginx-manual --image=nginx:1.27   --dry-run=client -o yaml > nginx-manual.yaml
```

Edit the generated manifest and add `nodeName` under `spec`, then apply it.

## 6. Technical deep dive

### 6.1 Does kube-scheduler schedule this Pod?

The normal scheduler workflow handles Pods that have not already been assigned to a node. When `spec.nodeName` is set, the Pod is already assigned and is not handled as a normal unscheduled Pod by kube-scheduler.

### 6.2 Does it check CPU and memory fit?

No normal scheduler resource-fit filtering is performed for this direct assignment. The node may still be unable to start the workload or may experience resource pressure. The kubelet, runtime, kernel and node resource conditions still matter.

### 6.3 Does it respect taints?

Direct `nodeName` assignment bypasses the scheduler's normal taint filtering. This does not mean every other admission, kubelet, runtime, or node-level condition is bypassed.

### 6.4 What if the node does not exist?

The API server can accept a Pod that names a node which is not present. If no kubelet for that node can observe the Pod, it will remain Pending.

Check:

```bash
kubectl get nodes
kubectl get pod nginx-manual -o wide
kubectl describe pod nginx-manual
```

### 6.5 Can an existing Pod be moved by changing nodeName?

Do not plan to move an assigned Pod by editing `spec.nodeName`; the field is not normally mutable for an already assigned Pod. Recreate the Pod or update the owning controller's Pod template and let it create replacement Pods.

### 6.6 What happens if the node fails?

A Pod does not migrate itself to another node. A controller such as a Deployment may create replacement Pods, but if its template hardcodes the same `nodeName`, the replacements still target that node. This is a common reason to avoid hardcoded node assignment in production Deployments.

### 6.7 Binding API

Kubernetes also provides a Pod binding subresource for explicitly binding an unassigned Pod to a node. A Binding object is submitted to the Pod's binding endpoint; simply applying a Binding manifest as an ordinary standalone resource is not the correct operation.

Illustrative Binding object:

```yaml
apiVersion: v1
kind: Binding
metadata:
  name: example-pod
  namespace: default
target:
  apiVersion: v1
  kind: Node
  name: worker-node-1
```

The API operation targets:

```text
POST /api/v1/namespaces/default/pods/example-pod/binding
```

It requires suitable authorization.

## 7. Hands-on labs

### Lab 1 — Basic manual placement

**Target time:** 5 minutes

Task: Create an Nginx Pod named `nginx-manual` on `worker-node-1`.

Before starting, confirm the node exists:

```bash
kubectl get nodes
```

Try to write the YAML yourself.

<details>
<summary>Show solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-manual
spec:
  nodeName: worker-node-1
  containers:
    - name: nginx
      image: nginx:1.27
```

```bash
kubectl apply -f nginx-manual.yaml
kubectl get pods -o wide
kubectl describe pod nginx-manual
```

</details>

### Lab 2 — Generate YAML quickly

**Target time:** 5 minutes

Task: Generate an Nginx Pod manifest using `kubectl run`, then add manual node assignment.

<details>
<summary>Show solution</summary>

```bash
kubectl run nginx-manual --image=nginx:1.27   --dry-run=client -o yaml > nginx.yaml
vim nginx.yaml
```

Add under `spec`:

```yaml
nodeName: worker-node-2
```

Then:

```bash
kubectl apply -f nginx.yaml
kubectl get pod nginx-manual -o wide
```

</details>

### Lab 3 — Troubleshoot a nonexistent node

**Target time:** 8 minutes

Task: Create a Pod with `nodeName: worker-node-999`. Explain why it remains Pending and correct it.

<details>
<summary>Show solution</summary>

```bash
kubectl get nodes
kubectl describe pod nginx-wrong
kubectl get pod nginx-wrong -o yaml
```

Identify that the requested node does not exist. For an already assigned Pod, recreate it with a valid node:

```bash
kubectl delete pod nginx-wrong
```

Update the manifest to use an existing node, then:

```bash
kubectl apply -f nginx-wrong.yaml
kubectl get pod nginx-wrong -o wide
```

</details>

## 8. Interview questions

### Basic

**Q1. What is manual scheduling?**

"Manual scheduling assigns a Pod directly to a specific node using `spec.nodeName`, instead of letting kube-scheduler choose the node."

**Q2. Which component normally selects a node?**

"kube-scheduler selects a suitable node for an unscheduled Pod. It evaluates scheduling constraints and available resources."

**Q3. How do you verify placement?**

"`kubectl get pods -o wide` shows the node on which the Pod is assigned."

### Intermediate

**Q4. Does nodeName bypass kube-scheduler?**

"Yes. The Pod already has a node assignment, so it does not go through the normal scheduler filtering, scoring and binding workflow."

**Q5. Does it bypass the API server?**

"No. The API server still receives, validates and persists the Pod object."

**Q6. What if the node does not exist?**

"The API server can accept the Pod object, but no kubelet will process it if the named node is absent. The Pod remains Pending."

**Q7. Does nodeName respect NoSchedule taints?**

"It bypasses the scheduler's normal taint filtering. That does not guarantee the Pod will run successfully."

### Advanced

**Q8. Does it check CPU and memory requests?**

"It bypasses the scheduler's resource-fit check. The kubelet and node still have to run the workload, so resource pressure or startup failures can occur."

**Q9. Can a Pod be moved by changing nodeName?**

"An already assigned Pod cannot normally be moved by editing nodeName. I would recreate it or update the owning controller's Pod template."

**Q10. Would you use nodeName in a production Deployment?**

"Generally not. It creates a dependency on one specific node. I would prefer node affinity, node selectors, taints and tolerations, and appropriate resource requests."

**Q11. What is the Binding API?**

"It is an API subresource for explicitly binding an unassigned Pod to a node. It is different from setting nodeName at Pod creation."

## 9. Scenarios and troubleshooting

| Symptom | Checks | Likely cause | Corrective direction |
|---|---|---|---|
| Pod Pending | `kubectl describe pod` | Named node absent | Use an existing node |
| Pod assigned but not running | Pod events, node status, kubelet logs | Node or runtime issue | Diagnose kubelet/runtime |
| Pod does not move after node failure | `kubectl get pod -o wide` | Hardcoded nodeName | Remove fixed assignment and use scheduling policy |
| Pod placed on overloaded node | `kubectl describe node` | Scheduler resource-fit check bypassed | Use scheduler-managed placement and realistic requests |

Useful commands:

```bash
kubectl get pods -o wide
kubectl describe pod nginx-manual
kubectl get nodes -o wide
kubectl describe node worker-node-1
kubectl get events --sort-by=.metadata.creationTimestamp
```

On the affected node:

```bash
sudo systemctl status kubelet
sudo journalctl -u kubelet -n 100 --no-pager
```

### Production prevention

- Avoid hardcoding nodeName for ordinary application workloads.
- Use label-based placement policies.
- Set realistic CPU and memory requests.
- Monitor Node Ready and pressure conditions.
- Use multiple replicas and resilient placement for highly available applications.

## 10. MCQs

1. Which field assigns a Pod directly to a node?  
   A. `nodeSelector` B. `nodeName` C. `schedulerName` D. `hostNetwork`  
   **Answer: B**

2. Which component normally selects a node?  
   A. kubelet B. kube-proxy C. kube-scheduler D. etcd  
   **Answer: C**

3. Does direct nodeName assignment use normal scheduler resource-fit filtering?  
   A. Yes B. No  
   **Answer: B**

4. What if the named node does not exist?  
   A. Automatic migration B. Pod remains Pending C. Pod runs on control plane  
   **Answer: B**

5. What API mechanism can bind an existing unassigned Pod?  
   A. Binding API B. ConfigMap C. DaemonSet  
   **Answer: A**

## 11. Revision cheat sheet

| Item | Remember |
|---|---|
| Manual placement | `spec.nodeName` |
| Normal node selection | kube-scheduler |
| Pod execution | kubelet and container runtime |
| Verification | `kubectl get pods -o wide` |
| Scheduler resource filtering | Bypassed by direct nodeName assignment |
| Node failure | No automatic Pod migration |
| Production alternative | Node affinity / nodeSelector / taints and tolerations |
| Existing Pod movement | Recreate; do not rely on editing nodeName |

### Strong spoken interview answer

"If I need to assign a Pod to a particular worker node, I can set `spec.nodeName` in the Pod manifest. This directly assigns the Pod and bypasses the normal kube-scheduler filtering and scoring process. The kubelet on that node then attempts to run it. I would avoid hardcoding nodeName for normal production workloads because it reduces scheduling flexibility and can affect availability. For production placement, I generally prefer node affinity, node selectors and taints/tolerations."

### My experience

- Environment: `[MY EXAMPLE]`
- Number of nodes: `[MY EXAMPLE]`
- Workload: `[MY EXAMPLE]`
- Why a particular node was selected: `[MY EXAMPLE]`
- Verification and result: `[MY EXAMPLE]`

### Completion checklist

- [ ] Explain manual scheduling simply.
- [ ] Explain normal scheduler flow.
- [ ] Create a Pod using nodeName.
- [ ] Generate YAML with dry-run.
- [ ] Verify node placement.
- [ ] Explain resource-fit and taint-filter bypass.
- [ ] Explain node failure behaviour.
- [ ] Troubleshoot a nonexistent node.
- [ ] Compare nodeName with nodeSelector and node affinity.
