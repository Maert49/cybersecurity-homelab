# Enterprise Hyper-V cybersecurity homelab

**Can I show that a control changed the traffic or events I expected?** I built a small Windows domain and a separate test network on Hyper-V to answer that question. Two investigations gave different results. The firewall blocked the selected traffic while web access continued. A Windows policy refresh succeeded while dropped-packet logging stayed off.

[Read the investigation notes](docs/control-validation.md) · [See the validation plan](docs/control-validation.md#next-validation)

## Architecture

The diagram combines historical build stages. Lines show network attachment, without implying that every connection was permitted or every guest ran at once.

```mermaid
flowchart TB
    U["Hyper-V upstream NAT"] --- F["FortiGate VM"]
    F --- C["Domain network"]
    F --- T["Test network"]
    C --- D["Windows Server 2022 • AD DS and DNS"]
    C --- S["Server Core • domain member"]
    C --- W["Windows 11 • joined workstation"]
    T --- K["Kali Linux • test client"]
    T -.-> L["Ubuntu Server • historical test target"]
```

The dotted link denotes a historical placement that needs reconfirmation. The test switch was internal, so the host also had a network presence. I would treat that as a separate exposure when reviewing segmentation. The five-zone redesign and central monitoring stack are outside this build.

## What I implemented

| Stage | Work | Evidence and limits |
| --- | --- | --- |
| Routing and filtering | Connected separate Hyper-V networks through FortiGate and configured outbound NAT and policy ordering. | Packet observations and a deny trace support the tested path. They say little about traffic that stays on one switch. |
| Identity | Built a Windows Server domain with Active Directory Domain Services, DNS, organisational units and separate administrative and everyday accounts. | The workstation joined the domain. Later build records also show a Server Core member. |
| Endpoint visibility | Applied Group Policy for PowerShell module and script block logging. | The local event log captured events 4103 and 4104 for benign test activity. Central ingestion remains unverified. |
| Service recovery | Restored external resolution through the domain DNS service and checked internal lookups separately. | Both lookups succeeded. A subsequent Defender update error required its own investigation. |

## Engineering decisions

**Trace the path before relying on a rule.** Two guests on one subnet can exchange traffic directly. A rule on a routed interface may never see that exchange. For an isolation requirement, I would put the guests on separate routed segments or enforce the restriction on the endpoints, then test both allowed and denied paths.

**Read back the effective setting.** On the member server, the domain firewall was enabled but dropped-packet logging remained disabled after a refresh. The useful handover was the outstanding control, its observed state and the next diagnostic step. The cause was still open.

## Next improvements

1. Compare the source Group Policy setting with the effective domain profile and identify the winning policy.
2. Demonstrate a controlled drop and correlate it with a new local log entry before claiming coverage.
3. Validate each new network boundary before moving to the proposed multi-zone layout.
4. Pilot Wazuh with one benign event and trace it from the endpoint to the console before adding automated notifications.

This is a sanitised historical case study. The examples omit addresses, machine names, account details, raw logs and deployable configuration.
