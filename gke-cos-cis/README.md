# GKE COS CIS Compliance Demo

This toolkit automates a 2-stage proof-of-concept demonstrating how Google Kubernetes Engine (GKE) utilizes Container-Optimized OS (COS) to enforce Center for Internet Security (CIS) Level 1 and Level 2 benchmarks.

### Included Scripts

- `demo.sh`: The main, interactive 2-stage demo script. Idempotent and safe to rerun (provided you reset the nodes first).
- `reset.sh`: Refreshes the cluster between demos by destroying the hardened VMs and provisioning fresh CIS Level 1 baselines.
- `authorize.sh`: Heals your `kubectl` connection if your Cloud Shell IP changes due to a session timeout.
- `teardown.sh`: Completely tears down all GCP resources (cluster, NAT, VPC) to stop billing.

### Demo Flow

1. **Stage 1 (Baseline):** Scans the default COS nodes, proving they satisfy CIS Level 1 out of the box (~64 Level 1 checks evaluated, 0 failed).
2. **Stage 2 (Enforcement):** Deploys a privileged DaemonSet to harden the nodes via `nsenter`, elevating them to CIS Level 2 (~112 checks evaluated, 0 failed).

### Remarks

#### Why a DaemonSet and not cloud-init?

The COS documentation describes a cloud-init approach using `--metadata-from-file user-data=...`. That works for **bare COS VMs on Compute Engine**. On GKE, `user-data` and `startup-script` are reserved metadata keys used internally by GKE for node bootstrapping, and passing them is rejected at cluster creation. A DaemonSet works instead: it runs on every node, including new ones added by upgrades, repairs or autoscaling, and reruns after a reboot. In production, keep it in the cluster's base configuration. A new node can accept workloads before the DaemonSet finishes, so if that matters, taint the node pool and have the DaemonSet remove the taint once hardening is done (see Google's [node bootstrapping tutorial](https://docs.cloud.google.com/solutions/automatically-bootstrapping-gke-nodes-with-daemonsets)). The demo uses a stock `ubuntu` image for simplicity; for real use, pin a minimal image to a digest.

#### Skipped Checks

The scanner loads more benchmarks than it evaluates. Per [Google's CIS compliance docs](https://docs.cloud.google.com/container-optimized-os/docs/how-to/cis-compliance), the local logging check (`logging-service-running`, CIS 4.1.1.2) is opted out by default, and on milestone 109 and later one IPv6 firewall recommendation (CIS 3.3.1.4) is configured by `cis-level2.service` but not verified. No checks fail.

#### Cloud Shell Timeouts & Master Authorized Networks

The GKE control plane is locked to your Cloud Shell IP. If your session is inactive for 20+ minutes, Google assigns a new IP and `kubectl` commands fail with a `dial tcp i/o timeout`. Run `./authorize.sh` to whitelist your new IP automatically.

#### The "Ghost" DaemonSet (Why you must use `reset.sh`)

Once `demo.sh` runs, the Level 2 settings stay on the nodes until they are replaced, and the DaemonSet reapplies them after a reboot. Running `demo.sh` again on the same cluster without resetting will show Level 2 results in Stage 1. Always run `./reset.sh` between demos. It deletes the DaemonSet, scales the node pool to 0, and scales back to 2 to provision fresh Level 1 nodes.
