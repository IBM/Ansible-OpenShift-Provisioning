# Troubleshooting
If you encounter errors while running the main playbook, there are a few things you can do:  

* Double check your variables.  
* Inspect the part that failed by opening the playbook or role at roles/role-name/tasks/main.yaml  
* Google the specific error message.  
* Re-run the role with the verbosity '-v' option to get more debugging information (more v's give more info). For example:  
```
ansible-playbook playbooks/setup_bastion.yaml -vvv
```
* Use tags
  * To be more selective with what parts of a playbook are run, use tags. 
  * To determine what part of a playbook you would like to run, open the playbook you'd like to run and find the roles parameter. Each [role](https://github.com/IBM/Ansible-OpenShift-Provisioning/tree/main/roles) has a corresponding tag.
  * There are also occasionally tags for sections of a playbook or within the role themselves.
  * This is especially helpful for troubleshooting. You can add in tags under the `name` parameter for individual tasks you'd like to run. 
  * Here's an example of using a tag:
```
ansible-playbook playbooks/setup_kvm_host.yaml --tags "section_2,section_3"
```
  * This runs only the parts of the [setup_kvm_host playbook](https://github.com/IBM/Ansible-OpenShift-Provisioning/blob/main/playbooks/3_setup_kvm_host.yaml) marked with tags section_2 and section_3. To use more than one tag, they must be quoted (single or double) and comma-separated (with or without spaces between).
* E-mail Jacob Emery at jacob.emery@ibm.com
* If it's a problem with an OpenShift verification step: 
    * Open the cockpit to monitor the VMs. 
      * In a web browser, go to https://kvm-host-IP-here:9090
      * Sign-in with your credentials set in the variables file
      * Enable administrative access in the top right.
      * Open the 'Virtual Machines' tab from the left side toolbar.
    * Sometimes it just takes a while, especially if it's lacking resources. Give it some time and then re-reun the playbook/role with tags.
    * If that doesn't work, SSH into the bastion as root ("ssh root@\<bastion-ip-address-here\>") and then run, "export KUBECONFIG=/root/ocpinst/auth/kubeconfig" and then "oc whoami" and make sure it ouputs "system:admin". Then run the shell command from the role you would like to check on manually: i.e. 'oc get nodes', 'oc get co', etc.
    * Open the .openshift_install.log file for information on what happened and try to debug the issue.

## Python Interpreter and Missing Module Errors (`seobject`, `selinux`, `policycoreutils-python`)

If a task fails on a managed host (such as the bastion or KVM host) with an error such as:

```text
TASK [setup_bastion_services : Change permissive domain for haproxy]
An exception occurred during task execution. To see the full traceback, use -vvv. The error was: ModuleNotFoundError: No module named 'seobject'
fatal: [a3e06001]: FAILED! => {"changed": false, "msg": "Failed to import the required Python library (policycoreutils-python) on a3e06001's Python /usr/bin/python3.11. Please read the module documentation and install it in the appropriate location. If the required library is installed, but Ansible is using the wrong Python interpreter, please consult the documentation on ansible_python_interpreter"}
```

### Cause
On Enterprise Linux (RHEL 8 / 9 / 10), system management RPM packages and libraries (such as `policycoreutils-python-utils` providing `seobject.py`, `selinux`, `firewall`, `libvirt`) are installed into the system default Python environment (`/usr/bin/python3`, which is Python 3.9 on RHEL 9).

If a secondary Python version (e.g. Python 3.11 or 3.12) is installed on the managed host and `interpreter_python` is set to `auto` in `ansible.cfg`, Ansible's interpreter discovery may select `/usr/bin/python3.11`, which does not have the system RPM Python modules in its `site-packages`.

### Solution
1. **Configure `interpreter_python` in `ansible.cfg`:**
   In `ansible.cfg` in the project root:
   ```ini
   [defaults]
   interpreter_python=/usr/bin/python3
   ```
   When `playbooks/0_setup.yaml` runs, the `set_inventory` role automatically reads `interpreter_python` from `ansible.cfg` and injects `ansible_python_interpreter=<path>` into your inventory [`hosts`](../inventories/default/hosts) file for all managed hosts (bastion, file server, KVM/LPAR hosts). If `interpreter_python` is set to `auto`, Ansible's automatic discovery is used instead.

2. **Verify the required package is installed on the managed host:**
   Ensure `policycoreutils-python-utils` is installed:
   ```bash
   dnf install -y policycoreutils-python-utils python3-policycoreutils
   ```
   Verify that `seobject` is importable with the system Python:
   ```bash
   python3 -c "import seobject; print('seobject OK')"
   ```

## LPAR ABI Boot Issues

For issues specific to booting LPARs via HMC and `tessia-baselib` (STOMP failures,
live disk login, HMC session exhaustion, DASD configuration), see:

**[`docs/troubleshooting-lpar-abi-boot.md`](troubleshooting-lpar-abi-boot.md)**

Topics covered:

- STOMP notification channel broken (`ConnectFailedException`)
- Login fails — password sent as username
- DASD load job timeout (non-fatal warning)
- Deactivate fails with HTTP 500,263 (`force=True` required)
- HMC session pool exhaustion (logon hangs)
- Live disk password case sensitivity
- Node hostnames not FQDN
- DASD `rootDeviceHints` and `rd.dasd=` missing
- HMC hostname not resolving from bastion