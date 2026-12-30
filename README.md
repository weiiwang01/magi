# Trilithon Magi

[Discord: join the discussion](https://discord.gg/MGsmVCfWBw) | [YouTube: video demo](https://www.youtube.com/@WeiisWorkshop)

Trilithon Magi is the world's smallest Raspberry Pi cluster. Despite its
miniaturized form factor, it integrates three Raspberry Pi Compute Module nodes,
three full-size M.2 SSD slots, and a five-port Gigabit Ethernet switch.

In addition to its basic cluster functionality, Trilithon Magi features a board
management controller (BMC) for local out-of-band management and remote
out-of-band management via SSH. Two Trilithon Magi clusters can also be
connected to each other using a regular USB-C cable to form an interconnected
six-node cluster using the world's first USB-C Ethernet Alternate Mode.

![Trilithon Magi cluster](./images/magi.jpg)

## Technical Specifications

- Dimensions: 122 x 85 x 9.8 mm
- Compute
    - 3x Raspberry Pi Compute Modules (supporting CM5 and CM4)
- Network
    - 5+1-port Gigabit Ethernet switch (5x 1000BASE-T + 1x 2.5G HSGMII)
- Connectivity
    - 1x USB-C port (20 V 5 A input, 5 V 3 A output, USB 3.0 at 5 Gbps)
    - 1x USB-C port (20 V 3 A input, 5 V 3 A output, USB 3.0 at 5 Gbps, USB-C
      Ethernet Alternate Mode (2.5 Gbps))
    - 3x M.2 2280 NVMe SSDs (PCIe 3.0 x1)
    - 1x 1000BASE-T Ethernet (RJ45)
- Management
    - integrated 4-port USB 2.0 hub connected to the Raspberry Pi nodes for
      flashing eMMC
    - Board management controller
        - 100BASE-T Ethernet interface
        - Out-of-band management for the entire cluster (power, console, etc)
        - USB ACM serial for local out-of-band management
        - SSH for remote out-of-band management
        - Hardware security chip for TRNG, elliptic curve acceleration, and
          hardware key storage
- Cluster interconnect
    - Two clusters can be connected using a regular USB-C cable to form an
      interconnected 6-node cluster
    - 2.5 Gbps trunk connection between two cluster Ethernet switches using the
      world's first USB-C Ethernet Alternate Mode
    - 45 W bidirectional power sharing between two clusters over USB-C

![Trilithon Magi system diagram](./images/magi-diagram.png)
