## Abdul Hameed Mohammad

Identity and access security engineer. About ten years designing, hardening and operating identity platforms: Microsoft Entra ID, Active Directory, Okta, GCP and AWS IAM, privileged access and identity governance. MS in Computer Science. CISSP and CCSP.

### Focus areas

Day to day that means Conditional Access, privileged access, hybrid sync and directory hardening, identity detections in KQL and Sigma, and automation with Microsoft Graph, Terraform, PowerShell and Python. Lately I also build infrastructure for software agents, and the newer repos below ask how an agent or workload proves who it is and what it may touch.

### Where to start

| Repo | What it does |
| --- | --- |
| [EntraAudit](https://github.com/mohdabdulhameed542/EntraAudit) | Read-only PowerShell module that runs 17 checks against an Entra tenant through Microsoft Graph, from stale accounts and guests to PIM roles and Conditional Access gaps. It writes HTML, CSV and JSON reports and can compare a run with an earlier one ([sample report](https://github.com/mohdabdulhameed542/EntraAudit/blob/main/sample/report-example.html)). |
| [entra-conditional-access-as-code](https://github.com/mohdabdulhameed542/entra-conditional-access-as-code) | Eleven persona-based Conditional Access policies stored as Graph JSON, with a PowerShell module that exports, compares, publishes in report-only mode and detects drift. Moving an enforced policy to report-only or disabled needs explicit approval with `-AllowDowngrade` ([CA001 policy](https://github.com/mohdabdulhameed542/entra-conditional-access-as-code/blob/main/policies/CA001-Admins-RequirePhishingResistantMFA.json)). |
| [entra-identity-threat-hunting](https://github.com/mohdabdulhameed542/entra-identity-threat-hunting) | Ten Entra KQL hunts, including token replay, device code phishing and PIM misuse. Each has a single-event Sigma rule, synthetic events and ATT&CK mapping ([token replay hunt](https://github.com/mohdabdulhameed542/entra-identity-threat-hunting/blob/main/detections/ID001-token-replay/query.kql)). |
| [ai-agent-identity](https://github.com/mohdabdulhameed542/ai-agent-identity) | Python samples and guides for authenticating LLM agents without long-lived credentials: audience-bound tokens, an MCP resource server that validates them, tool-level scoping and a threat model ([token validator](https://github.com/mohdabdulhameed542/ai-agent-identity/blob/main/src/agentid/tokens.py)). |
| [okta-security-baseline](https://github.com/mohdabdulhameed542/okta-security-baseline) | Okta security baseline as a Terraform module, plus nine System Log detections and a Python query tool ([module example](https://github.com/mohdabdulhameed542/okta-security-baseline/blob/main/examples/basic/main.tf)). |

### More

| Repo | What it does |
| --- | --- |
| [gcp-iam-least-privilege](https://github.com/mohdabdulhameed542/gcp-iam-least-privilege) | Reports basic roles, service account keys and IAM Recommender output in a GCP project, with Terraform roots for narrower grants, GitHub workload identity federation and key restrictions. |
| [ad-security-baseline](https://github.com/mohdabdulhameed542/ad-security-baseline) | PowerShell audit that reads Active Directory and Group Policy without changing them. It covers privileged group membership, Kerberos weaknesses such as AS-REP roastable and DES-only accounts, delegation, dangerous ACLs, LAPS coverage and GPO settings, and writes per-check CSVs, an HTML summary and a JSON record. |
| [evolution-of-identity](https://github.com/mohdabdulhameed542/evolution-of-identity) | Dated timeline of identity and authentication technology from the 1988 Kerberos dialogue and X.509 to OAuth 2.1 drafts, with every entry linked to its primary source, plus one page per era. |
| [llm-gateway](https://github.com/mohdabdulhameed542/llm-gateway) | Local gateway exposing a text-only subset of the OpenAI Chat Completions API. It checks outbound text for secrets and PII, routes by task and budget, and logs usage. |
| [agent-harness](https://github.com/mohdabdulhameed542/agent-harness) | Python batch runner for model tasks. A reviewer model or rule checks each result, rejected work is retried with the feedback, and each call is checked against the task's remaining token and cost budget. |
| [session-redactor](https://github.com/mohdabdulhameed542/session-redactor) | Exports chat transcripts to Markdown and replaces recognized credentials and email addresses with typed placeholders. |

### Elsewhere

[LinkedIn](https://www.linkedin.com/in/abdulmhameed)
