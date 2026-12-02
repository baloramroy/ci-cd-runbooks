# Part 2: Create the Kubernetes Cluster

## Installation Overview

This part covers the process of creating a Kubernetes cluster using `kubeadm`.

The cluster creation process consists of the following steps:

| Step | Purpose |
|---|---|
| 1. Initialize the Control Plane | Initialize the Kubernetes control plane using `kubeadm init`. |
| 2. Configure kubectl | Configure kubectl to communicate with the Kubernetes cluster. |
| 3. Install the CNI Plugin | Deploy the Container Network Interface (CNI) plugin to enable Pod networking. |
| 4. Join Worker Nodes | Join the worker nodes to the Kubernetes cluster using the `kubeadm join` command. |
| 5. Verify the Cluster | Verify node status and confirm that the cluster is operational. |


## 1. Initialize the Control Plane

Initialize the Kubernetes control plane on the `k8s-master` node using `kubeadm init`.

### 1.1 Initialize the Kubernetes Cluster

Run the following command on the control-plane node (`k8s-master`):

```bash
kubeadm init \
  --apiserver-advertise-address=192.168.0.71 \
  --pod-network-cidr=10.244.0.0/16
```

**Command parameters:**

- `--apiserver-advertise-address`: Specifies the IP address that the API server advertises to other Kubernetes nodes.
- `--pod-network-cidr`: Defines the IP address range allocated for Kubernetes Pods.

### 1.2 Verify Control Plane Initialization

After successful initialization, kubeadm displays a message confirming that the control plane has initialized successfully.

The output also provides:
- Commands to configure `kubectl`.
- The `kubeadm join` command required to add worker nodes.

> [!IMPORTANT]
> Save the complete `kubeadm join` command. You will need it when joining the worker nodes in a later step.

> Do not run `kubeadm init` on the worker nodes.


## Step 2: Configure kubectl

After successfully initializing the control plane, configure `kubectl` on the `k8s-master` node.

`kubectl` is the command-line tool used to communicate with the Kubernetes API server and manage cluster resources.

### 2.1 Configure kubectl for the Root User

If you are logged in as the `root` user, run:

```
mkdir -p $HOME/.kube

cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

chown $(id -u):$(id -g) $HOME/.kube/config
```

**Command explanation:**

- `mkdir -p $HOME/.kube` – Creates the `.kube` directory in the root user's home directory.
- `cp -i /etc/kubernetes/admin.conf $HOME/.kube/config` – Copies the Kubernetes administrator configuration file to the default kubectl configuration location.
- `chown $(id -u):$(id -g) $HOME/.kube/config` – Sets ownership of the configuration file to the current user.

### 2.2 Verify kubectl Configuration

Run:

```
kubectl cluster-info
```

Then check the node status:

```
kubectl get nodes
```

**Expected result:**

The control-plane node should appear in the output.

Note: The node may show NotReady at this stage. This is expected because the Calico CNI plugin has not yet been installed.

### 2.3 Configure kubectl for a Non-Root User (Optional)

If you want to manage the cluster using a regular Linux user instead of root, run the following commands as that user:

```
mkdir -p $HOME/.kube

sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

> [!IMPORTANT]\
> The `admin.conf` file contains administrator credentials for the Kubernetes cluster. Keep it secure and do not share it with unauthorized users.

**Verification checklist**

- `kubectl` is configured successfully.
- `kubectl cluster-info` displays the cluster information.
- `kubectl get nodes` displays `k8s-master`.
- The node may still be `NotReady` until Calico is installed.


## Step 3: Install the Calico CNI Plugin

After initializing the control plane and configuring `kubectl`, the next step is to install the Calico Container Network Interface (CNI) plugin.

Calico provides Pod networking and enables communication between Pods running across different Kubernetes nodes.

**Objective:** Deploy Calico on the Kubernetes cluster and verify that the control-plane node becomes `Ready`.

**Where to execute:** Run all commands in this section on the `k8s-master` node.

### 3.1 Install Calico Custom Resource Definitions (CRDs)

CRDs extend the Kubernetes API and allow Kubernetes to manage Calico-specific resources.

Since our cluster uses Kubernetes v1.37, use the v3 CRD manifest:

```
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/v3_projectcalico_org.yaml
```

Verify:

```
kubectl get crds | grep projectcalico
```

### 3.2 Install the Tigera Operator

The Tigera Operator manages the Calico installation and its lifecycle inside the Kubernetes cluster.

Run:

```
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/tigera-operator.yaml
```

Verify the operator:

```
kubectl get pods -n tigera-operator
```

Wait until the operator Pod reaches `Running`.

### 3.3 Download the Calico Custom Resources

Download the custom resource configuration:

```
curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/custom-resources.yaml
```

Open the downloaded file:

```
vim custom-resources.yaml
```

Find the following configuration:

```
spec:
  calicoNetwork:
    ipPools:
      - blockSize: 26
        cidr: 192.168.0.0/16
```

Change the CIDR to match the Pod network configured during `kubeadm init`:

```
spec:
  calicoNetwork:
    ipPools:
      - blockSize: 26
        cidr: 10.244.0.0/16
```

Save and exit.

> [!IMPORTANT]\
> The Calico IP pool CIDR must match the Pod network CIDR specified in `kubeadm init`. Our lab uses `10.244.0.0/16`.

### 3.4 Deploy Calico

Apply the custom resource configuration:

```
kubectl create -f custom-resources.yaml
```

Verify the installation:

```
kubectl get pods -n calico-system
```

The Calico components will take some time to initialize.

### 3.5 Verify Calico Installation

Check the Calico installation status:

```
kubectl get tigerastatus
```

Check all cluster Pods:

```
kubectl get pods -A
```

Check node status:

```
kubectl get nodes
```

**Expected result**

- Calico components should reach `Running`.
- The control-plane node should eventually become `Ready`.
- Kubernetes system Pods should become operational.

> [!NOTE]\
> If the node remains `NotReady`, check the Calico Pod status and logs before proceeding to the next step.

### Verification checklist

- Calico CRDs installed.
- Tigera Operator installed and running.
- Calico custom resource configured with `10.244.0.0/16`.
- Calico components running.
- Control-plane node status is `Ready`.


## Step 4: Join Worker Nodes to the Kubernetes Cluster

After successfully installing Calico and verifying that the control-plane node is `Ready`, the next step is to join the worker nodes to the Kubernetes cluster.

The `kubeadm join` command connects a worker node to the control plane and registers it as part of the cluster.

**Objective:** Join `k8s-worker01` and `k8s-worker02` to the Kubernetes cluster.

**Where to execute:** Generate the join command on `k8s-master`, then execute it separately on both worker nodes.

### 4.1 Generate the Worker Join Command

On the control-plane node (`k8s-master`), run:

```
kubeadm token create --print-join-command
```

Example output:

```
kubeadm join 192.168.0.71:6443 \
  --token abcdef.0123456789abcdef \
  --discovery-token-ca-cert-hash sha256:<generated-hash>
```

**Command explanation:**

- `kubeadm join` – Connects a node to the Kubernetes cluster.
- `192.168.0.71:6443` – Control-plane API server address and port.
- `--token` – Authentication token used by the joining node.
- `--discovery-token-ca-cert-hash` – Verifies the identity of the control-plane CA certificate.

> [!IMPORTANT]\
> The token and CA certificate hash are generated values. Use the actual output from your control-plane node. Do not use the example values.

### 4.2 Join the First Worker Node

Log in to `k8s-worker01` and execute the complete join command generated in Section 4.1.

Example:

```
kubeadm join 192.168.0.71:6443 \
  --token <your-token> \
  --discovery-token-ca-cert-hash sha256:<your-generated-hash>
```

Wait for the command to complete successfully.

### 4.3 Join the Second Worker Node

Log in to `k8s-worker02` and execute the same join command.

```
kubeadm join 192.168.0.71:6443 \
  --token <your-token> \
  --discovery-token-ca-cert-hash sha256:<your-generated-hash>
```

Each worker node must execute the join command separately.

### 4.4 Verify Worker Node Registration

Return to the control-plane node (`k8s-master`) and run:

```
kubectl get nodes -o wide
```

**Expected result:**

| Node         | Role          | Expected Status |
| ------------ | ------------- | --------------- |
| k8s-master   | control-plane | Ready           |
| k8s-worker01 | worker        | Ready           |
| k8s-worker02 | worker        | Ready           |

Check all system Pods:

```
kubectl get pods -A
```

Verify that the Calico components are running:

```
kubectl get pods -n calico-system
```

> [!NOTE]\
> It may take a few minutes for newly joined worker nodes to become `Ready` while Kubernetes and Calico components initialize.

### Verification checklist

- Join command generated successfully on the control-plane node.
- `k8s-worker01` joined successfully.
- `k8s-worker02` joined successfully.
- All three nodes appear in `kubectl get nodes`.
- All three nodes show `Ready`.
- Calico Pods are running.

**Next:** Step 5 – Verify the Kubernetes Cluster.

Once all three nodes are `Ready`, we can perform the final cluster verification before moving on to deploying workloads.

## Step 5: Verify the Kubernetes Cluster

After joining both worker nodes, perform the final verification to ensure that the Kubernetes cluster is operational and all components are functioning correctly.

**Objective:** Verify node health, system components, Calico networking, and Kubernetes API connectivity.

**Where to execute:** Run all verification commands on the control-plane node (`k8s-master`).

### 5.1 Verify Cluster Nodes

Check all registered nodes:

```
kubectl get nodes -o wide
```

**Expected result:**

| Node         | Role          | Status |
| ------------ | ------------- | ------ |
| k8s-master   | control-plane | Ready  |
| k8s-worker01 | worker        | Ready  |
| k8s-worker02 | worker        | Ready  |

All three nodes should show `Ready` status.

### 5.2 Verify Kubernetes System Pods

Check Pods across all namespaces:

```
kubectl get pods -A
```

Verify that the following components are running:

- CoreDNS
- kube-proxy
- etcd
- kube-apiserver
- kube-controller-manager
- kube-scheduler
- Calico components

> [!NOTE]\
> Some components, such as the control-plane components, run as static Pods in the `kube-system` namespace.

### 5.3 Verify Calico Networking

Check Calico Pods:

```
kubectl get pods -n calico-system
```

Check Calico installation status:

```
kubectl get tigerastatus
```

The Calico components should report healthy status.

### 5.4 Verify Cluster Information

Check the Kubernetes cluster information:

```
kubectl cluster-info
```

Check the Kubernetes version:

```
kubectl version
```

Check the available cluster resources:

```
kubectl get nodes
kubectl get namespaces
```

### 5.5 Verify Node Resource Information

Check resource capacity and allocation information for each node:

```
kubectl describe nodes
```

Pay attention to:

- CPU capacity and allocatable resources.
- Memory capacity and allocatable resources.
- Node conditions.
- Pod capacity.
- Container runtime information.

### 5.6 Final Cluster Verification

Run:

```
kubectl get nodes
kubectl get pods -A
kubectl get tigerastatus
```

Expected outcome

- All three nodes are `Ready`.
- Kubernetes system Pods are operational.
- Calico networking components are healthy.
- The Kubernetes API server is accessible.
- No unexpected `Pending`, `CrashLoopBackOff`, or `Error` Pods remain.

### Verification Checklist

- All three Kubernetes nodes are registered.
- All nodes show `Ready`.
- CoreDNS Pods are running.
- kube-proxy Pods are running.
- Calico components are healthy.
- Kubernetes API server is accessible.
- Node resource information is available.

## Part 2 Completion

You have now completed the Kubernetes cluster installation using `kubeadm`.


# Kubernetes Cluster — Final Lab Architecture

```mermaid
graph TB
    subgraph CLUSTER["☸️ Kubernetes Cluster (kubeadm)"]
        subgraph CP["🎛️ k8s-master — Control Plane"]
            M["k8s-master<br/>192.168.0.71<br/>✅ Ready"]
        end

        subgraph WORKERS["🖥️ Worker Nodes"]
            W1["k8s-worker01<br/>192.168.0.72<br/>✅ Ready"]
            W2["k8s-worker02<br/>192.168.0.73<br/>✅ Ready"]
        end

        M -->|manages| W1
        M -->|manages| W2
    end

    subgraph SPECS["⚙️ Cluster Specifications"]
        S1["Container Runtime: containerd"]
        S2["Cluster Bootstrap: kubeadm"]
        S3["Networking: Calico"]
        S4["Pod Network: 10.244.0.0/16"]
    end

    CLUSTER --> SPECS
```

**Important:** This verification confirms the cluster installation. It does not yet test actual Pod-to-Pod or cross-node application connectivity. We can validate that with a practical networking test when we move to workload deployment.
