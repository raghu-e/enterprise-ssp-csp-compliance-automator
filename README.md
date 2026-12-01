## Architecture & Compliance Lifecycle Visualizations

### 1. End-to-End Automated SSP & CSP Compliance Workflow
```mermaid
flowchart TD
    A["Cloud Service Provider / App Onboarding"] --> B["1. FIPS 199 Categorization & System Boundary"]
        B --> C["2. CSP Control Inheritance Mapping<br/>Inherited vs. Shared vs. Application-Owned"]
            C --> D["3. Automated Matrix Validation<br/>ExcelScript / Schema & Completeness Checks"]
                D --> E{"AI Control Gap Analyzer<br/>Copilot Studio + Power Automate"}
                    E -->|"Implemented & Verified"| F["Draft Standardized SSP Control Narrative"]
                        E -->|"Partial / Gap Identified"| G["Generate POA&M Remediation Item"]
                            F --> H["Security & Compliance Lead Review"]
                                G --> H
                                    H --> I["Continuous Monitoring - ConMon<br/>Vulnerability Scans + Splunk Audit Logs"]
                                        I -->|"Configuration Drift"| E
                         System Authorization Boundary & Data Flow:
                         flowchart LR
                             subgraph External["Outside Authorization Boundary"]
                                     Auditor["Security Analyst / Auditor"]
                                             Cloud["Cloud Service Provider - CSP<br/>Inherited Infrastructure Controls"]
                                                 end

                                                     subgraph Boundary["Authorization Boundary - TLS 1.3 & RBAC Protected"]
                                                             Assistant["Conversational Compliance Assistant<br/>Copilot Studio"]
                                                                     Orchestrator["Workflow & Validation Engine<br/>Power Automate & ExcelScript"]
                                                                             Repo[("Versioned Control & Evidence Store")]
                                                                                 end

                                                                                     Auditor -->|"MFA + Role-Based Access"| Assistant
                                                                                         Assistant -->|"Structured Control Query"| Orchestrator
                                                                                             Orchestrator <-->|"Validate & Audit"| Repo
                                                                                                 Cloud -.->|"Control Inheritance Baseline"| Repo
                                                                           Customer Responsibility Matrix (Control Inheritance Split)
                                                                           flowchart LR
                                                                               Controls["NIST SP 800-53 Control Baseline"] --> Inherited["Inherited Controls<br/>Physical Security, Hypervisor, Network Fabric<br/>Managed by CSP"]
                                                                                   Controls --> Shared["Shared / Hybrid Controls<br/>Identity & Access, Patch Management, Encryption<br/>CSP + Application Team"]
                                                                                       Controls --> Customer["Application-Owned Controls<br/>RBAC, App Audit Logging, Secure SDLC<br/>Managed by Engineering Team"]
                                                  POA&M & Continuous Monitoring (ConMon) Lifecycle
                                                                           flowchart TD
                                                                               Scan["Automated ConMon Inputs<br/>Coverity / Seeker / Splunk / OpenShift Scans"] --> Detect{"Control Drift or<br/>Vulnerability Found?"}
                                                                                   Detect -->|"No"| Compliant["Maintain ATO / Compliance Status"]
                                                                                       Detect -->|"Yes"| LogPOAM["Auto-Log POA&M Item<br/>Severity, Owner & Target SLA"]
                                                                                           LogPOAM --> Remediate["Engineering Remediation & CR/ECR Deployment"]
                                                                                               Remediate --> Verify["Evidence Verification & Closure"]
                                                                                                   Verify --> Compliant
                                                                                                                                                    