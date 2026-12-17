# Three checks that changed the assessment

[Back to the architecture](../README.md)

## 1. Was the firewall blocking ping or had the client lost connectivity?

**June 2026 · FortiGate and Hyper-V**

The baseline showed replies at the client and translated traffic leaving the gateway. After a deny rule was placed above the general allow rule, an existing session initially continued. I separated that state from the behaviour of a fresh test.

| Observation | Interpretation |
| --- | --- |
| The fresh ping failed and the firewall trace recorded a forward-policy denial. | The gateway made a deny decision for the observed flow. |
| A name still resolved and the HTTPS request returned a response. | The evidence supports selective filtering. A failed ping alone would have left routing and DNS in doubt. |
| The rule label described one narrow case, while the configured match covered more destinations. | Review the match fields before describing the scope of a control. |

**Recommendation** — document a permitted comparison flow alongside each deny test. A single observed denial cannot establish the full reach of a rule.

## 2. Did the PowerShell audit settings produce usable records?

**November 2026 · Windows Server**

The first checks showed missing settings. After configuring the policies, the effective registry values were enabled. Harmless commands then produced separate records for script content and module activity.

| Action | Recorded evidence |
| --- | --- |
| Write a short test message | Script block event 4104 |
| Request a small subset of running processes | Module event 4103 with a bound parameter |

A local event was enough to demonstrate generation. Forwarding, retention and alerting each need separate evidence.

## 3. Did the firewall logging change take effect?

**November 2026 · Server Core**

The policy refresh completed successfully. A read-only check of the effective policy produced the same result on both sides of the refresh.

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Select-Object Name, Enabled, LogBlocked, LogAllowed
```

| Profile | Firewall enabled | Log blocked before | Log blocked after |
| --- | --- | --- | --- |
| Domain | True | False | False |
| Private | True | False | False |
| Public | True | False | False |

The domain profile was the control under review. There was no verified drop entry. The observations do not identify whether source configuration, scope or policy precedence caused the gap.

## Next validation

Compare the saved domain-profile setting with the member's resultant policy. If the intended policy applies, check the effective logging destination and permissions. In a controlled test window, match a deliberately denied lab flow to a fresh log entry by time and direction. Stop short of claiming remediation until both the setting and the record agree.
