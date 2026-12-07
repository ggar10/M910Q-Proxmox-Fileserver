# Lenovo ThinkCentre M910Q Tiny – Proxmox Fileserver

**A practical homelab hardware modification**  
Original hardware implementation and photographs: **Gino Roelandt – Italy**

> This repository documents one working installation. Some hardware details (exact Coral form factor, exact PCIe link width/speed, SSD models and capacities, and software versions) have not yet been recorded. Please do not assume these details.

## 1. Project overview

This project documents a Lenovo ThinkCentre M910Q Tiny used as a multifunctional homelab server.

The system runs Proxmox VE and combines:
- Frigate with four surveillance cameras and person detection
- A Google Coral TPU for hardware-accelerated detection
- Three independent NVMe SSDs
- A Samba server sharing the SSDs with other Proxmox servers, laptops and Home Assistant running on a Raspberry Pi

## 2. Host hardware

| Component | Specification |
|---|---|
| Computer | Lenovo ThinkCentre M910Q Tiny |
| CPU | Intel Core i5-6500T |
| Memory | 16 GB RAM |
| Hypervisor | Proxmox VE |
| PCIe switch | ASMedia ASM2824 |
| Expansion card | Four-slot M.2 NVMe PCIe expansion card |
| Riser | M.2 NVMe M-Key to PCIe x16, PCIe 3.0, 90-degree |
| Accelerator | Google Coral TPU |
| Storage | Three independent NVMe SSDs; capacities/models not specified |

## 3. Expansion hardware

### Four-slot M.2 expansion card

Product description supplied by the builder:  
“Split-Free M.2 NVMe To PCIe 3.0 X8 Expansion Card Adapter ASM2824 4-Quad”

AliExpress link: https://a.aliexpress.com/_ExjZBry

### M.2-to-PCIe riser

Product description supplied by the builder:  
“Riser Cable M.2 NVME To PCIE X16 Adapter Graphics Extension Cable 90 Degree PCI Express 3.0”

AliExpress link: https://a.aliexpress.com/_EJ2s1uQ

The riser connects the Lenovo's internal M.2 NVMe interface to the expansion card. The ASM2824 PCIe switch provides downstream connectivity for the devices.

The card's PCIe x8 description refers to its connector/interface specification; it does not mean the M910Q's M.2 connection provides eight active lanes. The devices share the bandwidth available from the host connection.

## 4. Device layout

| Expansion-card slot | Device | Use |
|---|---|---|
| 1 | Google Coral TPU | Frigate detection acceleration |
| 2 | NVMe SSD 1 | Independent storage |
| 3 | NVMe SSD 2 | Independent storage |
| 4 | NVMe SSD 3 | Independent storage |

## 5. Software and services

### Proxmox VE
Proxmox VE runs on the Lenovo M910Q and provides the virtualization platform.

### Frigate
Frigate is used with four cameras and person detection. A Google Coral TPU is installed for detection acceleration.

### Samba
A Samba server shares the three NVMe SSDs over the local network. Clients include other Proxmox servers, laptops and Home Assistant running on a Raspberry Pi.

## 6. Installation photographs

The `images/` directory contains the original installation photographs supplied by Gino Roelandt.

## 7. Practical notes

- The three NVMe SSDs are used as separate drives, not described here as a RAID or ZFS pool.
- The upstream PCIe bandwidth is shared by the connected devices.
- Ensure the expansion card is mechanically supported and electrically insulated.
- Provide adequate cooling for the switch and NVMe drives.
- Keep independent backups of important data; separate drives and Samba shares are not themselves a backup.
- Exact Coral module form factor, PCIe link negotiation, SSD models/capacities and software versions can be added after verification.

## 8. Credits

**Original hardware implementation, practical configuration and installation photographs: Gino Roelandt – Italy.**

This project is shared to help other Lenovo Tiny, Proxmox and homelab enthusiasts learn from a real-world installation.

## 9. Questions and contributions

Use the repository's **Discussions** tab for questions and experiences, and **Issues** for corrections or technical problems. Discussions can be enabled in the repository settings after creation.
