---
layout: ../layouts/SiteLayout.astro
title: Long-Range Mesh-based communications (Mesh)
description: All you need to know about MeshCore and Meshtastic.
---

## LoRa in General

The mesh networks provide another means of off-grid communication in the 900 MHz band through text messages. LoRa also supports data communication and sensor monitoring across the network. Three popular networks exist within the LoRa world, and the hardware works with all three. MeshCore and Meshtastic are two off-grid, text-based messaging protocols that provide an alternative means of communication. Use varies by area. For example, the plains states (Iowa, the Dakotas, and Missouri) use Meshtastic almost exclusively, although that is changing. Other states, including Wisconsin, Michigan, Illinois, and Minnesota, focus on MeshCore.

## MeshCore

<img src="../images/mesh_repeater.JPG" alt="MeshCore repeater" width="400" style="float: right; margin: 5px;">
MeshCore is an open-source LoRa mesh platform for sending text off-grid — no internet, no cell, no subscription. It runs on the same cheap LoRa boards as Meshtastic; it’s just different firmware.

Its big idea is roles. Instead of every node relaying everything (which gets noisy fast), MeshCore splits the network into companions, repeaters, and room servers. Companion radios don’t rebroadcast by default, so the airwaves stay clear and the mesh scales cleanly — you grow coverage by placing repeaters up high, not by adding chatter. (lifted from [RFLab.io: MeshCore](https://rflab.io/topics/MeshCore.html))

HVARC members have participated in MeshCore activities since 2026. Some HVARC members assisted UWP-ARC (UW-Platteville's student club) with installing repeaters in Platteville. The area's backbone repeaters are **UWP-1-Platteville-Mound** mounted to a building atop the Platte Mound by the "M" and **UWP-7-Hospital** (some assistance of members of HVARC) sits atop the Southwest Health main building's upper roof, which cover a wide area of Grant, Iowa, and Lafayette counties and links us to the rest of the **Dubuque mesh**, **Madison mesh**, and beyond. Both repeaters are installed high enough to potentially connect with stations in Potosi, Lancaster, and Hazel Green. The UWP Club has also installed a campus repeater on the roof of Ottensman Hall, **UWP-6-Otts**. Members of HVARC have also assisted in installing repeaters in Hazel Green. The network is part of a larger-scale mesh centered around Madison that includes Dodgeville, Janesville/Beloit, Portage, Sauk City, and areas beyond Milwaukee and Chicago.

The long-term goal is to assist with establishing meshes in neighboring counties in Illinois, Iowa, and Wisconsin along the Mississippi River and to help support and train users and maintainers.

Individual members have already set up companion radios (used with smartphone apps to send messages and manage repeaters), installed MeshCore repeaters at their homes, and/or set up observers and room servers.

With a networked mesh such as MeshCore, the strategic placement of repeaters helps ensure that data is transmitted and received efficiently. Room servers provide a means of storing messages for later retrieval. Companions, repeaters or room servers can also serve as "observers," which collect information on repeaters and rooms and map them for reference. [RFLab.io](https://rflab.io/index.html) provides tools to help set up infrastructure at home and for large-scale tower installations.

### Resources

- [Official Site](https://MeshCore.io) - [Discord](https://discord.gg/9CuBE47KR)
  - [MeshCore docs](https://docs.MeshCore.io/?utm_source=chatgpt.com)
- [RFLab.io](https://rflab.io) - [Discord](https://discord.gg/SRxKpRWrBQ): Wisconsin-based community dedicated to promoting mesh networking and providing resources, with a focus on MeshCore tools.
  - CoreScope: Live monitor of the mesh network worldwide as packets hop from repeater to repeater, with details of packet types for examination and improvement.
  - Tower Map: Map of existing Wisconsin towers that could be candidates for new wide-area repeaters, with a tool to calculate reachability.
- [Meshmapper](https://meshmapper.net/) - [Discord](https://discord.gg/KbqcJVzYP): A real-time map of repeaters and room servers and a grid-based record of coverage mapped to the repeaters along with repeater statistics. Crowdsourced through wardriving or pinging repeaters along roads, and observer collected data.
  - Region maps: [DBQ](https://dbq.meshmapper.net) is our region; [MSN](https://msn.meshmapper.net/) is our sister region (Iowa County, Wisconsin).

#### Local MeshMapper map

Focused on the active mesh around Platteville down to Hazel Green

<!-- markdownlint-disable-next-line MD033 -->
<iframe title="Local MeshMapper repeater and coverage map" src="https://dbq.meshmapper.net/?preset=all&amp;m=std&amp;l=rep.rcov.nz&amp;cm=std&amp;lat=42.63668&amp;lon=-90.44716&amp;zoom=11.28" loading="lazy" style="width: 100%; height: 900px; border: 0;"></iframe>

[Open the map on MeshMapper](https://dbq.meshmapper.net/?preset=all&m=std&l=rep.rcov.nz&cm=std&lat=42.63668&lon=-90.44716&zoom=11.28)

## Meshtastic

Meshtastic turns an inexpensive radio board into a node on a self-healing mesh network. Each node can send and receive short text messages and share GPS location, and — crucially — every node relays for the others. A message hops node to node until it reaches you, so the network’s reach grows with every person who joins.

It runs over LoRa (Long Range) radio in a license-free band, so anyone can use it — no ham license, no SIM card, no monthly bill. Messages are encrypted with AES-256 by default. It’s a favorite for hiking, overlanding, events, emergency prep, and just covering a town with a community network.

There are opportunities to work with Meshtastic in Dubuque and beyond in Iowa, and it is active in parts of Wisconsin such as Milwaukee. However, we have had little success getting started with this form of mesh. Individual members are welcome to participate if they wish. (Adapted from [RFLab.io: Meshtastic](https://rflab.io/topics/meshtastic.html))

### Resources

- [Official Site](https://www.meshtastic.org) - [Discord](https://discord.gg/meshtastic)
- [MeshConsin](https://meshconsin.org/#about) - [Discord](https://discord.gg/f3cU7kPbHg) - Wisconsin resource site (for both Meshtastic and MeshCore)
- [Iowa Mesh Net](https://iowamesh.net/)
