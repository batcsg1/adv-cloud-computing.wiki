_Photo credit to **Joshua Smith** [@smitja21](https://github.com/smitja21)_

## Task 1: Check and enable VT-x / AMD-V
- Josh booted into device using `F2`.
- Located the CPU Virtualization option in the BIOS to check if **Virtualization** is enabled.
<img height="500" alt="image" src="https://github.com/user-attachments/assets/02e154be-9876-4c54-a55b-1e4f337618fc" />

### Machine Specifications:

| Machine ID                   | CPU model                              | RAM                        | Disk size       | GPU       |
|-----------------------------|----------------------------------------|----------------------------|-----------------|-----------------|
| Dell Precision Tower 3620   | Intel Core i7-6700 CPU @ 3.40 GHz      | 16 GB (2 × 8 GB) 2133 MHz  | 256 GB SATA SSD |NVIDIA Quadro M2000 |

## Task 2: Install the base system

- Operating System: Ubuntu 20.04 LTS
- Partitioning:
  - Set main OS logical volume `ubuntu-lv` to 50G, just over 20% of the main logical volume group `ubuntu-vg`

<img height="500" alt="image" src="https://github.com/user-attachments/assets/d9815a70-f32a-4232-a9aa-7ffe87839cd0" />

- We confirmed networking was operational

<img height="500" alt="image" src="https://github.com/user-attachments/assets/7059036e-e830-477f-9324-2f683d022a44" />

- Installed OpenSSH server

- Succesfully booted into the new Ubuntu installation

## Task 3: Install the hypervisor

- Kernel version, free RAM and hypervisor status before installing the Xen hypervisor:

| Kernel Version | Total | Used | Free | Shared | Buff/Cache | Available | dmesg \| grep -i hypervisor |
|---|---|---|---|---|---|---|---|
| 5.4.0-216-generic | 15Gi | 211Mi | 14Gi | 1.0Mi | 384Mi | 15Gi | (no output/no hypervisor detected) |

- Updated the system repositories and installed the Xen using the following commands:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y xen-hypervisor-4.11-amd64 xen-tools xen-utils-4.11 bridge-utils
```

- Rebooted the machine with `sudo reboot`

## Task 4: Verify the inversion

<img height="500" alt="image" src="https://github.com/user-attachments/assets/7085916c-5392-4273-96a3-55a29a4a2f9c" />

| Row | sudo xl list | sudo xl info \| head -n 25 | uname -r | free -h | sudo xl dmesg \| grep -i "Xen Version" |
|---|---|---|---|---|---|
| Before | Not run | Not run | 5.4.0-216-generic | Total: 15Gi, Used: 211Mi, Free: 14Gi, Shared: 1.0Mi, Buff/Cache: 384Mi, Available: 15Gi \| Swap: 4.0Gi, 0B, 4.0Gi | Not run |
| After | Name: Domain-0, ID: 0, Mem: 15924, VCPUs: 8, State: r-----, Time(s): 49.3 | host: samjoshprecision, release: 5.4.0-216-generic, version: #236-Ubuntu SMP Fri Apr 11 19:53:21 UTC 2025, machine: x86_64, nr_cpus: 8, max_cpu_id: 7, nr_nodes: 1, cores_per_socket: 4, threads_per_core: 2, cpu_mhz: 3408.223, hw_caps: bfebfbff:77faf3ff:2c100800:00000121:0000000f:009c6fbf:00000000:00000100, virt_caps: hvm hvm_directio, total_memory: 16275, free_memory: 128, sharing_freed_memory: 0, sharing_used_memory: 0, outstanding_claims: 0, free_cpus: 0, xen_major: 4, xen_minor: 11, xen_extra: .4-pre, xen_version: 4.11.4-pre, xen_caps: xen-3.0-x86_64 xen-3.0-x86_32p hvm-3.0-x86_32 hvm-3.0-x86_32p hvm-3.0-x86_64, xen_scheduler: credit, xen_pagesize: 4096 | 5.4.0-216-generic | Total: 15Gi, Used: 215Mi, Free: 14Gi, Shared: 1.0Mi, Buff/Cache: 299Mi, Available: 14Gi \| Swap: 4.0Gi, 0B, 4.0Gi | (XEN) Xen version 4.11.4-pre (Ubuntu 4.11.3+24-g14b62ab3e5-1ubuntu2.3) (gcc (Ubuntu 9.4.0-1ubuntu1~20.04.1) 9.4.0) debug=n Tue Aug 23 12:11:30 UTC 2022 |
| **Difference** | New — Domain-0 now running under Xen with 8 VCPUs | New — confirms this host is a Xen dom0 (hvm/hvm_directio caps, Xen 4.11.4-pre) | No change | Used memory +4Mi, Buff/Cache -85Mi, Available -1Gi | New — reveals Xen hypervisor is present (earlier generic dmesg grep for "hypervisor" showed no output) |

## Task 5: Create xenbr0

- SShed into the machine using Putty:

<img height="485" alt="image" src="https://github.com/user-attachments/assets/8eb8b48d-da75-48cc-abf5-00000d54a63d" />

- Obtained the machine's IP address using `ip a`

- Adjusted the Netplan config to include the name of the NIC: `enp0s31f6`

<img height="485" alt="image" src="https://github.com/user-attachments/assets/2e49802a-1062-46d9-8746-c7a8cbe80d9e" />

Applied and verified the Netplan config

<img width="827" height="319" alt="image" src="https://github.com/user-attachments/assets/91d6a07f-31d6-49f4-bf9c-1fbec9807930" />

## Task 6: Get acquainted with xl

- Output of `sudo xl info`
<img height="450" alt="image" src="https://github.com/user-attachments/assets/a85864f7-2b0e-4474-9dc8-b538a7c6e802" />

- Output of `sudo xl list -l`
<img height="450" alt="image" src="https://github.com/user-attachments/assets/4471f45c-ffa5-4d67-bf78-256c86df95ea" />

- Output of `sudo xl uptime` and `sudo xl sched-credit2`

<img height="190" alt="image" src="https://github.com/user-attachments/assets/2778b272-49c0-4930-9055-d6405674b6d2" />

- Output of `sudo xentop`
<img height="812" alt="image" src="https://github.com/user-attachments/assets/28c9bb8d-b10b-49f6-b9ec-3f66ce2f2c96" />

