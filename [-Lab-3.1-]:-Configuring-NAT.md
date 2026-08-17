# Part 1 - Remove bridged networking from dom0

## Task 1: Switch dom0’s Netplan from a bridge back to a plain interface

- Edited `dom0` interface to be a plain one instead of a bridge

<img width="945" height="250" alt="image" src="https://github.com/user-attachments/assets/a7c118a2-d630-47c1-8dfd-a948e40c9830" />

- Applied the config using `sudo netplan apply`
- Rebooted the machine to apply the changes with `sudo reboot`
- Verified the Xen interface now appears as a NATted interface under the main ethernet interface on the host machine.

<img width="741" height="219" alt="image" src="https://github.com/user-attachments/assets/0ee37fae-1b71-484e-821e-b21aaac0e8da" />

# Part 2 - Turn dom0 into a router

## Task 2: Enable IP forwarding persistently

- Enabled IP forwarding on the main host

<img width="935" height="419" alt="image" src="https://github.com/user-attachments/assets/216147f9-01aa-4d25-83c3-8131eab60da1" />

# Part 3 - Set up NAT with iptables

## Task 3: Add the masquerade rule

Added the masquerade rule using `iptables`

<img width="659" height="129" alt="image" src="https://github.com/user-attachments/assets/29bf2584-ca08-4603-94c6-cfc2460aea6e" />

## Task 4: Make the rule survive a reboot

- Installed a packet to allow for the persistance of `iptable` rules

<img width="653" height="317" alt="image" src="https://github.com/user-attachments/assets/305a95a3-2f87-49ba-b92b-97ecd9756139" />

- Made the rules persistent with `sudo netfilter-persistent save`

<img width="664" height="51" alt="image" src="https://github.com/user-attachments/assets/dcdaa3d8-1f38-4a4b-9251-5b9af4664c80" />

# Part 4 - Point the guest at NAT

Implemented our custom NAT Script at the file `/etc/xen/scripts/nat-vif-test`

<img width="943" height="460" alt="image" src="https://github.com/user-attachments/assets/10b734f4-83ae-4fa8-8c1f-c121aa5a7e0d" />

Made the script exectuable using the `chmod +x` command

## Task 5: Update the guest’s vif line

- Updated the `vif` line in the guest machines config to utilize the custom NAT script to create the VIF

<img width="936" height="318" alt="image" src="https://github.com/user-attachments/assets/1204a1f6-5c5d-40d3-aa9d-950a4865383e" />

- Had to recreate the logical volume for the first clone of the Lab 2.1 VM

<img width="785" height="126" alt="image" src="https://github.com/user-attachments/assets/25347580-b617-4da3-970e-853ded9cee91" />

- Recreated the guest machine with the clone 1 config

<img width="664" height="112" alt="image" src="https://github.com/user-attachments/assets/f816aea8-8aa4-4290-abf4-a7a875b7f799" />


Reflective Question:

# Part 5 - Configure static networking inside the guest

## Task 6: Set a static address in the guest

- Set a static IP for the guest machines interface

<img width="541" height="312" alt="image" src="https://github.com/user-attachments/assets/224196a3-7ae5-40c1-a306-9fd6c7630d46" />

- Modified the Netplan config

```yaml
# This file describes the network interfaces available on your system
# For more information, see netplan(5).
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.5.2/24
      routes:
        - to: 0.0.0.0/0
          via: 192.168.5.1
      nameservers:
        addresses:
          - 192.168.5.1
          - 1.1.1.1
```

- Applied the config using `sudo netplan apply`

# Part 6 - Verify and test

## Task 7: Prove the path works, layer by layer

- Did layer by layer testing for network reachability

<img width="476" height="222" alt="image" src="https://github.com/user-attachments/assets/1fdc0960-2417-4a49-877a-7892046a99aa" />

- DNS resolution failed because of not using the Polytech DNS servers
  - Had to modify the two address under the `addresses` section under the `nameservers` section to point to the Polytech DNS servers.

<img width="238" height="77" alt="image" src="https://github.com/user-attachments/assets/d8e3ef86-6b8f-434f-8ef7-99cd74b07a45" />

# Part 7 – Restore bridged networking

## Task 8: Revert the changes

1. Restored the bridge interface within the `Dom0`s Netplan file

<img width="200" height="208" alt="image" src="https://github.com/user-attachments/assets/e3a71fcc-1b7c-46eb-99d8-1fa93d1600f9" />

2. Restored the default VIF on the guest machine

<img width="581" height="386" alt="image" src="https://github.com/user-attachments/assets/662ff19a-2c46-41fa-b736-19a8b017c65a" />

4. Removed the NAT rule

<img width="646" height="94" alt="image" src="https://github.com/user-attachments/assets/9a2433d5-f056-449b-a04d-b20e68880b82" />

- Confirmed the guest could boot and reach the internet

<img width="646" height="94" alt="image" src="https://github.com/user-attachments/assets/636bff65-2343-4bd6-9fb6-dff7ce2b33e2" />

# Wrap-up and reflection

## Reflection record answers in your lab report

## Lab Report Answers

### 1. Bridging vs NAT

**Address assignment:**
- **Bridging** — the guest's virtual NIC is attached directly to the physical LAN segment, so it gets its IP the same way any other physical machine would: from the LAN's own DHCP server, in the LAN's own subnet.
- **NAT** — the guest sits behind a virtual internal network. It gets its IP from a DHCP service running on the host (dom0), in a private subnet that has nothing to do with the LAN's addressing.

**Reachability from the LAN:**
- **Bridging** — the guest is a first-class citizen on the LAN. Other machines on the LAN can address it directly, and it's exposed exactly like any physical host.
- **NAT** — the guest is hidden behind the host's address. LAN machines only ever see the host's IP; the guest has no address that's routable from outside the private NAT segment.

**Where the security boundary sits:**
- **Bridging** — the boundary is wherever the LAN's own perimeter is (router/firewall at the network edge). The guest is fully inside that boundary, with no extra isolation from the host.
- **NAT** — the boundary sits at the host itself. The host's NAT/masquerade rule is the checkpoint between the guest and everything else.

**When to choose each:**
- Choose **bridging** when the guest needs to act as a full peer on the LAN — e.g. a server that other machines must reach directly, or a device that needs to participate in LAN broadcast/discovery protocols.
- Choose **NAT** when the guest just needs outbound access and shouldn't be independently reachable — e.g. a lab VM, a dev sandbox, or anything where you want the host to mediate and control exposure.

### 2. Forwarding vs NAT — two separate steps

- **IP forwarding** (`net.ipv4.ip_forward=1`) tells the host's kernel to actually route packets between interfaces instead of dropping any packet that isn't addressed to the host itself. Without it, the host behaves like a normal endpoint, not a router — a packet arriving from the guest destined for the internet just gets discarded.
- **The NAT (masquerade) rule** rewrites the source address of outbound packets from the guest's private IP to the host's own (routable) IP, and tracks the mapping so return traffic gets sent back to the correct guest.

**Why forwarding alone isn't enough:** even with forwarding enabled, a packet leaving the guest still has a private source address (e.g. `192.168.5.2`). Once it reaches the real internet, replies would need to come back to that private address — which is not routable outside the private segment. Real-world routers would simply drop or fail to route packets to/from private addressing. NAT is what makes the private guest "look like" the host to the outside world, so replies can find their way back.

### 3. NAT as outbound-only by default

This is a useful default because it means **nothing can initiate a connection into the guest from outside** unless the host operator explicitly allows it. The guest can reach out (browse, update, download), but by default presents no attack surface to inbound connections — there's no listening port on the guest that's reachable from the internet, because the NAT table has no entry mapping an external port to it.

To deliberately publish a service running inside the guest, you'd need to add an explicit **port-forwarding (DNAT) rule** on the host — mapping a chosen port on the host's external address to the guest's private IP and port — so that inbound connections to that port get redirected into the guest instead of being dropped.

### 4. Why enforcing the boundary in dom0 is stronger than a guest-side firewall

A firewall running *inside* the guest only works if the guest OS is intact and behaving correctly. If the guest is compromised, an attacker with root/admin inside it can disable or rewrite its own firewall rules — the enforcement point and the thing being protected are the same machine.

The masquerade/NAT rule living in **dom0** puts the enforcement point *outside* the guest's control entirely. Even a fully compromised guest cannot touch dom0's iptables/nftables rules, because it has no access to the host at all — it only sees its own virtual NIC. This means the security boundary can't be disabled or bypassed from inside the thing it's meant to contain, which is a much stronger guarantee than a firewall the guest itself is trusted to maintain.