
# Day 02 - Connecting Devices

## Overview

This lab focused on understanding network interfaces and the different types of cables used to connect networking devices. The lab applies concepts from Day 02 of Jeremy's IT Lab CCNA course by manually selecting appropriate cable types based on device interfaces, device types, and physical distances between devices.

## Objectives

- Understand different network interfaces and cable types.
- Differentiate between copper straight-through and crossover cables in UTP cables.
- Understand the differences between single-mode and multimode fiber-optic cables.
- Select appropriate cables based on device types and distance requirements.
- Understand the purpose of Auto MDI-X.
- Develop practical network cabling skills.

## Tools Used

- Cisco Packet Tracer

## Lab Procedure

1. Examined the provided network topology and identified the networking devices and available interfaces.
2. Connected PCs and servers to switches using copper straight-through cables.
3. Connected switches to other switches using copper crossover cables, given the lab scenario of auto mdi-x disabled.
4. Connected switches to routers using copper straight-through cables.
5. Evaluated the distances between routers to determine whether copper, multimode fiber, or single-mode fiber was appropriate for each connection.
6. Connected routers using copper crossover or fiber-optic cables based on distance requirements.
7. Reviewed the completed topology and cable selections.

The lab assumes that Auto MDI-X is disabled or unsupported, requiring manual selection of the appropriate copper cable type.

## Network Topology

![Day 02 Network Topology](./topology.png)

The topology consists of routers, switches, PCs, and a server interconnected using copper and fiber-optic cables. Packet tracer doesn't display fiber optic cables as single-mode or multimode. For example, R1 to R3 is single-mode fiber cable, but the illustration may look the same as R3 to R4, which used multi-mode based on the distances.

## Verification & Results

- Completed the required network topology.
- Applied appropriate cable selection rules based on device types.
- Considered physical distance when selecting copper or fiber-optic connections.
- Reinforced my understanding of network interfaces and Ethernet cabling.

This lab focused on physical network connectivity and cable selection rather than IP addressing, routing configuration, or end-to-end connectivity testing.

## Key Takeaways

- Copper straight-through and crossover cables differ in their wiring arrangements.
- Auto MDI-X allows compatible network interfaces to automatically adjust their transmit and receive pairs.
- Full Duplex: both devices can send and receive data at the same time = no collisions
- Standard twisted-pair Ethernet connections (UTP) generally support distances up to 100 meters.
- Fiber-optic cables support longer transmission distances than standard twisted-pair copper Ethernet cables.
- Single-mode fiber is generally suitable for longer distances than multimode fiber.
- Cable selection depends on device interfaces, Ethernet standards (IEEE), transmission distance, and network requirements.
- Establishing physical connections is a fundamental step in building a functional network.

## Lab Files

- [Packet Tracer File](./Day%2002%20Lab%20-%20Connecting%20Devices.pkt)

## Lab Reference

- [Jeremy's IT Lab - Day 02: Interfaces and Cables](https://www.youtube.com/watch?v=ieTH5lVhNaY)
- [Jeremy's IT Lab - Day 02: Connecting Devices](https://www.youtube.com/watch?v=K6Qt23sY68Y)
