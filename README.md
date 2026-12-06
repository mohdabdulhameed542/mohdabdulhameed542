## Abdul Hameed Mohammad

Identity and access security engineer. About ten years designing, hardening and operating identity platforms: Microsoft Entra ID, Active Directory, Okta, GCP and AWS IAM, privileged access and identity governance. MS in Computer Science. CISSP and CCSP.

I also build infrastructure for software agents, and most of my current work sits where the two meet: how agents and workloads authenticate, what they are allowed to do, and how that is audited.

### Focus areas

My day-to-day work is Microsoft Entra ID and on-premises Active Directory: Conditional Access, privileged access, hybrid sync and directory hardening. Alongside that I write identity detections in KQL and Sigma, and automate tenant and cloud IAM work with Microsoft Graph, Terraform, PowerShell and Python. The agent-related projects cover how software agents and workloads authenticate, what they may do, and how it is logged.

### Where to start

| Repo | What it does |
| --- | --- |
| [EntraAudit](https://github.com/mohdabdulhameed542/EntraAudit) | PowerShell module that reads a Microsoft Entra ID tenant through Graph and runs 17 checks, from stale accounts and guests to PIM roles and Conditional Access gaps. It writes HTML, CSV and JSON reports and compares each run with the previous one. |
| [entra-conditional-access-as-code](https://github.com/mohdabdulhameed542/entra-conditional-access-as-code) | Eleven persona-based Conditional Access policies stored as Graph JSON, with a PowerShell module that exports, compares, publishes in report-only mode and detects drift. |
| [entra-identity-threat-hunting](https://github.com/mohdabdulhameed542/entra-identity-threat-hunting) | Ten KQL hunts with matching Sigma rules for token replay, device code phishing, AiTM, MFA fatigue, risky consent, credential abuse, PRT abuse, cross-tenant sync, PIM misuse and Graph reconnaissance. Each ships with synthetic events and ATT&CK mapping. |
| [ai-agent-identity](https://github.com/mohdabdulhameed542/ai-agent-identity) | Python samples and guides for authenticating LLM agents without long-lived credentials: audience-bound tokens, an MCP resource server that validates them, tool-level scoping and a threat model. |
| [okta-security-baseline](https://github.com/mohdabdulhameed542/okta-security-baseline) | Terraform module that configures a hardened Okta org, plus nine System Log detections and a Python query tool. |

### More

| Repo | What it does |
| --- | --- |
| [gcp-iam-least-privilege](https://github.com/mohdabdulhameed542/gcp-iam-least-privilege) | CLI that reports basic roles, service account keys and IAM Recommender output in a GCP project, with Terraform roots for narrower grants, GitHub workload identity federation and key restrictions. |
| [ad-security-baseline](https://github.com/mohdabdulhameed542/ad-security-baseline) | PowerShell audit that reads Active Directory and Group Policy without changing them and writes per-check CSVs, an HTML summary and a JSON record. |
| [evolution-of-identity](https://github.com/mohdabdulhameed542/evolution-of-identity) | Dated timeline of identity and authentication technology from 1988 X.509 to OAuth 2.1 drafts, with every entry linked to its primary source, plus one page per era. |
| [llm-gateway](https://github.com/mohdabdulhameed542/llm-gateway) | Local gateway exposing a text-only subset of the OpenAI Chat Completions API. It checks outbound text for secrets and PII, routes by task and budget, and logs usage. |
| [agent-harness](https://github.com/mohdabdulhameed542/agent-harness) | Python library that runs model tasks in bounded batches, reviews each result, retries with feedback and tracks per-task budgets in a text-free ledger. |
| [session-redactor](https://github.com/mohdabdulhameed542/session-redactor) | Command-line tool that exports chat transcripts to Markdown and replaces recognized credentials and email addresses with typed placeholders. |

### Elsewhere

[LinkedIn](https://www.linkedin.com/in/abdulmhameed)
