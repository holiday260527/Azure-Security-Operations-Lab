# Azure Security Operations Lab

Personal cloud security lab simulating a UK company.

[English](README.md) · [中文](README.zh-CN.md)

## Focus Areas
- Azure Security
- Security Operations (SOC)
- Detection Engineering
- Incident Response
- Infrastructure as Code (Terraform)
- Automation

## Architecture
```mermaid
graph TD
    Internet --> AzureFirewall[Azure Firewall]

    AzureFirewall --> VNet[Virtual Network]

    VNet --> ManagementSubnet[Management Subnet]
    VNet --> ProductionSubnet[Production Subnet]

    ProductionSubnet --> WindowsVM[Windows VM]
    ProductionSubnet --> LinuxVM[Linux VM]

    WindowsVM --> AMA[Azure Monitor Agent]
    AMA --> DCR[Data Collection Rule]
    DCR --> LAW[Log Analytics Workspace]
    LAW --> Sentinel[Microsoft Sentinel]
```
