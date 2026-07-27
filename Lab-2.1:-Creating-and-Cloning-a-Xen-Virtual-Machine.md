## Part 1: Create a disk partition & Create a guest in domU

Task 1: Create a logical volume for the guest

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

```bash

```