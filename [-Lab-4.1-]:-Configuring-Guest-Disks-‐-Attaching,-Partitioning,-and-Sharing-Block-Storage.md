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

- Shutdown the clone using the following command:

```bash
sudo xl shutdown clone1
```

<img width="577" height="90" alt="image" src="https://github.com/user-attachments/assets/1815b375-e5d8-4495-831b-3ea71455c3d8" />

- 

<img width="795" height="378" alt="image" src="https://github.com/user-attachments/assets/fcd1c173-ca95-473a-97a6-bb9a89441ada" />

## Wrap-up and reflection
## Stretch goal for fast finishers
## Tidy up
## Documentation