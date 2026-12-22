# Installing the UB OS Component

## Deploying UB Communication

### Disabling NUMA Balancing

To take effect for the current session:

``` bash
echo 0 > /proc/sys/kernel/numa_balancing
```

To make the setting persistent:

``` bash
echo "kernel.numa_balancing = 0" > /etc/sysctl.d/99-numa-balancing.conf
```

### Configuring ipourma Parameters

Configure the `ipourma` parameters based on the network topology. Create the `/etc/modprobe.d/ub.conf` file, add the following content, and save it.

For the electrical interconnect version:

``` bash
options ipourma tx_ring_size=16 rx_ring_size=32 page_level=16 ctp_sl=6
```

For the optical interconnect version:

``` bash
options ipourma tx_ring_size=16 rx_ring_size=32 page_level=16 ctp_sl=4
```

### Deploying ub-pkg-urma

ub-pkg-urma provides communication capabilities for UB OS. Install it as follows:

```bash
yum install -y ub-pkg-urma
```

Check whether the ub-pkg-urma service is installed and running:

```bash
systemctl status ub-pkg-urma
```

## Deploying Pooled Memory

### Deploying ub-pkg-mem

ub-pkg-mem provides memory pooling capabilities for UB OS. Install it as follows:

```bash
yum install -y ub-pkg-mem
```

Check whether the ub-pkg-mem service is installed and running:

```bash
systemctl status ub-pkg-mem
```

### Configuring Kernel Boot Parameters

**A reboot is required** for the kernel boot parameter settings to take effect. Configure the following fields on the `linux` line of the `menuentry` entry in the `/boot/efi/EFI/openEuler/grub.cfg` file:

``` bash
pmd_mapping=100% numa_remote=nofallback,hugetlb_nowatermark,preonline crash_kexec_post_notifiers
```

The parameters are described in the following table.

| Parameter | Value | Description |
| ----------- | ---------------------------- | ------------------------------------------------------------ |
| pmd_mapping | Format: `nn%`, value range: 1% to 100% | Allows contiguous memory to be allocated from a specific PFN range, where the linear mapping granularity of that range is never greater than the PMD size. `pmd_mapping` specifies the proportion of that range on each NUMA node. When OBMM uses the `buddy_highmem` allocator, at most the `pmd_mapping` proportion of the memory on each NUMA node can be allocated from that range. |
| numa_remote | Format: string | Marks unused NUMA nodes as remote nodes. When `CONFIG_NUMA_REMOTE` is enabled, remote memory can be hot-plugged on these nodes. By default, all unused NUMA nodes are marked as remote nodes. You can limit the number of remote nodes using the boot parameter `numa_remote_max_nodes`. `preonline`: allows not-ready memory to be brought online and kept isolated, improving online efficiency. `nofallback`: remote nodes do not appear in the memory zone lists of other nodes, and remote memory can only be allocated by explicitly specifying a node. `hugetlb_nowatermark`: ignores the watermark check when huge pages are allocated on remote nodes, allowing all memory to be allocated as huge pages. `<int>`: sets the maximum number of remote NUMA nodes (integer limit). |

## Deploying UnifiedBus Virtualization

### Installing ub-pkg-virt

ub-pkg-virt provides virtualization capabilities for UB OS. Install it as follows:

```bash
yum install -y ub-pkg-virt
```

Check whether the ub-pkg-virt service is installed and running:

```bash
systemctl status ub-pkg-virt
```

## Full Deployment

If you need all UB OS functions, including communication, memory pooling, and virtualization, install ub-pkg-manager directly. This package automatically installs ub-pkg-urma, ub-pkg-mem, and ub-pkg-virt. Install it as follows:

```bash
yum install -y ub-pkg-manager
```

Check whether the ub-pkg-manager service is installed and running:

```bash
systemctl status ub-pkg-manager
```
