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

<img width="1770" height="1328" alt="image" src="https://github.com/user-attachments/assets/7059036e-e830-477f-9324-2f683d022a44" />

- Installed OpenSSH server

- Succesfully booted into the new Ubuntu installation

## Task 3: Install the hypervisor