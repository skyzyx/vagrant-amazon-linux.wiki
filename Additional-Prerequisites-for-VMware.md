If you are _building_ a Vagrant box for VMware Desktop (Fusion or Workstation), you need to follow these steps first.

1. Install [`ovftool` from VMware](https://www.vmware.com/support/developer/ovf/). This is required in order to convert the image that AWS provides (for VMware ESX/ESXi Server) into a format that is compatible with VMware for Desktop.

1. After installation, you may need to add `ovftool` to your `$PATH`.

   ```bash
   export PATH="/Applications/VMware OVF Tool":$PATH
   ```

1. From the root of the repository, run `fetch-vmware-image.sh`.

   ```bash
   ./fetch-vmware-image.sh
   ```