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

- Got Claude to create a script to make a 4th clone of the `lab2_1vm`

```bash
#!/bin/bash
#
# clone-guest.sh - Lab 2.1, Task 12
#
# Automates Parts 3-5 of the lab: snapshot the frozen base volume, write a
# per-clone Xen config, launch the clone, then individualise it (hostname,
# machine-id, SSH host keys) so it no longer shares identity with the base
# or with any other clone.
#
# Usage:
#   sudo clone-guest.sh NAME NN
#
#   NAME  - unique name for the new clone (e.g. clone3)
#   NN    - last octet of the MAC address, as two hex digits (e.g. 03)
#
# Example:
#   sudo clone-guest.sh clone3 03
#
set -euo pipefail

# ---- adjust these three to match your environment -------------------------
VG="ubuntu-vg"                     # volume group name (from: sudo vgs)
BASE_VOL="lab2_1_vol"              # the frozen, finalised base volume (Part 2)
TEMPLATE_CFG="/etc/xen/lab2_1vm.cfg"   # the finished pygrub config from Task 5
# -----------------------------------------------------------------------------

SNAP_SIZE="1G"
MEMORY="512"
SSH_USER="student"                 # account created during the Part 1 install
CFG_DIR="/etc/xen"

usage() {
    echo "Usage: sudo $0 NAME NN" >&2
    echo "  NAME  unique clone name, e.g. clone3" >&2
    echo "  NN    two-digit hex MAC octet, e.g. 03" >&2
    exit 1
}

[[ $EUID -eq 0 ]] || { echo "Must be run as root (sudo)." >&2; exit 1; }
[[ $# -eq 2 ]] || usage

NAME="$1"
MAC_OCTET="$2"
[[ "$MAC_OCTET" =~ ^[0-9a-fA-F]{2}$ ]] || { echo "NN must be two hex digits, e.g. 03" >&2; exit 1; }

MAC="00:16:3e:00:00:${MAC_OCTET,,}"
CLONE_VOL="$NAME"
CLONE_CFG="${CFG_DIR}/${NAME}.cfg"

echo "==> Checking prerequisites"
[[ -f "$TEMPLATE_CFG" ]] || { echo "Template config not found: $TEMPLATE_CFG" >&2; exit 1; }
lvs "/dev/${VG}/${BASE_VOL}" >/dev/null 2>&1 || { echo "Base volume not found: /dev/${VG}/${BASE_VOL}" >&2; exit 1; }
if xl list "$NAME" >/dev/null 2>&1; then
    echo "A domain named '$NAME' is already running." >&2
    exit 1
fi
if lvs "/dev/${VG}/${CLONE_VOL}" >/dev/null 2>&1; then
    echo "A logical volume named '$CLONE_VOL' already exists." >&2
    exit 1
fi

echo "==> Loading dm-snapshot"
modprobe dm-snapshot

echo "==> Task 8: snapshotting base volume -> ${CLONE_VOL}"
lvcreate -s -L "$SNAP_SIZE" -n "$CLONE_VOL" "/dev/${VG}/${BASE_VOL}"

echo "==> Task 9: writing ${CLONE_CFG}"
cp "$TEMPLATE_CFG" "$CLONE_CFG"

# name
sed -i "s/^name\s*=.*/name = \"${NAME}\"/" "$CLONE_CFG"

# memory (add the line if the template doesn't already have one)
if grep -q '^memory\s*=' "$CLONE_CFG"; then
    sed -i "s/^memory\s*=.*/memory = ${MEMORY}/" "$CLONE_CFG"
else
    echo "memory = ${MEMORY}" >> "$CLONE_CFG"
fi

# disk -> point at the clone volume instead of the base
sed -i "s#^disk\s*=.*#disk = [ 'phy:/dev/${VG}/${CLONE_VOL},xvda,w' ]#" "$CLONE_CFG"

# vif -> unique MAC
sed -i "s/mac=[0-9a-fA-F:]*/mac=${MAC}/" "$CLONE_CFG"

echo "==> Task 10: launching ${NAME}"
xl create "$CLONE_CFG"
xl list

echo "==> Waiting for ${NAME} to come up on the network..."
IP=""
for i in $(seq 1 30); do
    IP=$(xl network-list "$NAME" 2>/dev/null | awk 'NR==2{print $NF}')
    # network-list gives the vif, not the guest IP directly; try SSH-reachability instead
    IP=$(arp -an 2>/dev/null | grep -i "$MAC" | grep -oE '\([0-9.]+\)' | tr -d '()' || true)
    [[ -n "$IP" ]] && break
    sleep 2
done

if [[ -z "$IP" ]]; then
    cat <<EOF

Could not auto-detect ${NAME}'s IP address (it may still be booting).
Finish individualising it by hand (Task 11), inside the guest:

    sudo xl console ${NAME}

    sudo hostnamectl set-hostname ${NAME}
    sudo rm -f /etc/machine-id /var/lib/dbus/machine-id
    sudo systemd-machine-id-setup
    sudo ln -sf /etc/machine-id /var/lib/dbus/machine-id
    sudo rm -f /etc/ssh/ssh_host_*
    sudo dpkg-reconfigure openssh-server
    sudo reboot

EOF
    exit 0
fi

echo "==> Task 11: individualising ${NAME} at ${IP}"
ssh -o StrictHostKeyChecking=no "${SSH_USER}@${IP}" bash <<REMOTE
    set -e
    sudo hostnamectl set-hostname ${NAME}
    sudo rm -f /etc/machine-id /var/lib/dbus/machine-id
    sudo systemd-machine-id-setup
    sudo ln -sf /etc/machine-id /var/lib/dbus/machine-id
    sudo rm -f /etc/ssh/ssh_host_*
    sudo dpkg-reconfigure openssh-server
    sudo reboot
REMOTE

echo "==> Done. ${NAME} is cloned, launched, and individualising itself now."
echo "    Verify afterwards with: hostnamectl / ssh-keygen -lf ... / ip a"
```
- Output of the script creating the 4th guest clone

<img width="556" height="433" alt="image" src="https://github.com/user-attachments/assets/e57bf764-26cd-4eed-aade-97d06838cf47" />

- Consoled into `clone 4` and did the following operations:

  - `sudo hostnamectl set-hostname clone4` — set the guest's hostname to `clone4`, distinguishing it from the base and other clones
  - `sudo rm -f /etc/machine-id /var/lib/dbus/machine-id` — removed the machine ID inherited from the base volume so a new one could be generated
  - `sudo systemd-machine-id-setup` — regenerated a fresh, unique `/etc/machine-id`
  - `sudo ln -sf /etc/machine-id /var/lib/dbus/machine-id` — re-linked D-Bus's machine ID to the new one so both stayed in sync
  - `sudo rm -f /etc/ssh/ssh_host_*` — deleted the inherited SSH host keys shared with the base and other clones
  - `sudo dpkg-reconfigure openssh-server` — regenerated new, unique SSH host keys for this guest
  - `sudo reboot` — restarted the guest so the new hostname and identifiers took full effect

Ran the steps in clone 4 from what the script suggested I do:

<img width="552" height="319" alt="image" src="https://github.com/user-attachments/assets/7bf09019-0e3e-4c7d-87b2-7a9992d5251a" />

- Rebooted the machine with `sudo reboot`

- Verified the clone was present as a guest domain from using the command: `sudo xl list`

<img width="554" height="105" alt="image" src="https://github.com/user-attachments/assets/cdfebbbe-602b-49f1-9e90-87c937971816" />

- Re-consoled into clone 4 and verified the hostname was displayed in the prompt.

<img width="515" height="214" alt="image" src="https://github.com/user-attachments/assets/9afa32bf-e2bd-4f29-a3d8-125255379024" />

### Reflection Answers

**1. How much of Part 1's effort did each clone save, and which step was the expensive one?**

Each clone skipped almost all of Part 1 — no partitioning, no downloading installer media, no running through the Ubuntu text installer, no manual GRUB setup. That's roughly 90%+ of the original effort avoided; a clone took seconds (`lvcreate -s`) versus the 20–40+ minutes of an interactive OS install. The expensive step was **1.4, running the actual OS installation** (Task 4) — answering installer prompts, partitioning, package installation, and the reboot cycle. Everything after that (writing the pygrub config, snapshotting, individualising) is comparatively trivial.

**2. What process would you put around updating a shared base image?**

- Never patch the live base directly while clones depend on it — boot a **throwaway copy** of the base, patch/test it there.
- Once verified, snapshot it as a **new versioned base image** (e.g. `lab2_1_vol_v2`) rather than overwriting the original in place.
- Roll new clones onto the new version; keep the old version until existing clones are migrated or retired.
- Test the new base against a staging clone before wide rollout, and keep a rollback path (previous version) available.

**3. Mapping today's lab onto a cloud "launch instance" workflow**

| Lab step | What it did | Cloud equivalent | Who/what handles it |
|---|---|---|---|
| Part 1 — build guest by hand, install OS | Created disk, kernel, config from scratch | Someone building the original machine image (AMI/template) | Image publisher / platform team (one-time) |
| Part 2 — patch and freeze the base | Brought the base to a clean, known state | Baking a golden/base image | Image publisher (one-time) |
| Task 8 — `lvcreate -s` snapshot | Instant copy-on-write disk for a new guest | Launching an instance from an image | Cloud platform (automatic, seconds) |
| Task 9 — write per-clone config | Defined name, memory, disk, MAC per guest | Instance launch parameters (instance type, name, network) | Cloud platform / launch API |
| Task 10 — `xl create` | Booted the new guest | Instance boot | Cloud platform |
| Task 11 — hostname, machine-id, SSH host keys | Individualised each clone by hand | Assigning a unique identity on first boot | **cloud-init**, run automatically inside the guest |

So the cloud platform automates everything through Task 10 (image → running instance in seconds), while the individualisation in Task 11 — hostname, machine-id, SSH host keys, network config — is exactly what **cloud-init** does automatically on an instance's first boot, reading metadata the platform hands it instead of you typing commands over a console.


### Tidy up

- Successfully ran the Tidy up and the following occurred
  - The VMs were destroyed.
  - The logical volumes were successfully deleted

- Ran the `sudo lvs` command to verify the lab VM's volume and the `ubuntu-lv` volume were the only logical volumes left on the host machine.

<img width="549" height="258" alt="image" src="https://github.com/user-attachments/assets/b251beee-182f-4f62-a6e3-33860ce94be6" />

- Verified the `Domain-0` was the only domain left on the host.

<img width="554" height="77" alt="image" src="https://github.com/user-attachments/assets/c2fc5001-4796-478c-9c6c-86ed3c48478f" />

