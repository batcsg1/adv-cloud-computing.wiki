### Task 1: Create a logical volume for the guest

- Inspected main logical volume
```bash
sam_josh@samjoshprecision:~$ sudo vgs
[sudo] password for sam_josh:
  VG        #PV #LV #SN Attr   VSize    VFree
  ubuntu-vg   1   1   0 wz--n- <236.47g <186.47g
```
- Josh created the guest logical volume
```bash
sudo lvcreate -L 10G -n lab2_1_vol /dev/ubuntu-vg
```

- Confirmed the guest volume exists
```bash
sudo lvs # confirm it exists
ls -l /dev/<vg name>/lab2_1_vol # a real block device node
```
  - Results:
<img height="185" alt="image" src="https://github.com/user-attachments/assets/066960bb-800b-42d8-98c7-3c56c96161ce" />

### Task 2: Get the Ubuntu installer kernel and initrd

- Josh created the directory for the Ubuntu installer kernel and `initrd` and fetched the necessary files for them.

```bash
sudo mkdir -p /var/lib/xen/install/ubuntu
cd /var/lib/xen/install/ubuntu
# the Ubuntu 18.04 (bionic) netboot Xen kernel + initrd live under this path:
BASE=https://archive.ubuntu.com/ubuntu/dists/bionic/main
BASE=$BASE/installer-amd64/current/images/netboot/xen
sudo wget "$BASE/vmlinuz"
sudo wget "$BASE/initrd.gz"
ls -l # vmlinuz and initrd.gz present
````

- Verified the necessary files were downloaded to the installer directory

<img width="454" height="85" alt="image" src="https://github.com/user-attachments/assets/3e1de26f-d4bc-48a2-99ec-a16045d9dede" />

## Task 3: Create /etc/xen/lab2_1vm.cfg

```bash
cd /etc/xen
cp xlexample.pvlinux lab2_1vm.cfg
```

- Set the necessary parameters in the configuration file
  - Set the name to `lab2 1vm`
  - Set the kernel to `/var/lib/xen/images/ubuntu-netboot/trusty/vmlinuz`
  - Set the ramdisk to `/var/lib/xen/images/ubuntu-netboot/trusty/initrd.gz`
  - Set the memory to `1024`
  - Set the vcpus to `1`
  - Set the disk to `['/dev/ubuntu-vg/lab_2_1_vol,raw,xvda,rw']`

<img width="575" height="580" alt="image" src="https://github.com/user-attachments/assets/708ed6d1-2833-4dcd-aecc-bc515d00beca" />

- When Josh attempted to create the guest machine, the config file's disk parameter was pointing to the incorrect logical volume
   - Changed the volume to `lab2_1_vol` in `lab2_1vm.cfg`

<img width="938" height="438" alt="image" src="https://github.com/user-attachments/assets/539748ee-076b-4df6-a875-c03265985329" />

<img width="510" height="354" alt="image" src="https://github.com/user-attachments/assets/56d2b513-0407-4f4e-b6e6-fbb79cce0e60" />

## Task 4: Run the installer as a guest domain

- Josh created the guest machine using the following command:
```bash
sudo xl create -c /etc/xen/lab2_1vm.cfg
```

- Josh ran through the installer and did the following:
  - Set hostname to `lab2_1.vm`

<img width="602" height="278" alt="image" src="https://github.com/user-attachments/assets/2e8622b5-de45-4238-8ad6-250652604af8" />

  - Created the `student` user and set the password

<img width="541" height="261" alt="image" src="https://github.com/user-attachments/assets/b4bf1007-e648-41a6-99f5-89ae5e451141" />

  - Formatted and installed the operating system disk


- Ran `sudo xl list` to verify both Domain 0 and lab machines were up

<img width="597" height="68" alt="image" src="https://github.com/user-attachments/assets/86aaad17-15c5-464e-8d84-270d36cc96a9" />

- Josh removed the lab VM using:

```bash
sudo xl destroy lab2 1vm
```

<img width="769" height="79" alt="image" src="https://github.com/user-attachments/assets/4f18b931-fe4b-4a20-8011-054abe3e63ae" />

## Task 5: Write the real configuration file

- Josh updated the file `/etc/xen/lab2_1vm.cfg`

<img width="494" height="431" alt="image" src="https://github.com/user-attachments/assets/7ef68c7a-d366-4c00-b3b2-843513b602ec" />

## Task 6: Start it and log in

- Confirmed we were able to boot in and login as the `student` user
  - Used the following command:
    ```bash
    sudo xl create -c /etc/xen/lab2_1.cfg

<img width="708" height="431" alt="image" src="https://github.com/user-attachments/assets/1ddb16fb-f58f-463a-b224-50a37347e033" />

- We were able to console into the guest VM shortly after detaching it
  - Used the following command:
    ```bash
    sudo xl console lab2_1vm
    ```

- Shutdown the guest VM using `sudo xl shutdown lab2_1vm` and `sudo xl list` to verify the machine was gone.

<img width="578" height="93" alt="image" src="https://github.com/user-attachments/assets/89312eab-58c8-4957-ae43-e976c0de17ef" />

## Task 8: Snapshot the base volume twice

- Created a snapshot using the `sudo modprobe dm-snapshot`

- Created the logical volumes for `clone1` and `clone2` and verified they were created

<img width="733" height="112" alt="image" src="https://github.com/user-attachments/assets/33e0e205-21d7-4895-beae-48569cd85ed0" />

## Task 9: Write per-clone configuration files

- Copied the config for the lab VM into the configuration files for clones 1 & 2

<img width="615" height="45" alt="image" src="https://github.com/user-attachments/assets/bbd72364-fd06-46ec-aaf6-307c10054f18" />

<img width="427" height="39" alt="image" src="https://github.com/user-attachments/assets/0c285af1-fc65-4447-9969-1f0d0d1590ce" />

- Edited the config file for clone 2 and specified values for the following parameters:
  - Name: `clone`
  - Memory: 512
  - Disk: `/dev/ubuntu-vg/clone1`
  - MAC address: `mac=00:16:3e:00:00:02`

```bash
# ---- clone2.cfg : the finished guest ----

name   = "clone2"
memory = 512
vcpus  = 1

# boot the guest's OWN kernel, found by reading its GRUB config
bootloader = "/usr/lib/xen-4.11/bin/pygrub"

disk = ['phy:/dev/ubuntu-vg/clone2,xvda,w']

vif = ['mac=00:16:3e:00:02:aa,bridge=xenbr0']

on_poweroff = 'destroy'
on_reboot   = 'restart'
on_crash    = 'restart'
```

## Task 10: Launch the clones

- Launched the clones with the following:

```bash
sudo xl create /etc/xen/clone1.cfg
sudo xl create /etc/xen/clone2.cfg
sudo xl list # both clones plus Domain-0
```
- Consoled into clone 2 with `sudo xl console clone2`

<img width="512" height="178" alt="image" src="https://github.com/user-attachments/assets/0cf68753-5308-46ca-a4f4-fe837406d247" />

- Listed the disk size of the root volume

<img width="430" height="59" alt="image" src="https://github.com/user-attachments/assets/396cb723-4175-463f-8248-22a39e5cf9f0" />

## Task 11: Individualise each clone

<img width="552" height="321" alt="image" src="https://github.com/user-attachments/assets/a5beb6f1-e48f-457c-8787-a4c2b29f3899" />

- Verified each clone had their own distinct properties

Clone 1:

<img width="795" height="400" alt="image" src="https://github.com/user-attachments/assets/95067258-54c1-4f15-95cf-8478c7afa579" />

Clone 2:

<img width="551" height="434" alt="image" src="https://github.com/user-attachments/assets/a10aeef1-40a5-4111-bad9-89ff2605f69d" />

### Reflection:

- **Remove SSH host keys**

  * Prevents multiple cloned machines from sharing the same SSH identity, avoiding security warnings and possible man-in-the-middle risks.

- **Remove `machine-id`**

  * Ensures every cloned system generates a unique machine ID, preventing conflicts with services that rely on unique system identification.

- **Clear cached DHCP leases**

  * Prevents cloned machines from trying to reuse the same IP address, reducing network conflicts and connectivity issues.

- **Clear shell history**

  * Removes previous user commands and sensitive information, protecting privacy and preventing accidental disclosure.

- **Delete log files**

  * Prevents old system logs from being copied to new machines, ensuring logs only contain events from the new instance and making troubleshooting easier.

- **Overall benefit**

  * Generalising the base image ensures each cloned machine starts with a unique identity and a clean state. This is the same process automated by cloud image preparation tools such as **cloud-init** when new cloud instances are launched.


## Task 12: Write a clone-and-launch script


