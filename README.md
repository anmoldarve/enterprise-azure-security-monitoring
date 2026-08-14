# Enterprise Azure Security Monitoring Environment

A segmented, enterprise-style network security monitoring environment built end-to-end on Microsoft Azure — designed, deployed, and validated hands-on to simulate the network architecture and monitoring practices used by real-world Security Operations Centers (SOCs).

**Author:** Yash Paghada
**Platform:** Microsoft Azure · Microsoft Sentinel · Microsoft Defender

---

## Architecture

![Architecture Diagram](./architecture-diagram.jpg)

Four logically isolated Virtual Networks (VNets) simulate segmented business units. VNet 1 hosts the core security stack — Azure Bastion for secure access and Microsoft Sentinel / Microsoft Defender for centralized monitoring. All four networks report telemetry into a single Log Analytics workspace, giving one unified view of activity across the environment.

| Component | Detail |
|---|---|
| Cloud Platform | Microsoft Azure |
| Network Segments | 4 Virtual Networks (10.0.0.0/16, 10.1.0.0/16, 10.2.0.0/16, 10.3.0.0/16) |
| Secure Access | Azure Bastion — zero public-IP exposure on any endpoint |
| SIEM / Monitoring | Microsoft Sentinel + Log Analytics Workspace |
| Endpoint Protection | Microsoft Defender for Endpoint |
| Network Segmentation | Network Security Groups (NSGs) per VNet |
| Inter-network Connectivity | VNet Peering (VNet1↔VNet2, VNet3↔VNet4) |

## What Was Built

1. **Foundation** — Dedicated Resource Group, first Virtual Network (V-Net1, 10.0.0.0/16), first endpoint VM.
2. **Secure Remote Access** — Azure Bastion deployed for browser-based, encrypted access to every VM, with zero systems directly exposed to the internet.
3. **Centralized Monitoring** — Log Analytics Workspace provisioned, Microsoft Sentinel enabled as the SIEM, and the Windows Security Events data connector configured with a Data Collection Rule to stream endpoint telemetry.
4. **Network Segmentation Expansion** — Three additional VNets (V-Net2, V-Net3, V-Net4) deployed, each with its own address space and endpoint VM.
5. **Private Connectivity** — VNet Peering established between V-Net1↔V-Net2 and V-Net3↔V-Net4, enabling controlled communication without traversing the public internet.
6. **Detection Pipeline Validation** — A live KQL query (`SecurityEvent | take 1000`) executed in Sentinel confirmed telemetry was flowing end-to-end from multiple endpoint VMs into the centralized workspace.

## Real-World Troubleshooting

- **Oversized VM deployment:** A misconfigured Availability Zone setting caused Azure to plan a 3-VM deployment behind a load balancer. Identified and corrected by reverting to a single VM with no infrastructure redundancy.
- **Microsoft 365 permission boundary:** Connecting M365 activity logs to Sentinel required Global Administrator / Security Administrator tenant-level rights, distinct from Azure subscription-level access — a common real-world SOC onboarding constraint, documented rather than worked around.

## Skills Demonstrated

- Cloud network architecture and IP address space planning
- Network segmentation and isolation using VNets and NSGs
- Zero-exposure remote access design using Azure Bastion
- SIEM deployment and configuration using Microsoft Sentinel
- Data connector and Data Collection Rule configuration
- Secure inter-network connectivity using VNet Peering
- Log validation and query writing using Kusto Query Language (KQL)
- Real-world troubleshooting of misconfigurations and permission boundaries

## Full Report

The complete build walkthrough — with 30+ annotated screenshots covering every step from resource group creation through live detection validation — is available on request (full Word doc with figure-by-figure screenshots).
