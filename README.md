## Abdul Hameed Mohammad

Identity and access security engineer. About ten years designing, hardening and operating identity platforms: Microsoft Entra ID, Active Directory, Okta, GCP and AWS IAM, privileged access and identity governance. MS in Computer Science. CISSP, CCSP, ISC2 CC.

I also build infrastructure for software agents, and most of my current work sits where the two meet: how agents and workloads authenticate, what they are allowed to do, and how that is audited.

### Focus areas

- **Microsoft Entra ID**: Conditional Access, Identity Protection, continuous access evaluation, token protection, PIM, access reviews and access packages, B2B and cross-tenant sync, Entra Connect, Kerberos cloud trust.
- **Directory and privileged access**: AD tiering and hardening, ADFS, PKI, CyberArk and BeyondTrust PAM, SailPoint and MIM identity governance.
- **Cloud IAM**: Okta, GCP IAM, AWS IAM, workload identity federation.
- **Detection**: identity attack hunting in KQL and Sigma, SIEM engineering.
- **Automation**: Microsoft Graph in PowerShell and Python, policy as code.
- **Agent identity**: workload credentials without secrets, scoped tokens, guardrails and audit for model traffic.

### Where to start

| Repo | What it is |
| --- | --- |
| [entra-conditional-access-as-code](https://github.com/mohdabdulhameed542/entra-conditional-access-as-code) | Persona-based Conditional Access baseline in JSON, with a PowerShell module to export, diff, deploy report-only and detect drift. |
| [entra-identity-threat-hunting](https://github.com/mohdabdulhameed542/entra-identity-threat-hunting) | KQL and Sigma detections for token theft, device code phishing, AiTM, MFA fatigue, consent abuse and PIM misuse, mapped to ATT&CK, with sample events. |
| [EntraAudit](https://github.com/mohdabdulhameed542/EntraAudit) | Read-only Microsoft Entra ID audit module: 17 checks across accounts, apps, PIM, Conditional Access, devices and external collaboration, with HTML, CSV and JSON reports and a run-to-run delta. |
| [ai-agent-identity](https://github.com/mohdabdulhameed542/ai-agent-identity) | How agents and workloads should authenticate: workload identity federation, managed identities, OAuth for MCP, token scoping, and a threat model. |
| [llm-gateway](https://github.com/mohdabdulhameed542/llm-gateway) | Local OpenAI-compatible gateway that routes by task and budget, blocks secrets and PII before egress, and keeps an audit log. |
| [agent-harness](https://github.com/mohdabdulhameed542/agent-harness) | Lead/worker orchestration with parallel batches, a review gate, escalation, per-task budgets and redaction. |
| [session-redactor](https://github.com/mohdabdulhameed542/session-redactor) | Exports chat transcripts to Markdown with secret, token and email redaction. |
| [okta-security-baseline](https://github.com/mohdabdulhameed542/okta-security-baseline) | Terraform module for a hardened Okta org, plus System Log detections. |
| [gcp-iam-least-privilege](https://github.com/mohdabdulhameed542/gcp-iam-least-privilege) | Find and fix over-broad GCP IAM: basic roles, service account keys, Recommender output, workload identity federation. |
| [ad-security-baseline](https://github.com/mohdabdulhameed542/ad-security-baseline) | Read-only Active Directory audits: tiering, Kerberos, delegation, ACLs and GPO checks. |
| [evolution-of-identity](https://github.com/mohdabdulhameed542/evolution-of-identity) | A cited timeline from mainframe passwords to passkeys and agent identity. |

### Elsewhere

[LinkedIn](https://www.linkedin.com/in/abdulmhameed)
