# Run the Playbooks

## Overview

This document describes the typical execution flow for provisioning and for day-2 compute-node operations.

The standard cluster creation flow remains:

1. Run [`playbooks/0_setup.yaml`](../playbooks/0_setup.yaml)
2. Run [`playbooks/1_create_lpar.yaml`](../playbooks/1_create_lpar.yaml) if new LPARs are required
3. Run [`playbooks/2_create_kvm_host.yaml`](../playbooks/2_create_kvm_host.yaml) if new KVM hosts are required
4. Run [`playbooks/3_setup_kvm_host.yaml`](../playbooks/3_setup_kvm_host.yaml)
5. Run [`playbooks/4_create_bastion.yaml`](../playbooks/4_create_bastion.yaml)
6. Run [`playbooks/5_setup_bastion.yaml`](../playbooks/5_setup_bastion.yaml)
7. Run [`playbooks/6_create_nodes.yaml`](../playbooks/6_create_nodes.yaml)
8. Run [`playbooks/7_ocp_verification.yaml`](../playbooks/7_ocp_verification.yaml)

## Standard cluster creation flow

### 1. Initial setup

Run [`playbooks/0_setup.yaml`](../playbooks/0_setup.yaml) first.

This playbook:
- validates the inventory input
- installs required controller dependencies
- generates [`inventories/default/hosts`](../inventories/default/hosts)
- adds eligible day-2 hypervisors to the [`day2_hosts`](../inventories/default/hosts) section when [`day2_compute_node`](../inventories/default/group_vars/all.yaml) is defined and the referenced host_vars files have `setup_host: true`

Example:

```bash
ansible-playbook -i inventories/default playbooks/0_setup.yaml
```

If no eligible day-2 hypervisors are defined, the [`day2_hosts`](../inventories/default/hosts) section is omitted.

### 2. Create LPARs if needed

If your KVM hosts must be created first, run [`playbooks/1_create_lpar.yaml`](../playbooks/1_create_lpar.yaml).

```bash
ansible-playbook -i inventories/default playbooks/1_create_lpar.yaml
```

### 3. Create KVM hosts if needed

## 0 Setup Playbook
### Overview
First-time setup of the Ansible Controller, the machine running Ansible.
### Outcomes
* Packages and Ansible Galaxy collections are confirmed to be installed properly.
* host_vars files are confirmed to match KVM host(s) hostnames.
* Ansible inventory is templated out and working properly.
* SSH key generated for Ansible passwordless authentication.
* SSH agent is setup on the Ansible Controller.
* Ansible SSH key is copied to the file server.
### Notes
* You can use an existing SSH key as your Ansible key, or have Ansible create one for you. It is highly recommended to use one without a passphrase.
## 1 Create LPAR Playbook
### Overview
Creation of one to three Logical Partitions (LPARs), depending on your configuration. Uses the Hardware Management Console (HMC) API, so your system must be in Dynamic Partition Manager (DPM) mode.
### Outcomes
* One to three LPARs created.
* One to two Networking Interface Cards (NICs) attached per LPAR.
* One to two storage groups attached per LPAR.
* LPARs are in 'Stopped' state.
### Notes
* Recommend opening the HMC via web-browser to watch the LPARs come up.
## 2 Create KVM Host Playbook
### Overview
First-time start-up of Red Hat Enterprise Linux installed natively on the LPAR(s). Uses the Hardware Management Console (HMC) API, so your system must be in Dynamic Partition Manager (DPM) mode. Configuration files are passed to the file server and RHEL is booted and then kickstarted for fully automated setup.
### Outcomes
* LPAR(s) started up in 'Active' state.
* Configuration files (cfg, ins, prm) for the KVM host(s) are on the file server in the provided configs directory.
### Notes
* Recommended to open the HMC via web-browser to watch the Operating System Messages for each LPAR as they boot in order to debug any potential problems.
## 3 Setup KVM Host Playbook
### Overview
Configures the RHEL server(s) installed natively on the LPAR(s) to act as virtualization hypervisor(s) to host the virtual machines that make up the eventual cluster.
### Outcomes
* Ansible SSH key is copied to all KVM hosts for passwordless authentication.
* RHEL subscription is auto-attached to all KVM hosts.
* Software packages specified in group_vars/all.yaml have been installed.
* Cockpit console enabled for Graphical User Interface via web browser. Go to http://kvm-ip-here:9090 to view it.
* TigerVNC server is configured and enabled for remote desktop administration. Connect with a VNC client at kvm-ip-here:5901 (display :1).
* Libvirt is started and enabled.
* Logical volume group that was created during kickstart is extended to fill all available space.
* A macvtap bridge has been created on the host's networking interface.
### Notes
* If you're using a pre-existing LPAR, take a look at roles/configure_storage/tasks/main.yaml to make sure that the commands that will be run to extend the logical volume will work. Storage configurations can vary widely. The values there are the defaults from using autopart during kickstart. Also be aware that if lpar.storage_group_2.auto_config is True, the role roles/configure_storage/tasks/main.yaml will be non-idempotent. Meaning, it will fail if you run it twice.
## 4 Create Bastion Playbook
### Overview
Creates bastion nodes listed in `bastion_nodes` (all.yaml). Each bastion is defined by its own
`host_vars` file. The playbook inspects each bastion's `bastion.type` key and dispatches to the
correct role automatically — `create_bastion` for KVM bastions and `create_bastion_zvm` for
z/VM bastions. Multiple bastions and multiple hypervisor hosts are all handled in a single run.

See [Bastion on z/VM Feature Guide](bastion-on-zvm.md) for full variable reference and
configuration details.
### Outcomes
* **KVM bastions**: kickstart configuration files are templated to the file server; `virt-install`
  creates and boots the VM on the designated KVM host; SSH connectivity is verified.
* **z/VM bastions**: a kickstart file and a Python boot script (tessia-baselib) are generated and
  executed on the designated z/VM host; the guest is booted from the RHEL ISO; SSH connectivity
  is verified.
* Bastion VM(s) are left running and ready for `5_setup_bastion.yaml`.
### Notes
* Set `bastion.create: false` in a bastion's `host_vars` file to skip creation and use a
  pre-existing server instead.
* For KVM bastions, Cockpit on the KVM host (`http://<kvm-ip>:9090`) is useful for watching
  the VM come up. Sign in, enable administrative access, then click the Virtual Machines tab.
* For z/VM bastions, `tessia-baselib` and its Python dependencies must be installed on the
  z/VM host (included in `pkgs_zvm`, installed during `3_setup_kvm_host.yaml` or separately).
* If any kickstart or network variable is wrong, the bastion won't boot — double-check
  the `bastion.*` values in the host_vars file before running.
## 5 Setup Bastion Playbook
### Overview
Configuration of the bastion to host essential infrastructure services for the cluster.
This playbook is **idempotent** — it can be safely run against a freshly created bastion or against an existing one (e.g. when `env.bastion.create: false` or on a re-run).

* **Fresh bastion**: DNS zone files and the HAProxy configuration are templated out from scratch and all node entries are added.
* **Existing bastion**:
  * **DNS**: Only this cluster's zone entries are updated; all other zones and named options are preserved. A dated backup of `named.conf` is created before any change.
  * **HAProxy**: `haproxy.cfg` is always fully re-templated after a dated backup. The cluster's `listen` blocks are wrapped in `# BEGIN <cluster>` / `# END <cluster>` markers. Because all ports (6443, 22623, 443, 80) bind to `*`, only **one OCP cluster** can be served per bastion at a time. Multi-cluster port assignment is planned for a future release.

In both cases the result is a correctly configured, non-duplicated set of DNS and HAProxy entries reflecting the current inventory.

### Outcomes
* Ansible SSH key copied to bastion for passwordless authentication.
* Software packages specified in group_vars/all.yaml have been installed.
* An OCP-specific SSH key is generated for passing into the install-config (then passed to the nodes).
* Firewall is configured to permit traffic through the necessary ports.
* Domain Name Server (DNS) configured to resolve cluster's IP addresses and APIs. Only done if `env.bastion.options.dns` is true. Idempotent — safe to re-run against a bastion with an existing named configuration.
* DNS is checked to make sure all the necessary Fully Qualified Domain Names, including APIs resolve properly. Also ensures outside access is working.
* High Availability Proxy (HAProxy) load balancer is configured. Only done if `env.bastion.options.loadbalancer.on_bastion` is true. Idempotent — safe to re-run against a bastion with an existing HAProxy configuration.
* If the the cluster is to be highly available (meaning spread across more than one LPAR), an OpenVPN server is setup on the bastion to allow for the KVM hosts to communicate between eachother. OpenVPN clients are configured on the KVM hosts.
* CoreOS rootfs is pulled to the bastion if not already there.
* OCP client and installer are pulled down if not there already.
* oc, kubectl and openshift-install binaries are installed.
* OCP install-config is templated and backed up. In disconnected mode, if platform is mirrored (currently only legacy), image content source policy and additionalTrustBundle is also patched.
* Manifests are created.
* OCP install directory found at `ocpinst_dir` (default ~/ocpinst, i.e. /root/ocpinst for root) is created and populated with necessary files.
* Ignition files for the bootstrap, control, and compute nodes are transferred to HTTP-accessible directory for booting nodes.
### Notes
* The stickiest part is DNS setup and get_ocp role at the end.
* DNS and HAProxy configuration is handled by the [`setup_bastion_services`](../roles/setup_bastion_services/) role. See the README for a full description of the fresh vs. existing bastion logic and available modes.
## 6 Create Nodes Playbook
### Overview
OCP cluster's nodes are created and the control plane is bootstrapped.
### Outcomes
* CoreOS initramfs and kernel are pulled down.
* Control nodes are created and bootstrapped.
* Bootstrap has been created, done its job connecting the control plane, and is then destroyed.
* Compute nodes are created, as many as is specified in groups_vars/all.yaml.
* Infra nodes, if defined in group_vars/all.yaml have been created, but are at this point essentially just compute nodes.
### Notes
* To watch the bootstrap do its job connecting the control plane: first, SSH to the bastion, then change to root (sudo -i), from there SSH to the bootstrap node as user 'core' (e.g. ssh core@bootstrap-ip). Once you're in the bootstrap run 'journalctl -b -f -u release-image.service -u bootkube.service'. Expect many errors as the control planes come up. You're waiting for the message 'bootkube.service complete'
* If the cluster is highly available, the bootstrap node will be created on the last (usually third) KVM host in the group. Since the bastion is on the first host, this was done to spread out the load.
## 7 OCP Verification Playbook
### Overview
Final steps of waiting for and verifying the OpenShift cluster to complete its installation.
### Outcomes
* Certificate Signing Requests (CSRs) have been approved.
* All nodes are in ready state.
* All cluster operators are available.
* OpenShift installation is verified to be complete.
* Temporary credentials and URL are printed to allow easy first-time login to the cluster.
### Notes
* These steps may take a long time and the tasks are very repetitive because of that.
* If your cluster has a very large number of compute nodes or insufficient resources, more rounds of approvals and time may be needed for these tasks.
* If you made it this far, congratulations!
* To install a new cluster, copy your inventory directory, change the default in the ansible.cfg, change the variables, and start again. With all the customizations to the playbooks you made along the way still intact.

# Additional Playbooks

## Power Bastion Playbook (power_bastion.yaml)
### Overview
Start, stop, or restart bastion VMs without re-creating them. Works for both KVM and z/VM
bastions. The action is controlled by the `bastion_action` extra variable.
### Usage
```
# Start all bastions listed in bastion_nodes
ansible-playbook playbooks/power_bastion.yaml --ask-vault-pass \
  --extra-vars "bastion_action=start"

# Stop all bastions
ansible-playbook playbooks/power_bastion.yaml --ask-vault-pass \
  --extra-vars "bastion_action=stop"

# Restart all bastions
ansible-playbook playbooks/power_bastion.yaml --ask-vault-pass \
  --extra-vars "bastion_action=restart"
```
`bastion_action` must be one of `start`, `stop`, or `restart`. The default is `start`.
### Outcomes
* **start**: KVM bastions started with `virsh start`; z/VM guests booted from disk via tessia-baselib. SSH connectivity waited for in both cases.
* **stop**: KVM bastions gracefully shut down (with `virsh destroy` fallback); z/VM guests stopped via `systemctl poweroff` (with `vmcp force logoff` fallback).
* **restart**: stop followed by start as above.
### Notes
* The playbook is idempotent — starting an already-running VM or stopping an already-stopped VM is handled gracefully.
* See [Bastion on z/VM Feature Guide](bastion-on-zvm.md) for full details.

## Delete Cluster Nodes Playbook (delete_cluster_nodes.yaml)
### Overview
* Use this playbook to delete all cluster nodes (bootstrap, control, compute, and infra nodes) from the configured KVM hosts based on your `inventories/default/group_vars/all.yaml` configuration.
* This is useful when you need to tear down the cluster nodes while keeping the bastion and infrastructure intact.

### Usage
To delete all cluster nodes from all configured KVM hosts:
```
ansible-playbook playbooks/delete_cluster_nodes.yaml
```

To delete nodes from a specific KVM host only, use tags:
```
ansible-playbook playbooks/delete_cluster_nodes.yaml --tags kvm_host_1
ansible-playbook playbooks/delete_cluster_nodes.yaml --tags kvm_host_2
ansible-playbook playbooks/delete_cluster_nodes.yaml --tags kvm_host_3
```

### Outcomes
* All cluster nodes (bootstrap, control, compute, and infra) are destroyed and undefined from the configured KVM hosts.
* Virtual machine storage is removed.
* A summary message is displayed upon completion.

### Notes
* This playbook does **NOT** delete:
    * The bastion node
    * Network configurations
    * Storage pools
    * DNS or HAProxy configurations
* To verify deletion, run `virsh list --all` on each KVM host.
* The playbook uses the existing `delete_nodes` role which safely handles non-existent VMs.
* If you need to reinstall the cluster after deletion, use the `reinstall_cluster.yaml` playbook or run playbooks 6 and 7.

## Create additional compute nodes (create_compute_node.yaml) and delete compute nodes (delete_compute_node.yaml)
### Overview

* In case you want to add additional compute nodes in a day-2 operation to your cluster or delete existing compute nodes in your cluster,
run these playbooks. Currently we support only **env.network_mode** `macvtap` for these two playbooks.
We recommand to create a new config file for the additional compute node with such parameters:

```bash
ansible-playbook -i inventories/default playbooks/2_create_kvm_host.yaml
```

### 4. Configure KVM hosts

Run [`playbooks/3_setup_kvm_host.yaml`](../playbooks/3_setup_kvm_host.yaml).

This playbook configures:
- the primary KVM hosts from the main inventory
- any eligible day-2 hypervisors listed in [`day2_hosts`](../inventories/default/hosts)

Example:

```bash
ansible-playbook -i inventories/default playbooks/3_setup_kvm_host.yaml
```

### 5. Create the bastion

Run [`playbooks/4_create_bastion.yaml`](../playbooks/4_create_bastion.yaml).

```bash
ansible-playbook -i inventories/default playbooks/4_create_bastion.yaml
```

### 6. Configure the bastion

Run [`playbooks/5_setup_bastion.yaml`](../playbooks/5_setup_bastion.yaml).

This playbook configures bastion services such as DNS, HAProxy, HTTPD, and firewall rules.

Example:

```bash
ansible-playbook -i inventories/default playbooks/5_setup_bastion.yaml
```

### 7. Create cluster nodes

Run [`playbooks/6_create_nodes.yaml`](../playbooks/6_create_nodes.yaml).

```bash
ansible-playbook -i inventories/default playbooks/6_create_nodes.yaml
```

### 8. Verify the cluster

Run [`playbooks/7_ocp_verification.yaml`](../playbooks/7_ocp_verification.yaml).

```bash
ansible-playbook -i inventories/default playbooks/7_ocp_verification.yaml
```

## Day-2 compute-node workflow

Day-2 compute nodes are defined through host_vars files referenced by [`day2_compute_node`](../inventories/default/group_vars/all.yaml).

Example in [`inventories/default/group_vars/all.yaml`](../inventories/default/group_vars/all.yaml):

```yaml
day2_compute_node:
  - example-day2-node
```

The referenced file must exist in [`inventories/default/host_vars`](../inventories/default/host_vars), for example:
- [`inventories/default/host_vars/compute-day2.yaml.template`](../inventories/default/host_vars/compute-day2.yaml.template)
- [`inventories/default/host_vars/example-day2-node.yaml`](../inventories/default/host_vars/example-day2-node.yaml)

### Day-2 preparation flow

If the day-2 node uses a hypervisor that must be prepared, run these playbooks in order:

1. [`playbooks/0_setup.yaml`](../playbooks/0_setup.yaml)
2. [`playbooks/3_setup_kvm_host.yaml`](../playbooks/3_setup_kvm_host.yaml)
3. [`playbooks/5_setup_bastion.yaml`](../playbooks/5_setup_bastion.yaml)

Why this is required:
- [`playbooks/0_setup.yaml`](../playbooks/0_setup.yaml) refreshes [`inventories/default/hosts`](../inventories/default/hosts) and rebuilds [`day2_hosts`](../inventories/default/hosts)
- [`playbooks/3_setup_kvm_host.yaml`](../playbooks/3_setup_kvm_host.yaml) configures the hypervisor when `setup_host: true`
- [`playbooks/5_setup_bastion.yaml`](../playbooks/5_setup_bastion.yaml) reconciles bastion DNS and HAProxy entries for the day-2 nodes when:
  - `dns: true`
  - `loadbalancer.on_bastion: true`

If a day-2 node is removed from [`day2_compute_node`](../inventories/default/group_vars/all.yaml) and [`playbooks/5_setup_bastion.yaml`](../playbooks/5_setup_bastion.yaml) is rerun, the bastion reconciliation removes obsolete DNS and HAProxy entries.

### Create a single day-2 compute node

After the preparation flow is complete, create the node with [`playbooks/create_compute_node.yaml`](../playbooks/create_compute_node.yaml).

```bash
ansible-playbook -i inventories/default playbooks/create_compute_node.yaml
```

This playbook:
- loads the first entry from [`day2_compute_node`](../inventories/default/group_vars/all.yaml)
- reads the matching host_vars file
- creates the VM on the referenced hypervisor
- uses `disk_size` when defined
- otherwise falls back to [`env.cluster.nodes.compute.disk_size`](../inventories/default/group_vars/all.yaml)
- uses `storage.pool_name` when defined
- otherwise falls back to `{{ env.cluster.networking.metadata_name }}-vdisk`
- uses `networking.dhcp: true` to boot the day-2 node with DHCP and apply the configured guest MAC address
- uses `networking.dhcp: false` to boot the day-2 node with static network kernel arguments from the host_vars file

### Create multiple day-2 compute nodes

For multiple nodes, use [`playbooks/create_multiple_compute_nodes.yaml`](../playbooks/create_multiple_compute_nodes.yaml) with an extra-vars file.

Example extra-vars file:

```yaml
day2_compute_nodes:
  - example-day2-node
  - another-day2-node
```

Run:

```bash
ansible-playbook -i inventories/default playbooks/create_multiple_compute_nodes.yaml -e @day2-nodes.yaml
```

If those nodes require new hypervisors to be configured first, temporarily add the relevant host_vars entry names to [`day2_compute_node`](../inventories/default/group_vars/all.yaml), rerun:
- [`playbooks/0_setup.yaml`](../playbooks/0_setup.yaml)
- [`playbooks/3_setup_kvm_host.yaml`](../playbooks/3_setup_kvm_host.yaml)
- [`playbooks/5_setup_bastion.yaml`](../playbooks/5_setup_bastion.yaml)

and then run [`playbooks/create_multiple_compute_nodes.yaml`](../playbooks/create_multiple_compute_nodes.yaml).

### Delete a day-2 compute node

To delete a day-2 node, keep the matching host_vars entry available and run [`playbooks/delete_compute_node.yaml`](../playbooks/delete_compute_node.yaml).

## Reinstall Cluster Playbook (reinstall_cluster.yaml)
### Overview
In case the cluster needs to be completely reinstalled, run this playbook. It will refresh the ingitions that expire after 24 hours, teardown the nodes and re-create them, and then verify the installation.
### Outcomes
* get_ocp role runs.
    * Delete the folders /var/www/html/bin and /var/www/html/ignition.
    * CoreOS roofts is pulled to the bastion.
    * OCP client and installer are pulled down.
    * oc, kubectl and openshift-install binaries are installed.
    * OCP install-config is created from scratch, templated and backed up.
    * Manfifests are created.
    * OCP install directory found at `ocpinst_dir` (default ~/ocpinst, i.e. /root/ocpinst for root) is deleted, re-created and populated with necessary files.
    * Ignition files for the bootstrap, control, and compute nodes are transferred to HTTP-accessible directory for booting nodes.
* 6 Create Nodes playbook runs, tearing down and recreating cluster nodes.
* 7 OCP Verification playbook runs, verifying new deployment.

## Test Playbook (test.yaml)
### Overview
* Use this playbook for your testing purposes, if needed.

## Verify OCP Virtualization Prerequisites (playbooks/operators/verify_ocp_virt_prereqs.yaml)
### Overview
Read-only pre-flight check that verifies all 14 prerequisites required before running
`install_ocp_virt.yaml`. Runs every check even if earlier ones fail, then prints a
consolidated pass/fail/warn summary. Safe to run at any time — it never creates or
modifies any cluster resources.
### Usage
```
ansible-playbook playbooks/operators/verify_ocp_virt_prereqs.yaml --ask-vault-pass
```
### Outcomes
* Prints `[FAIL]` for each hard prerequisite that is not met.
* Prints `[WARN]` for advisory conditions (non-s390x architecture, possible guest nodes,
  low resource headroom).
* Exits 0 (pass) when all hard checks succeed, even if warnings are present.
* Exits non-zero when one or more hard checks fail — resolve before installing.
### Checks performed
| # | Check | Result type |
|---|---|---|
| 1 | kubeconfig present at `ocp_virt_kubeconfig` | FAIL |
| 2 | `oc` binary present on bastion | FAIL |
| 3 | Cluster API reachable | FAIL |
| 4 | `cluster-admin` privileges | FAIL |
| 5 | OCP version ≥ 4.19 | FAIL |
| 6 | All cluster operators healthy | FAIL |
| 7 | All nodes Ready | FAIL |
| 8 | Node architecture is s390x | WARN |
| 9 | Nodes are bare-metal LPARs (not z/VM or KVM guests); read from `/proc/sysinfo` on each node via `oc debug` | WARN |
| 10 | `redhat-operators` CatalogSource is READY | FAIL |
| 11 | Default StorageClass exists | FAIL |
| 12 | Sufficient CPU / memory headroom (≥ 16 vCPU / 32 GiB) | WARN |
| 13 | `kubernetes.core` collection installed on Ansible controller | FAIL |
| 14 | `ocp_virt` variable defined in `operators.yaml` | FAIL |
### Notes
* `operators.yaml` must be present (copy from `operators.yaml.template`) before running,
  as check 14 reads variables from it.
* Run this playbook first, fix all `[FAIL]` items, then run `install_ocp_virt.yaml`.

## Install OpenShift Virtualization (playbooks/operators/install_ocp_virt.yaml)
### Overview
Installs OpenShift Virtualization as a day-2 operator on a running OCP 4.19+ cluster on IBM Z / LinuxONE (s390x).
Runs on the bastion after `7_ocp_verification.yaml` has completed.
Installs Node Feature Discovery, cert-manager, and the OpenShift Virtualization operator
in sequence. Creates the `HyperConverged` CR to activate the full virtualization stack.
### Usage
Before running, copy the template and configure your variables:
```
cp inventories/default/group_vars/operators.yaml.template \
   inventories/default/group_vars/operators.yaml
# Edit operators.yaml — at minimum set ocp_virt.hyperconverged.default_cpu_model
```
Then run the playbook:
```
ansible-playbook playbooks/operators/install_ocp_virt.yaml --ask-vault-pass
```
### Outcomes
* NFD Operator installed and node labelling active (CPU model labels on each node).
* cert-manager Operator installed.
* OpenShift Virtualization Operator installed in `openshift-cnv` namespace.
* `HyperConverged` CR created — virtualization stack active.
* `virt-operator`, `virt-controller`, `virt-handler` pods running.
* `virtctl` downloaded from the cluster (`ConsoleCLIDownload`) and installed on the
  bastion in `ocp_virt.virtctl.install_dir` (default `/usr/local/bin`). Skipped if
  `virtctl` is already there or `ocp_virt.virtctl.install: false`.
* Optional: a test VM is created and verified `Running` (`ocp_virt.test_vm.create: true`)
  and either kept or removed again (`ocp_virt.test_vm.keep`).
### Notes
* Requires OCP 4.19 or later (s390x GA release for OpenShift Virtualization). The playbook
  fails with a clear message on older versions.
* The cluster must be installed on LPAR nodes. VM scheduling requires hardware virtualisation
  at the LPAR level.
* **CPU model (`ocp_virt.hyperconverged.default_cpu_model`)** is written to
  `spec.defaultCPUModel` of the `HyperConverged` CR and applies to all VMs that do not set
  their own CPU model.
    * IBM Z / LinuxONE (s390x): set it to the model matching your hardware (`gen15a`,
      `gen15b`, `gen16a`, `gen16b`, `gen17a` or `gen17b`; see `operators.yaml.template`).
    * **ARM (aarch64) and x86 clusters: set it to an empty string** (`default_cpu_model: ""`).
      The `genNN` values are s390x-only; the field is then omitted and the cluster default
      is used.
    * The VM guest image must match the architecture of the cluster nodes (for example an
      s390x qcow2 on an s390x cluster); OpenShift Virtualization does not emulate other
      architectures.
    * Changing the value on a running cluster: re-run the playbook or run
      `oc patch hyperconverged kubevirt-hyperconverged -n openshift-cnv --type merge -p '{"spec":{"defaultCPUModel":"gen16a"}}'`.
      Running VMs pick up the new model after a restart.
* A default StorageClass must exist before running. Storage provisioner setup (ODF, HPP, etc.)
  is out of scope — complete it first, then run this playbook.
* The `stable` channel always resolves to the OCP Virt version matching the cluster.
  Pin to a specific release with `ocp_virt.channel: stable-4.22`.
* The test VM requires a qcow2 guest image matching `ocp_virt.test_vm.architecture`
  (default `s390x`, e.g. RHEL 9 KVM Guest Image for s390x) reachable over HTTP(S) from the
  cluster nodes, for example hosted on the bastion file server. See *Test VM architecture* below.
  The playbook only checks reachability from the bastion and prints a warning if that fails;
  CDI downloads the image from the cluster network, so a failed import is reported by the
  failure diagnostics instead.
* Copy `operators.yaml.template` to `operators.yaml` and configure `ocp_virt:` variables
  before running (see `inventories/default/group_vars/operators.yaml.template`).
* **virtctl installation** (task file `roles/install_ocp_virt_operator/tasks/install_virtctl.yaml`)
  runs after the HyperConverged CR is `Available` and before the optional test VM:
    * The Linux download link matching the bastion's architecture (`uname -m`: x86_64,
      aarch64/arm64, s390x, ppc64le) is read from the `ConsoleCLIDownload` object
      `virtctl-clidownloads-kubevirt-hyperconverged`, downloaded, extracted and copied to
      `<install_dir>/virtctl`. The installed client version is printed.
    * The bastion must be able to reach the cluster's download route over HTTPS, must have
      `tar` (GNU) or `unzip` to unpack the archive, and the playbook user must be allowed to
      write to `install_dir` (default `/usr/local/bin`, normally `root`).
    * The playbook fails with a clear message if the cluster offers no `virtctl` for the
      bastion's architecture. Set `ocp_virt.virtctl.install: false` and install it manually
      in that case.
    * An existing `<install_dir>/virtctl` is never overwritten. To upgrade, delete the old
      binary and re-run the playbook.

  | Variable | Default | Description |
  |---|---|---|
  | `ocp_virt.virtctl.install` | `true` | `false` skips the download and installation. |
  | `ocp_virt.virtctl.install_dir` | `/usr/local/bin` | Directory the binary is installed into. |
  | `ocp_virt.virtctl.validate_certs` | `false` | Validate the TLS certificate of the download route (it is signed by the cluster's own CA). |

## Create OCP Virt Test VM (playbooks/operators/create_test_vm.yaml)
### Overview
Creates a test VirtualMachine on an already-running OCP Virt cluster. Use this when
`install_ocp_virt.yaml` was run with `test_vm.create: false` and you want to verify
the full stack (CDI image import → VM boot) without re-running the operator install.

Optionally, the playbook also attaches a blank **data disk** to the VM
(`test_vm.data_disk.create: true`) and triggers a **live migration** of the VM to another
node (`test_vm.migration.enabled: true`). The purpose of this use case is to verify the
functionality of **OpenShift Virtualization and the underlying storage provider**: the
storage provider must dynamically provision the root and data disks, and, because live
migration requires the disks to be accessible from both the source and the target node,
it must support shared `ReadWriteMany` volumes.
### Requirements
* OCP Virt (`kubevirt-hyperconverged`) already installed and HyperConverged Available
* `ocp_virt.test_vm.image_url` set to a qcow2 HTTP(S) URL in `operators.yaml` whose
  architecture matches `ocp_virt.test_vm.architecture` (see *Test VM architecture* below)
* Default StorageClass present (CDI needs it for the DataVolume), or
  `ocp_virt.test_vm.storage_class` set (a single class or a list, see *Testing several
  storage classes* below)
* For the migration test: at least two schedulable worker nodes with enough free memory
  for a second `virt-launcher` pod, and a StorageClass that supports `ReadWriteMany`
### Usage
```
ansible-playbook playbooks/operators/create_test_vm.yaml --ask-vault-pass
```
Relevant settings in `operators.yaml`:
```yaml
ocp_virt:
  test_vm:
    keep: true               # keep the VM so it can be inspected after the test
    storage_class: "<rwx-capable-storageclass>"
    data_disk:
      create: true           # blank data disk, attached as a second virtio disk
      size: 10Gi
      storage_class: ""      # empty = same as root disk
    migration:
      enabled: true          # live-migrate the VM after it is Ready
      timeout: 600           # seconds to wait for the migration to finish
```
### Outcomes
* Creates the VM namespace and VirtualMachine resource
* Waits for the DataVolume import to finish (up to `dv_timeout` seconds)
* If `data_disk.create: true`: creates a blank DataVolume `<name>-data`, attaches it to the
  VM (serial `datadisk`, visible in the guest as `/dev/disk/by-id/virtio-datadisk`) and waits
  for it to be ready. The disk is unformatted; partition and mount it inside the guest.
* Waits for the VM to reach Ready (up to `vm_timeout` seconds)
* If `migration.enabled: true`, after the VM is Ready the playbook:
    1. Requests the VM disks with access mode `ReadWriteMany`
    2. Checks the `LiveMigratable` condition of the VMI (fails with the reason if `False`)
    3. Creates a `VirtualMachineInstanceMigration` (`<name>-migration`)
    4. Waits for the migration phase `Succeeded` (up to `migration.timeout` seconds)
    5. Verifies the VMI is `Running`, `migrationState.completed` is true, the migration did
       not fail, and the VM now runs on a **different node** than before
    6. Waits for the VM to be `Ready` again; on failure it prints `oc describe vmim`
* Prints the VMI phase, node name, IP address, data disk PVC status and the migration
  result (`<source node> -> <target node>`)
* **Deletes** the namespace when `test_vm.keep: false` (default — smoke test behaviour)
* **Leaves** the VM and namespace in place when `test_vm.keep: true`
### Testing several storage classes
`ocp_virt.test_vm.storage_class` accepts a single storage class, a **list**, or an empty
string (cluster default StorageClass). With a list, the playbook creates one test VM per
storage class and runs the complete flow (DataVolume import, optional data disk, VM Ready,
optional live migration) for each of them, one after the other, in `test_vm.namespace`.

**Set `test_vm.keep: false` when you test several storage classes.** With `keep: true` one VM
with its disks per class stays behind (five classes = five VMs and ten PVCs), so every tested
storage class keeps being used after the test. The playbook checks this and prints a warning
(`WARNING: <n> storage classes are tested with ocp_virt.test_vm.keep: true ...`) at the start of
the run; it does not stop, so you can still use `keep: true` deliberately, for example to log
in to the VMs afterwards.
```yaml
ocp_virt:
  test_vm:
    keep: false              # recommended for several storage classes
    storage_class:
      - "ibm-spectrum-scale-consistency-group"
      - "ibm-spectrum-scale-sample"
      - "ibm-spectrum-scale-lightweight"
      - "ibm-spectrum-scale-internal"
      - "ibm-spectrum-scale-fileset"
    data_disk:
      create: true
      storage_class: ""        # empty = same class as the root disk of each VM
    migration:
      enabled: true
```
* A single class (string or one-element list) keeps the configured VM name. With several
  classes the VMs are named `<name>-1`, `<name>-2`, ... in list order (storage class names can
  be too long for the resource names derived from the VM name); the PVC column of
  `oc get pvc -n <namespace>` shows the class of each volume.
* A failing class does **not** stop the run: the failure diagnostics of that VM are printed,
  and the next class is tested. At the end the playbook prints one line per class
  (`[PASSED]` / `[FAILED]` with the failed task) and then fails if at least one class failed.
  A class that does not exist fails immediately, without waiting for a timeout.
* `dv_timeout` and `vm_timeout` apply to **each** VM, so the worst-case runtime grows with the
  number of classes. With `keep: false` the namespace, and so all VMs, is deleted after the
  last class was tested.
* `test_vm.data_disk.storage_class`, when set, is used for the data disk of every VM.

### Test VM architecture
The architecture of the test VM is set with `ocp_virt.test_vm.architecture` (default `s390x`).
It is written to `spec.template.spec.architecture` of the `VirtualMachine`, and the machine
type is derived from it unless `ocp_virt.test_vm.machine_type` is set:

| Platform | `architecture` | Default machine type |
|---|---|---|
| x86 | `amd64` | `q35` |
| ARM (aarch64) | `arm64` | `virt` |
| IBM Z / LinuxONE | `s390x` | `s390-ccw-virtio` |
| IBM Power | `ppc64le` | `pseries` |

```yaml
ocp_virt:
  hyperconverged:
    default_cpu_model: ""      # empty for every architecture except s390x
  test_vm:
    architecture: arm64        # amd64 | arm64 | s390x | ppc64le
    image_url: "http://<file_server>/pub/Fedora-Cloud-Base-Generic-43.aarch64.qcow2"
```
* The `image_url` must be a qcow2 image of the **same architecture**, and the cluster needs at
  least one schedulable node of that architecture. OpenShift Virtualization does not emulate
  other architectures: an `arm64` VM cannot run on an s390x-only cluster, and the VM stays
  unscheduled or does not boot. Neither the image architecture nor the node architectures
  are checked by the playbook.
* An unsupported `architecture` value fails the play before anything is created.
* `ocp_virt.hyperconverged.default_cpu_model` must be `""` for `amd64`, `arm64` and `ppc64le`;
  the `genNN` models only exist on s390x.

### Notes
* `test_vm.ssh_public_key` left empty → bastion's `~/.ssh/id_ed25519.pub` is injected automatically
* The playbook verifies HyperConverged is Available before creating the VM
* A migration failure usually means the storage class cannot provide `ReadWriteMany`
  volumes (VMI condition `LiveMigratable` is `False`), or no other node can host the VM.
  Check the StorageProfile of the class: `oc get storageprofile <class> -o yaml`.
* To manually verify data integrity across the migration, format and mount the data disk
  in the guest and write a file before the test; it is still readable afterwards.
* Manual migration of a kept VM: `virtctl migrate <vm> -n <namespace>`
* **Failure diagnostics:** if any step of the test VM flow fails or times out (DataVolume
  import, VM start, migration), the playbook prints the cluster state before it fails: the
  VM, DataVolume, PVC and pod list, `oc describe dv`, the namespace events (warnings first),
  the pod waiting reasons and the storage class. It also adds a hint for common causes
  (`FailedAttachVolume`/`FailedMount` = storage CSI driver cannot attach or mount the volume,
  `ProvisioningFailed`, `ErrImagePull`, `FailedScheduling`, `ImportFailed`). With
  `test_vm.keep: false` the namespace is deleted afterwards; set `keep: true` to leave the
  stuck resources in place for further debugging.

### How to log in to the test VM
The VM is only available after the run when `test_vm.keep: true`. When `keep: true`, the
playbook prints the exact login commands at the end of the run.

The VM is created for user `ocp_virt.test_vm.user` (default `cloud-user`) with the bastion's
public key injected through cloud-init. No password is set unless `ocp_virt.test_vm.password`
is configured. The VM sits on the pod network (masquerade), so its IP is
a pod IP that the bastion cannot normally reach directly; log in with `virtctl` instead.

Cloud images (for example Fedora Cloud, whose default user is `fedora`) ship without a
password. Cloud-init creates/renames the login user to `test_vm.user` on first boot, so
`virtctl ssh <test_vm.user>@...` works, and `virtctl console` only works when a password is set.

To allow login with a user and password as well as with an SSH key, set in `operators.yaml`
and recreate the VM (cloud-init applies the settings on the first boot of a VM):
```yaml
ocp_virt:
  test_vm:
    user: cloud-user
    password: "{{ vault_test_vm_password }}"   # or a literal string; empty = key-only
    ssh_public_key: ""                         # empty = bastion's public key; or a literal key
```
This renders `password`, `chpasswd: {expire: false}` and `ssh_pwauth: true` into the cloud-init
user data, so password login works on both the serial console and SSH. The password is stored
in clear text in the `VirtualMachine` resource (and in the rendered manifest, mode `0600`),
so use it for test VMs only.

On the bastion:
```
export KUBECONFIG=<ocp_virt_kubeconfig>
oc get vmi ocp-virt-test -n ocp-virt-test          # VM must be Running

# SSH with the private key matching the injected public key
virtctl ssh cloud-user@vmi/ocp-virt-test -n ocp-virt-test -i ~/.ssh/id_ed25519

# Serial console (exit with Ctrl+]); needs test_vm.password to be set
virtctl console ocp-virt-test -n ocp-virt-test
```
Replace `ocp-virt-test` with `test_vm.name` / `test_vm.namespace` (and `cloud-user` with
`test_vm.user`) if you changed them.

Changing the settings on an **existing** VM: edit `operators.yaml` and re-run
`create_test_vm.yaml` after deleting the VM (`oc delete vm ocp-virt-test -n ocp-virt-test`),
or set the password inside the guest after logging in with the SSH key:
`sudo passwd <user>` and, for SSH password login,
`sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config.d/*.conf /etc/ssh/sshd_config && sudo systemctl restart sshd`.

* `install_ocp_virt.yaml` installs `virtctl` on the bastion (`ocp_virt.virtctl.install: true`).
  If it is missing (for example when `install_ocp_virt.yaml` was run with
  `virtctl.install: false`), download it from the cluster:
  `oc get consoleclidownload virtctl-clidownloads-kubevirt-hyperconverged -o jsonpath='{.spec.links[*].href}'`
* Without `virtctl`, SSH through the node running the VM:
  `ssh -J core@<node> <test_vm.user>@<vmi-ip>` (node and IP from `oc get vmi <vm> -n <ns> -o wide`).
* If no bastion public key was found and `test_vm.ssh_public_key` was empty, key login is
  not possible. Set `test_vm.ssh_public_key` and recreate the VM.
* Inside the guest, the data disk is available as `/dev/disk/by-id/virtio-datadisk`.


## Uninstall OpenShift Virtualization (playbooks/operators/uninstall_ocp_virt.yaml)
### Overview
Removes OpenShift Virtualization, cert-manager, and NFD from the cluster in reverse
installation order. Follows the OCP 4.22 uninstall procedure. All `VirtualMachine`,
`VirtualMachineInstance` and `DataVolume` objects must be deleted before running — the
playbook aborts with a clear message if any remain (CDI refuses to be uninstalled while
DataVolumes exist; the HyperConverged deletion is rejected otherwise). Use the force option
to have the playbook delete them for you.
### Usage
```
ansible-playbook playbooks/operators/uninstall_ocp_virt.yaml \
  -e ocp_virt_uninstall_confirm=true --ask-vault-pass
```
Force: delete all VMs, DataVolumes and related objects first, then uninstall:
```
ansible-playbook playbooks/operators/uninstall_ocp_virt.yaml \
  -e ocp_virt_uninstall_confirm=true -e ocp_virt_uninstall_force=true --ask-vault-pass
```
### Outcomes
* `HyperConverged` CR deleted — virtualization stack deactivated.
* OpenShift Virtualization Operator, CSV, and CRDs removed.
* `openshift-cnv` namespace deleted.
* cert-manager Operator, CSV, and the `cert-manager-operator` and `cert-manager` namespaces deleted.
* NFD `NodeFeatureDiscovery` CR, Operator, CSV, and `openshift-nfd` namespace deleted.
### Notes
* **Requires `-e ocp_virt_uninstall_confirm=true`** — the play aborts immediately
  without this flag to prevent accidental runs. The variable has no default; setting it in
  `operators.yaml` or other vars files is not supported — pass it on the command line.
* Will abort with a clear message if any VMs, VMIs or DataVolumes still exist on the cluster
  (without `-e ocp_virt_uninstall_force=true`). This also happens when the HyperConverged
  deletion fails with `admission webhook "cdi-validate.cdi.kubevirt.io" denied the request:
  rejecting the uninstall request, since there are still N DataVolumes present`.
* **Force option `-e ocp_virt_uninstall_force=true`** (in addition to the confirm flag; also
  command line only, default `false`). **This deletes the following objects in ALL
  namespaces of the cluster, not only those created by this project** — the objects are
  listed in the output before they are deleted:
    * `VirtualMachineInstanceMigration`, `VirtualMachineRestore`, `VirtualMachineSnapshot`,
      `VirtualMachineExport`
    * `VirtualMachine`, `VirtualMachineInstance`
    * `DataImportCron`, `DataSource`, `DataVolume` (the PVCs owned by the DataVolumes are
      removed with them)
    * the test VM namespace (`ocp_virt.test_vm.namespace`) and the
      `openshift-virtualization-os-images` namespace (golden images)

  Before deleting, `spec.enableCommonBootImageImport` of the HyperConverged CR is set to
  `false` so that the operator does not re-create the golden image DataImportCrons and
  DataVolumes, and the HyperConverged deletion is retried (up to 6 times, 10 s apart) while
  the DataVolumes are being garbage collected. Standalone PVCs that are not owned by a
  DataVolume, and volume snapshots, are not removed.
* Cluster operators and compute nodes are not affected.
* StorageClasses, PVCs, and NFD node labels are **not** removed by this playbook.
* `operators.yaml` must still be present (same requirement as the install playbook).
