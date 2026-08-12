# Lab 4.2: Xen-Tools - Automating Guest Creation, Update, and Removal

## Part 1 – Install Xen-Tools

### Task 1: Confirm your prerequisites

- Confirmed we have a useable LVM group
<img width="373" height="86" alt="image" src="https://github.com/user-attachments/assets/27f00c56-8ab6-4ddf-8a59-f426e5305b0d" />

### Task 2: Install the xen-tools package

- Updated the host machine's repositories and pulled down and installed `xen-tools`

<img width="564" height="238" alt="image" src="https://github.com/user-attachments/assets/16140928-8c1e-45b4-8aa1-eb61e087f383" />

<img width="481" height="108" alt="image" src="https://github.com/user-attachments/assets/a9d31805-7a2a-4c40-8af8-117d305f55db" />

## Part 2 – Create Your First Guest Image

### Task 3: Run xen-create-image

- Created our first guest image with the tool `xen-create-image` and used our volume group.

<img width="643" height="395" alt="image" src="https://github.com/user-attachments/assets/c7b62472-3091-494e-b437-c6c7ecf68cfc" />

- Successfully installed our first guest image

<img width="686" height="800" alt="image" src="https://github.com/user-attachments/assets/cc766a2c-37b2-41f2-9fc6-7159ef90a5de" />

## Part 3 – Review What Was Created

### Task 4: Verify the disk: LVM volumes

- Verified the logical volumes from the new guest were created

<img width="747" height="155" alt="image" src="https://github.com/user-attachments/assets/56f862ce-24ba-4933-b328-5ab51f227dc3" />

### Task 5: Verify the configuration: the guest's .cfg file

- `cat`ed the contents of the guest's `.cfg` config file.

<img width="556" height="796" alt="image" src="https://github.com/user-attachments/assets/cb5e8e7d-7cf5-4cb6-bf9d-84391b7bfa1c" />

### Task 6: Verify the OS: boot the guest and log in

- Created the VM using the config file
- Successfully booted into the machine

### Task 7: Review the build log

- Viewed the log file of the Ubuntu Bionic VM Josh created.

<img width="521" height="650" alt="image" src="https://github.com/user-attachments/assets/5630326a-2de2-4ec9-a95c-c1cac23ebfd8" />

## Part 4 – Where the Defaults Come From

### Task 8: Inspect the Xen-Tools configuration file

- Inspected the `xen-tools` configuration file and filtered for specific keywords

<img width="514" height="102" alt="image" src="https://github.com/user-attachments/assets/9ff1ec39-9092-4d33-9ba7-2f03f6be64e0" />

### Task 9: See which distributions are available

- Listed the different distributions available to be installed by `xen-tools`

<img width="414" height="273" alt="image" src="https://github.com/user-attachments/assets/1c0a1a74-d084-4d6b-8215-b004e92b100f" />

## Part 5 – Build a Second Image with a Different Distribution

### Task 10: Build a Debian-based guest

- Built a Debian guest running on Debian 10 (Buster)
  - Used Debian Buster, and added the `--mirror` flag to add the Debian Archive mirror, since Buster is an archived release.
```bash
sudo xen-create-image --hostname=lab41img-deb --lvm=ubuntu-vg --dist=buster --mirror=http://archive.debian.org/debian --memory=512M --dhcp
```

<img width="530" height="716" alt="image" src="https://github.com/user-attachments/assets/f84932ab-ee1b-47c2-9222-486a0b079999" />

- Verified the lab 41 Debian image exists

<img width="446" height="364" alt="image" src="https://github.com/user-attachments/assets/6ea36915-6276-4dd2-a343-c38ac39258c0" />

- Successfully logged-in to the Debian Buster VM through the `root` user

<img width="516" height="217" alt="image" src="https://github.com/user-attachments/assets/ee1eb89f-0e78-4cff-a216-26748917b629" />

## Part 6 – Manage the Guest Lifecycle

### Task 11: List every Xen-Tools-managed image
### Task 12: Update an offline guest
### Task 13: Delete a guest image

## Stretch goal — for fast finishers