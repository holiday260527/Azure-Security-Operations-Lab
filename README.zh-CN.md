# Azure 安全运营实验环境

个人云安全实验环境，模拟一家英国公司的典型架构。

[English](README.md) · [中文](README.zh-CN.md)

## 关注方向
- Azure 安全
- 安全运营（SOC）
- 检测工程
- 事件响应
- 基础设施即代码（Terraform）
- 自动化

## 架构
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
