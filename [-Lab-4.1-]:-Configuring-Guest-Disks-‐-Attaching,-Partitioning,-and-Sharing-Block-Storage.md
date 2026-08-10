## Introduction
## Part 1 – Create the backing storage in dom0
### Task 1: Create a logical volume for guest storage

- Listed our main volume group `ubuntu-vg` with 
```bash
sudo vgs
```
- Created a new logical volume called `storage-vol` on our VG with
```bash
sudo lvcreate -L 1G -n storagevol ubuntu-vg
```

<img width="745" height="245" alt="image" src="https://github.com/user-attachments/assets/030400aa-d495-47c3-94a7-ec8a18edabf5" />

## Part 2 – Attach the volume to the guest
### Task 2: Add a second disk to the diskspec

- Added the storage volume to the disk configuration for Clone 1

<img width="785" height="477" alt="image" src="https://github.com/user-attachments/assets/16e3f679-59d6-4b0a-8c1b-1b4439781797" />

- Had to change the `my-vg` to the correct volume group name: `ubuntu-vg`

<img width="785" height="477" alt="image" src="https://github.com/user-attachments/assets/5a280f03-fb7a-41c3-b66c-0649268fa3d1" />

### Task 3: Restart the guest so it sees the new disk

- Shutdown the guest using
```bash
sudo xl shutdown clone1
```
<img width="442" height="43" alt="image" src="https://github.com/user-attachments/assets/09f9a2e9-7ea5-4c0e-a55a-234814277ab2" />

- Created the clone using
```bash
sudo xl create /etc/xen/clone1.cfg
```
<img width="609" height="113" alt="image" src="https://github.com/user-attachments/assets/d511b603-ae16-4a80-bdac-fc55591233e2" />

### Checkpoint
- Connected into the guest and verified it had two disks.
- Used `sudo xl console clone1` to remote into the guest.
<img width="609" height="113" alt="image" src="https://github.com/user-attachments/assets/89a87393-eb49-4813-ad8f-47353f224740" />


## Part 3 – Partition the new volume

### Task 4: Create a partition with fdisk

- Used the command `sudo fdisk /dev/xvdb`

<img width="544" height="701" alt="image" src="https://github.com/user-attachments/assets/84c73967-22c2-4e76-8f0b-595909df497a" />


- Created a new partition `/dev/xvdb1` and verified it existed on the guest.

<img width="409" height="154" alt="image" src="https://github.com/user-attachments/assets/8407c91c-025d-47cb-aafc-cb0c2f731c34" />

## Part 4 – Create a filesystem
### Task 5: Format the partition as ext4

- Formatted the partition as an `ext4` partition with the following command:
```bash
sudo mkfs.ext4 /dev/xvdb1
```

<img width="489" height="215" alt="image" src="https://github.com/user-attachments/assets/409658a0-41bc-49c7-b0d0-be8fcc3d1d9b" />

<img width="423" height="54" alt="image" src="https://github.com/user-attachments/assets/fa704a48-2118-4f49-9098-bf8d28498ba6" />

## Part 5 – Mount and use the volume
### Task 6: Mount the filesystem

- Made the mount directory with
```bash
sudo mkdir /mnt/storage
```
- Mounted the new partition to the mount point using
```bash
sudo mount /dev/xvdb1 /mnt/storage
```

- Verified the partition was mounted using
```bash
df -h /mnt/storage
```

<img width="381" height="94" alt="image" src="https://github.com/user-attachments/assets/3f65625e-b568-4531-808f-54873491bc25" />

- Added some output to a text file on the storage directory

```bash
sudo bash -c ’echo "hello from the storage volume" > /mnt/storage/test.txt’
cat /mnt/storage/test.txt
ls -l /mnt/storage
```

<img width="627" height="128" alt="image" src="https://github.com/user-attachments/assets/86fe58b6-9b75-41f3-99b0-a34afe74d39e" />

### Task 7: Make the mount persistent (optional but recommended)

- Made the mount persistent by adding the following line to the filesystem table `/etc/fstab`

<img width="593" height="309" alt="image" src="https://github.com/user-attachments/assets/1d51e743-822f-4d70-9ede-63a6e325bf21" />

- Unmounted the storage directory and mounted everything through `fstab`

```bash
sudo umount /mnt/storage
sudo mount -a
df -h /mnt/storage 
```

<img width="383" height="121" alt="image" src="https://github.com/user-attachments/assets/133bb5c4-3e60-43f9-8878-68754d69c7cf" />

### Checkpoint 2

- Difference between formatting and mounting
  - Formatting a partition creates a filesystem that can be accessed by the host machine, whereas mounting allows a location for the partition to be accessible.

## Part 6 – Moving the volume to another guest
### Task 8: Hand the volume off, cleanly

- Piped output to a new file using a pipe of the `echo` and `tee` commands
using 

```bash
echo "Created on guest 1. Can guest 2 see this?" | sudo tee /mnt/
/storage/sharedfile.txt
```

- Unmounted the storage volume
```bash
sudo umount /mnt/storage
```

<img width="577" height="90" alt="image" src="https://github.com/user-attachments/assets/1815b375-e5d8-4495-831b-3ea71455c3d8" />

- Shutdown the clone using the following command:

```bash
sudo xl shutdown clone1
```
- Added the storage partition as a disk in the config for Clone 2

<img width="795" height="378" alt="image" src="https://github.com/user-attachments/assets/fcd1c173-ca95-473a-97a6-bb9a89441ada" />

- Spun up clone 2

```bash
sudo xl create /etc/xen/clone2.cfg
```

- Had to create the logical volume for Clone 2 using the following command

```bash
sudo lvcreate -s -L 1G -n clone2 /dev/ubuntu-vg/lab2_1_vol
```

- Re-run the command to create the second clone

<img width="679" height="139" alt="image" src="https://github.com/user-attachments/assets/0642781e-e17c-47d4-ac55-94ba681e2519" />

- Verified the two disks appeared on Clone 2

<img width="306" height="113" alt="image" src="https://github.com/user-attachments/assets/6644592d-cd0b-4698-8ce4-5ad5aa98bdee" />

- Mounted the `/dev/xvdb1` partition to the storage mountpoint on Clone 2
- Verified the contents from the `sharedfile.txt` showed on Clone 2

<img width="410" height="107" alt="image" src="https://github.com/user-attachments/assets/9319de36-d668-420f-9855-507f131a840b" />

## Wrap-up and reflection

**Question 1 — You performed six operations — `lvcreate`, editing the diskspec, `fdisk`, `mkfs.ext4`, `mount`, editing `fstab`. For each, state whether it ran in dom0 or in the guest, and why it belongs on that side of the virtualisation boundary.**

The mentioned commands were all ran in the guest domain, and those commands belong in that domain as the new disks were being created on the guest rather than `Dom0` or the main host

---

**Question 2 — The full stack for a write to `/mnt/storage/test.txt`**

Working from the guest's application down to the physical disk:

1. **Application layer (guest)** — a process (e.g. `bash`/`echo`) writes to the path `/mnt/storage/test.txt`.
2. **VFS / mount point (guest)** — the kernel resolves `/mnt/storage` to the mounted filesystem, which is the ext4 filesystem living on `/dev/xvdb1`.
3. **Filesystem layer (guest)** — ext4 translates the write into blocks, updates inodes, directory entries, and free-space bitmaps on `xvdb1`.
4. **Partition layer (guest)** — `/dev/xvdb1` is a partition inside the partition table on the whole disk `/dev/xvdb`.
5. **Virtual block device / vdev (guest↔Xen boundary)** — `xvdb` is the frontend virtual disk the guest kernel sees; the Xen blkfront/blkback drivers pass the I/O request across the guest/dom0 boundary.
6. **Diskspec / backend target (dom0)** — Xen's diskspec maps `xvdb` to the real backing device, `/dev/<vg>/storagevol`.
7. **LVM logical volume (dom0)** — `storagevol` is a logical volume, which LVM maps onto extents within the volume group.
8. **Physical disk (dom0/hardware)** — the volume group's extents ultimately map to physical sectors on the real block device (e.g. the host's disk or RAID array).

So the write passes through roughly **five layers of naming/translation**: filesystem path → partition (`xvdb1` on `xvdb`) → virtual device name across the Xen boundary → diskspec target → LVM logical volume → physical sectors. Each layer only knows about the one below it, which is exactly why "am I in dom0 or the guest" matters — a name like `xvdb` means something completely different depending on which side you're standing on.

---

**Question 3 — One advantage and one new risk of volume/guest independence**

- **Advantage:** Because the volume's lifecycle isn't tied to any one guest, you can destroy, rebuild, or replace the guest (e.g. reinstalling the OS, moving to a new VM image, or scaling to a new instance) without touching the data — the volume just gets reattached. This is the same benefit cloud block storage sells: you can upgrade or replace compute independently of persistent data, and back up the volume on its own schedule regardless of what's happening to the guest.

- **Risk:** A volume with no guest attached, or one nobody remembers attaching, can silently persist — consuming storage, holding stale or sensitive data, or being forgotten in capacity planning. Worse, because the lab explicitly warns against mounting the same raw ext4 volume in two guests at once, a forgotten or undocumented attachment could later get attached to a *second* guest by someone unaware it's already in use elsewhere, risking simultaneous read/write and filesystem corruption. Independence from a single guest's lifecycle means the volume also loses the "when the guest dies, so does its storage" safety net that limits accidental reuse.

## Tidy up

```bash
sudo umount /mnt/storage 2>/dev/null || true
sudo lvs # storagevol should still be listed
```