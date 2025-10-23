# SC-100: Microsoft Cybersecurity Architect - Complete Study Notes
## Exam Prep Bootcamp Guide (Updated October 2025)

---

## 📋 Table of Contents
1. [Exam Overview](#exam-overview)
2. [Domain 1: Zero Trust Strategy & Architecture (30-35%)](#domain-1)
3. [Domain 2: GRC & Security Operations (10-15%)](#domain-2)
4. [Domain 3: Infrastructure Security (10-15%)](#domain-3)
5. [Domain 4: Data & Applications (15-20%)](#domain-4)
6. [Domain 5: Security Best Practices (20-25%)](#domain-5)
7. [Key Tools & Commands](#key-tools)
8. [Acronyms Master List](#acronyms)
9. [Final Exam Tips](#final-tips)

---

## Exam Overview

### Who Should Take This Exam?
- **Target Role**: Cybersecurity Architect Expert
- **Prerequisites**: One of SC-200, SC-300, AZ-500, or MS-500 (strongly recommended)
- **Exam Format**: 40-60 questions, 100 minutes
- **Passing Score**: 700/1000
- **Cost**: $165 USD

### What You Must Know
The SC-100 validates your ability to:
- Design Zero Trust security architectures
- Translate business goals → security requirements → technical capabilities
- Evaluate GRC (Governance, Risk, Compliance) strategies
- Design security for hybrid/multi-cloud environments
- Recommend security best practices using MCRA

---

<a name="domain-1"></a>
## 🎯 DOMAIN 1: Zero Trust Strategy & Architecture (30-35%)

### Chapter 1: Overall Security Strategy and Architecture

#### **Core Concept: Defense-in-Depth Security**

Defense-in-depth provides layered security controls across 7 critical layers:

```
┌─────────────────────────────────┐
│         DATA (Center)           │ ← Encryption, DLP, Classification
├─────────────────────────────────┤
│        APPLICATIONS             │ ← WAF, API Security, Secure SDLC
├─────────────────────────────────┤
│          COMPUTE                │ ← VM hardening, Patching, ADE
├─────────────────────────────────┤
│       NETWORK SECURITY          │ ← NSG, ASG, Segmentation
├─────────────────────────────────┤
│      PERIMETER SECURITY         │ ← Azure Firewall, DDoS, WAF
├─────────────────────────────────┤
│      IDENTITY & ACCESS          │ ← MFA, CA, PIM, Zero Trust
├─────────────────────────────────┤
│         PHYSICAL                │ ← Data centers (Microsoft's responsibility)
└─────────────────────────────────┘
```

**Key Point**: In cloud environments, **Identity becomes the new perimeter** because Microsoft handles physical security.

---

#### **Microsoft Cybersecurity Reference Architecture (MCRA)**

The MCRA is your blueprint for designing enterprise cybersecurity solutions.

**🔗 Official MCRA Link**: `https://aka.ms/MCRA`

**MCRA Components**:
1. **Capabilities**: Microsoft security products (Defender, Sentinel, Purview)
2. **People**: Roles, responsibilities, security culture
3. **Zero Trust User Access**: Continuous verification
4. **Attack Chain Coverage**: Prevention across all cyber kill chain stages
5. **Security Operations**: SIEM/SOAR integration (Sentinel)
6. **Operational Technology**: IoT/OT security
7. **Azure Native Controls**: Built-in security features
8. **Multi-cloud & Cross-platform**: AWS, GCP, on-premises support
9. **SASE (Secure Access Service Edge)**: Converged network and security

**How to Use MCRA**:
- ✅ Starting point for initial designs
- ✅ Gap analysis against current architecture
- ✅ Learning Microsoft security capabilities
- ✅ Understanding integration points

---

#### **Shared Responsibility Model**

Different cloud service models change security responsibilities:

| **Layer** | **On-Prem** | **IaaS** | **PaaS** | **SaaS** |
|-----------|-------------|----------|----------|----------|
| Data | Customer | Customer | Customer | Customer |
| Applications | Customer | Customer | Shared | Microsoft |
| Runtime | Customer | Customer | Microsoft | Microsoft |
| OS | Customer | Customer | Microsoft | Microsoft |
| Network | Customer | Shared | Microsoft | Microsoft |
| Physical | Customer | Microsoft | Microsoft | Microsoft |

**Critical Exam Point**: 
- Customer ALWAYS responsible for: **Data, Endpoints, Accounts, Identity**
- Microsoft ALWAYS responsible for: **Physical datacenter, Physical network, Physical hosts**

---

#### **Zero Trust Principles**

**Core Mantra**: "Never trust, always verify"

**Three Pillars**:
1. **Verify explicitly**: Always authenticate and authorize based on all available data points
2. **Use least privilege access**: Limit user access with Just-In-Time (JIT) and Just-Enough-Access (JEA)
3. **Assume breach**: Minimize blast radius and segment access

**Zero Trust Architecture Components**:

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Identity   │────▶│    Device    │────▶│  Application │
└──────────────┘     └──────────────┘     └──────────────┘
       │                    │                     │
       ▼                    ▼                     ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Network    │────▶│ Infrastructure│────▶│     Data     │
└──────────────┘     └──────────────┘     └──────────────┘
```

**Microsoft Zero Trust Rapid Modernization Plan (RaMP)**:
- **Phase 1**: Secure identities (MFA, Conditional Access, PIM)
- **Phase 2**: Manage endpoints (Intune, Defender for Endpoint)
- **Phase 3**: Network security (Zero Trust network access)
- **Phase 4**: Data protection (Information Protection, DLP)
- **Phase 5**: Applications (App governance, secure APIs)

---

#### **Translating Business Goals → Security Requirements**

**Risk Analysis Formula**:
```
Risk (R) = Asset (A) + Vulnerability (V) + Threat (T)
```

**Financial Risk Calculations**:
- **EF (Exposure Factor)**: % loss of asset value
- **SLE (Single Loss Expectancy)** = Asset Value × EF
- **ARO (Annualized Rate of Occurrence)**: Expected # of incidents/year
- **ALE (Annualized Loss Expectancy)** = SLE × ARO

**Example**:
- Database asset value: $1,000,000
- Exposure factor (ransomware): 60%
- SLE = $1,000,000 × 0.60 = $600,000
- ARO = 0.5 (once every 2 years)
- ALE = $600,000 × 0.5 = $300,000/year

**Decision**: If security control costs < $300,000/year, implement it!

---

#### **Security Requirements → Technical Capabilities Mapping**

| **Defense Layer** | **Requirement** | **Azure Solution** |
|-------------------|-----------------|-------------------|
| **Physical** | Datacenter security | Microsoft responsibility |
| **Identity** | MFA, SSO, privileged access | Azure AD, CA policies, PIM |
| **Perimeter** | DDoS, firewall, WAF | Azure DDoS, Azure Firewall, App Gateway WAF |
| **Network** | Segmentation, traffic filtering | NSG, ASG, VNETs, service endpoints |
| **Compute** | Hardening, patching, encryption | Azure Disk Encryption, Update Management, Bastion |
| **Application** | Secure coding, API security | Azure Key Vault, API Management, App Service Auth |
| **Data** | Encryption, DLP, classification | Azure Storage encryption, Purview, AIP |

---

#### **Hybrid & Multi-Cloud Integration**

**Hybrid Architecture Tools**:
- **Azure Arc**: Extends Azure management to on-premises/multi-cloud
- **Azure AD Connect**: Syncs on-prem AD with Azure AD
- **Azure VPN Gateway**: Site-to-site connectivity
- **ExpressRoute**: Private, dedicated connection to Azure

**Multi-Cloud Security**:
- **Microsoft Defender for Cloud**: Unified security management (Azure, AWS, GCP)
- **Microsoft Sentinel**: Multi-cloud SIEM/SOAR
- **Azure Arc-enabled Kubernetes**: Manage K8s clusters anywhere

---

#### **Traffic Filtering & Segmentation Strategy**

**Network Segmentation Best Practices**:

1. **Microsegmentation**: Isolate workloads with NSGs at subnet/NIC level
2. **Hub-Spoke Topology**: Centralized security controls in hub VNet

```
     ┌─────────────┐
     │  Hub VNet   │
     │  (Firewall) │
     └─────┬───────┘
          │
    ┌─────┼─────┐
    │     │     │
┌───▼─┐ ┌─▼──┐ ┌▼───┐
│Spoke│ │Spoke│ │Spoke│
│ VNet│ │ VNet│ │ VNet│
└─────┘ └────┘ └────┘
```

3. **Application Security Groups (ASGs)**: Group VMs by function
4. **Service Endpoints**: Keep traffic on Azure backbone
5. **Private Link**: Private connectivity to PaaS services

**Traffic Filtering Tools**:
- **Network Security Groups (NSGs)**: L3/L4 filtering (IP, port)
- **Azure Firewall**: Stateful firewall with FQDN filtering, threat intelligence
- **Azure Firewall Premium**: IDPS, TLS inspection, URL filtering
- **Web Application Firewall (WAF)**: L7 protection (OWASP Top 10)

---

### 🎓 Exam Tips - Domain 1

1. **Know the defense-in-depth layers by heart** - You'll get scenario questions asking which layer addresses a specific threat
2. **Understand shared responsibility** - Memorize who's responsible for what in IaaS/PaaS/SaaS
3. **MCRA is testable** - Expect questions on using MCRA for architecture design
4. **Zero Trust is critical** - Understand verify explicitly, least privilege, assume breach
5. **Hybrid scenarios are common** - Know Azure Arc, Azure AD Connect, ExpressRoute
6. **NSG vs. Azure Firewall** - NSGs are basic L3/L4; Firewall is advanced with FQDN filtering
7. **Always choose native Azure solutions** when available in exam scenarios
8. **Risk calculations** - Understand ALE formula for business justification
9. **Traffic flows** - Draw hub-spoke diagrams to visualize segmentation
10. **Integration points** - Know how on-prem, Azure, AWS, GCP connect securely

---

<a name="domain-2"></a>
## 🎯 DOMAIN 2: Security Operations Strategy (10-15%)

### Chapter 2: Security Operations (SecOps)

#### **Security Operations Foundation**

**SOC Operating Model**:

```
┌─────────────────────────────────────────┐
│         PREPARE & PREVENT               │
│  (Threat Intelligence, Vulnerability Mgmt)│
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│           DETECT & RESPOND              │
│    (SIEM, SOAR, Incident Management)    │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│        RECOVER & IMPROVE                │
│   (Forensics, Lessons Learned, Tuning)  │
└─────────────────────────────────────────┘
```

**Security Operations Teams**:
- **Red Team**: Offensive security, penetration testing, simulated attacks
- **Blue Team**: Defensive security, monitoring, incident response
- **Purple Team**: Collaboration between red/blue, threat modeling
- **Yellow Team**: Builders/developers integrating security into development
- **White Hat**: Ethical hackers (authorized testing)
- **Black Hat**: Malicious actors

---

#### **Cyber Attack Kill Chain**

**MITRE ATT&CK Framework Stages**:

1. **Reconnaissance**: Gathering info about targets (OSINT, port scanning)
2. **Initial Access**: Gaining foothold (phishing, exploits, brute force)
3. **Execution**: Running malicious code on victim system
4. **Persistence**: Maintaining access (backdoors, scheduled tasks)
5. **Privilege Escalation**: Elevating permissions to admin/system
6. **Defense Evasion**: Avoiding detection (obfuscation, disabling AV)
7. **Credential Access**: Stealing credentials (password dump, keylogging)
8. **Discovery**: Learning about environment (network mapping, AD enumeration)
9. **Lateral Movement**: Moving across network to other systems
10. **Collection**: Gathering target data
11. **Exfiltration**: Stealing data out of network
12. **Impact**: Destructive actions (ransomware, data destruction, DoS)

**Defense Mapping**:
- **Reconnaissance** → Threat intelligence, monitor external exposure
- **Initial Access** → MFA, email security, patching
- **Execution** → EDR, application control
- **Persistence** → Privileged Access Management (PAM)
- **Lateral Movement** → Network segmentation, least privilege

---

#### **Logging & Auditing Strategy**

**Azure Logging Services**:

| **Log Type** | **Service** | **Use Case** |
|--------------|-------------|--------------|
| Activity Logs | Azure Monitor | Track control plane operations (who created what) |
| Resource Logs | Azure Monitor | Service-specific logs (NSG flows, Key Vault access) |
| Azure AD Logs | Azure AD | Sign-ins, audit logs, risky users, provisioning |
| Security Logs | Defender for Cloud | Security alerts, recommendations, compliance |
| Application Logs | Application Insights | Custom app telemetry, performance, exceptions |

**Log Retention**:
- Azure Monitor: 90 days default (can send to Log Analytics for longer)
- Log Analytics Workspace: Up to 730 days
- Storage Account: Unlimited (archive)

**Key Logs to Enable**:
1. **Azure AD Sign-in Logs** - Track authentication attempts
2. **Azure AD Audit Logs** - Track changes to directory
3. **NSG Flow Logs** - Network traffic analysis
4. **Azure Firewall Logs** - Threat intelligence hits
5. **Key Vault Logs** - Secret/key access
6. **Storage Account Logs** - Blob/file access
7. **SQL Database Auditing** - Database queries and access

---

#### **SIEM & SOAR Strategy**

**Microsoft Sentinel (SIEM/SOAR)**:

**Architecture**:
```
┌────────────┐  ┌────────────┐  ┌────────────┐
│ Data       │  │ Analytics  │  │ Incidents  │
│ Connectors │─▶│  Rules     │─▶│ Response   │
└────────────┘  └────────────┘  └────────────┘
     │               │               │
     ▼               ▼               ▼
┌────────────┐  ┌────────────┐  ┌────────────┐
│ Log        │  │ Workbooks  │  │ Playbooks  │
│ Analytics  │  │ Dashboards │  │ (Logic Apps)│
└────────────┘  └────────────┘  └────────────┘
```

**Sentinel Components**:

1. **Data Connectors**: Ingest logs from 100+ sources
   - Azure services (Activity Logs, AD, Defender)
   - Microsoft 365 (Defender for Office 365, Cloud App Security)
   - Third-party (AWS, Palo Alto, Cisco, Fortinet)
   - CEF/Syslog connectors

2. **Analytics Rules**: Detect threats
   - **Scheduled**: Run KQL queries on schedule
   - **Microsoft Security**: Ingest alerts from Defender products
   - **Fusion**: ML-based correlation (multi-stage attacks)
   - **Anomaly**: Behavior-based detection

3. **Incidents**: Grouped alerts requiring investigation
   - Severity: Informational, Low, Medium, High
   - Status: New, Active, Closed
   - Owner assignment, comments, tasks

4. **Playbooks (Automation)**: Automated response using Logic Apps
   - Block IP in firewall
   - Isolate device in Defender for Endpoint
   - Send notification to Teams/Email
   - Create ServiceNow ticket

5. **Workbooks**: Interactive dashboards (based on Azure Monitor Workbooks)

6. **Hunting**: Proactive threat hunting with KQL queries
   - Bookmarks for interesting findings
   - Investigation graph to visualize relationships

**Sample KQL Queries**:

```kql
// Failed sign-ins from unfamiliar locations
SigninLogs
| where ResultType != 0
| where Location !in ("United States", "Canada")
| project TimeGenerated, UserPrincipalName, IPAddress, Location, ResultDescription
| order by TimeGenerated desc

// Brute force attack detection
SigninLogs
| where ResultType != 0
| summarize FailedAttempts = count() by UserPrincipalName, IPAddress, bin(TimeGenerated, 1h)
| where FailedAttempts > 10
| project TimeGenerated, UserPrincipalName, IPAddress, FailedAttempts

// Unusual data exfiltration
StorageBlobLogs
| where OperationName == "GetBlob"
| summarize DataTransferred = sum(ResponseBodySize) by CallerIpAddress, bin(TimeGenerated, 1h)
| where DataTransferred > 1000000000  // >1GB
| order by DataTransferred desc

// Privileged role assignments
AuditLogs
| where OperationName == "Add member to role"
| where TargetResources[0].modifiedProperties[0].displayName == "Role.DisplayName"
| extend RoleName = tostring(TargetResources[0].modifiedProperties[0].newValue)
| where RoleName contains "Admin"
| project TimeGenerated, Identity, RoleName, TargetResources
```

---

#### **Security Workflows**

**Incident Management Lifecycle**:

```
1. PREPARATION
   └─▶ Define runbooks, train team, establish communication

2. IDENTIFICATION
   └─▶ Alert triggered → Incident created → Triage

3. CONTAINMENT
   └─▶ Short-term: Isolate affected systems
   └─▶ Long-term: Apply patches, harden configuration

4. ERADICATION
   └─▶ Remove malware, delete backdoors, reset credentials

5. RECOVERY
   └─▶ Restore systems, monitor for re-infection

6. LESSONS LEARNED
   └─▶ Post-incident review, update runbooks, improve detection
```

**Severity Classification**:
- **Critical (Sev 0)**: Active breach, data exfiltration, ransomware
- **High (Sev 1)**: High-confidence alert, potential compromise
- **Medium (Sev 2)**: Suspicious activity requiring investigation
- **Low (Sev 3)**: Policy violation, informational
- **Informational**: Awareness only, no action required

---

#### **Threat Intelligence Sharing**

**Microsoft Threat Intelligence Sources**:
- **Microsoft Defender Threat Intelligence**: 8 trillion daily signals
- **Azure Sentinel Threat Intelligence**: STIX/TAXII feeds
- **Microsoft Security Blog**: Public disclosures
- **MSRC (Microsoft Security Response Center)**: CVE notifications

**Threat Intelligence Platforms (TIP)**:
- **MISP (Malware Information Sharing Platform)**: Open-source TIP
- **STIX/TAXII**: Standardized threat intel exchange formats
- **Defender Threat Intelligence**: Premium threat data from Microsoft

**Integrating Threat Intel**:
1. Ingest IOCs (Indicators of Compromise) into Sentinel
2. Correlate IOCs with log data (IP, domain, file hash matches)
3. Automated blocking in firewall/EDR using playbooks
4. Share IOCs with partners via TAXII feeds

---

#### **Hybrid & Multi-Cloud SecOps**

**Challenges**:
- Disparate logging systems
- Different security tools per cloud
- Complex IAM across platforms
- Visibility gaps

**Solutions**:
- **Azure Arc**: Extend Sentinel/Defender to on-premises and multi-cloud
- **Defender for Cloud**: Unified posture management (Azure, AWS, GCP)
- **Sentinel Data Connectors**: Ingest logs from AWS CloudTrail, GCP Audit Logs
- **Azure Lighthouse**: Manage multi-tenant environments

**Reference Architecture**:
```
┌─────────────────────────────────────────┐
│       Microsoft Sentinel (SIEM)         │
│                                         │
│   ┌───────────────────────────────┐   │
│   │  Log Analytics Workspace      │   │
│   └───────────────────────────────┘   │
└─────────────────┬───────────────────────┘
                  │
     ┌────────────┼────────────┐
     │            │            │
┌────▼─────┐ ┌───▼────┐ ┌────▼─────┐
│  Azure   │ │  AWS   │ │   GCP    │
│  Logs    │ │  Logs  │ │   Logs   │
└──────────┘ └────────┘ └──────────┘
     │            │            │
┌────▼─────┐ ┌───▼────┐ ┌────▼─────┐
│ Defender │ │ Guard  │ │ Security │
│for Cloud │ │  Duty  │ │ Command  │
└──────────┘ └────────┘ └──────────┘
```

---

### 🎓 Exam Tips - Domain 2

1. **Know MITRE ATT&CK stages** - Expect mapping threats to kill chain phases
2. **Sentinel architecture** - Understand data connectors, analytics, playbooks
3. **KQL is key** - Practice writing basic queries for sign-ins, storage, network logs
4. **SIEM vs. SOAR** - SIEM = detection/visibility; SOAR = automation/orchestration
5. **Incident severity** - Memorize classification criteria (Critical to Informational)
6. **Threat intelligence** - Know how IOCs are ingested and used for correlation
7. **Playbooks use Logic Apps** - Understand trigger → action workflow
8. **Multi-cloud logging** - Know how to ingest AWS CloudTrail, GCP logs into Sentinel
9. **Retention periods** - 90 days Activity Logs, up to 730 days Log Analytics
10. **Always prefer automation** - Exam favors automated response via playbooks

---

<a name="domain-3"></a>
## 🎯 DOMAIN 3: Identity Security Strategy (Part of Domain 1, 30-35%)

### Chapter 3: Identity Security

#### **Zero Trust for Identity**

**Identity Protection Layers**:

```
┌─────────────────────────────────────────┐
│  Azure AD Identity Protection           │
│  (Risk-based Conditional Access)        │
├─────────────────────────────────────────┤
│  Conditional Access Policies             │
│  (Signal → Decision → Enforcement)       │
├─────────────────────────────────────────┤
│  Multi-Factor Authentication (MFA)       │
│  (Something you know + have + are)       │
├─────────────────────────────────────────┤
│  Azure AD Authentication                 │
│  (Password Hash Sync, PTA, Federation)   │
├─────────────────────────────────────────┤
│  Identity Store                          │
│  (Azure AD, B2B, B2C, Hybrid AD)        │
└─────────────────────────────────────────┘
```

---

#### **Identity Store Recommendations**

**Azure AD Tenants**:
- **Single Tenant**: Most common, one directory per organization
- **Multi-Tenant**: Multiple Azure AD tenants (M&A, subsidiaries)
- **B2B (Business-to-Business)**: External users as guests in your tenant
- **B2C (Business-to-Consumer)**: Customer-facing apps with social/local accounts

**When to Use What**:

| **Scenario** | **Solution** |
|-------------|-------------|
| Employees accessing company apps | Azure AD (single tenant) |
| Partners accessing SharePoint | Azure AD B2B |
| Customers using public website | Azure AD B2C |
| Multiple subsidiaries | Multi-tenant or B2B |
| On-premises AD + Cloud | Hybrid identity (Azure AD Connect) |

**Azure AD B2B**:
- External users added as "guests" (#EXT#)
- Authenticate via home tenant
- Access via invitation or self-service sign-up
- Governed by Azure AD access reviews

**Azure AD B2C**:
- Separate tenant (*.b2clogin.com)
- Social identity providers (Google, Facebook, Apple)
- Local accounts (username/password)
- Custom branding, user flows
- Up to 50,000 users/month free

---

#### **Hybrid Identity Architecture**

**Azure AD Connect** synchronizes on-premises AD to Azure AD:

**Sync Methods**:

1. **Password Hash Synchronization (PHS)** - ✅ Recommended
   - Hash of password hash synced to Azure AD
   - Authentication happens in cloud
   - No on-prem dependency for sign-in
   - Supports leaked credential detection

```
┌─────────────┐           ┌─────────────┐
│  On-Prem AD │──Hash────▶│  Azure AD   │
└─────────────┘           └─────────────┘
                          Authentication
                          happens here
```

2. **Pass-Through Authentication (PTA)**
   - Password not synced, only validated on-prem
   - Agent on-premises validates credentials
   - Preserves on-prem password policies
   - Risk: On-prem dependency

```
┌─────────────┐◀──Validate──┌─────────────┐
│  On-Prem AD │             │  Azure AD   │
└─────────────┘             └─────────────┘
Authentication                 Request
happens here                 starts here
```

3. **Federation (AD FS)**
   - SAML-based federation
   - Most complex, requires AD FS infrastructure
   - Use only if required for compliance/legacy

```
┌─────────────┐  ┌────────┐  ┌─────────────┐
│  On-Prem AD │←─│  AD FS │←─│  Azure AD   │
└─────────────┘  └────────┘  └─────────────┘
                  Token issued
```

**Exam Guidance**: Always prefer **PHS** unless scenario explicitly requires on-prem validation (PTA) or federation (AD FS).

---

#### **Authentication & Authorization**

**Authentication Methods** (Ordered by security strength):

1. **Windows Hello for Business** - Biometric/PIN (strongest)
2. **FIDO2 Security Keys** - Passwordless hardware token
3. **Microsoft Authenticator (Passwordless)** - Push notification
4. **Certificate-Based Auth** - Smart card/device certificate
5. **Microsoft Authenticator (MFA)** - Push/code MFA
6. **SMS/Voice** - Least secure, avoid if possible
7. **Password** - Weakest (always combine with MFA)

**Multi-Factor Authentication (MFA)**:
- Something you **know** (password)
- Something you **have** (phone, token)
- Something you **are** (biometric)

**MFA Methods in Azure AD**:
- Microsoft Authenticator app
- FIDO2 security key
- Windows Hello for Business
- SMS text message
- Voice call
- OATH hardware/software tokens

---

#### **Conditional Access (CA) Policies**

**CA Framework**: **Signal → Decision → Enforcement**

```
┌──────────────────────────────────────────┐
│           SIGNALS (Conditions)           │
│  • User/Group                            │
│  • Device (compliant, hybrid joined)     │
│  • Location (IP/country)                 │
│  • Sign-in risk (Identity Protection)    │
│  • Application                           │
│  • User risk                             │
└──────────────┬───────────────────────────┘
               │
┌──────────────▼───────────────────────────┐
│         DECISION (Access Control)        │
│  • Block access                          │
│  • Grant access                          │
│  • Grant with conditions (MFA, compliant device, etc.)
└──────────────┬───────────────────────────┘
               │
┌──────────────▼───────────────────────────┐
│       ENFORCEMENT (Session Controls)     │
│  • Sign-in frequency                     │
│  • Persistent browser session            │
│  • App enforced restrictions             │
│  • Continuous Access Evaluation (CAE)    │
└──────────────────────────────────────────┘
```

**Common CA Policy Examples**:

1. **Require MFA for Admins**:
   - Users: Global Admin, Security Admin, etc.
   - Apps: All cloud apps
   - Grant: Require MFA

2. **Block Legacy Authentication**:
   - Users: All users
   - Apps: All cloud apps
   - Conditions: Client apps = Legacy auth protocols
   - Block access

3. **Require Compliant Device for Office 365**:
   - Users: All users
   - Apps: Office 365
   - Grant: Require device to be marked as compliant

4. **Block High-Risk Sign-ins**:
   - Users: All users
   - Conditions: Sign-in risk = High
   - Block access or require password change + MFA

**CA Policy Modes**:
- **Report-only**: Logs what would happen (testing)
- **On**: Enforces policy
- **Off**: Disabled

**Exam Tip**: Questions often ask which CA policy to implement for specific scenarios. Remember:
- **Admins** → Always require MFA
- **High risk** → Block or require password change
- **Legacy auth** → Block
- **Unmanaged devices** → Block or limit access

---

#### **Role-Based Access Control (RBAC)**

**Azure RBAC** vs. **Azure AD Roles**:

| **Azure RBAC** | **Azure AD Roles** |
|----------------|-------------------|
| Manages access to **Azure resources** | Manages access to **Azure AD and M365** |
| Scope: Management group, subscription, resource group, resource | Scope: Tenant-wide or administrative unit |
| Examples: Owner, Contributor, Reader | Examples: Global Admin, User Admin |
| Assigned in Azure Portal (IAM) | Assigned in Azure AD Portal |

**Azure AD Built-in Roles** (Know these):
- **Global Administrator**: Full control over Azure AD and Microsoft 365
- **Security Administrator**: Manage security features, read reports
- **Security Reader**: Read-only access to security info
- **User Administrator**: Manage users and groups
- **Conditional Access Administrator**: Manage CA policies
- **Helpdesk Administrator**: Reset passwords for non-admins
- **Application Administrator**: Manage all apps
- **Cloud Application Administrator**: Manage apps (except App Proxy)

**Least Privilege Principle**: Assign minimum permissions needed for job function.

---

#### **Privileged Identity Management (PIM)**

**PIM Features**:
- **Just-In-Time (JIT)**: Temporary elevation to privileged roles
- **Time-bound**: Roles expire automatically
- **Approval workflow**: Require approval for activation
- **MFA on activation**: Additional verification
- **Access reviews**: Periodic recertification of role assignments
- **Audit history**: Complete log of all activations

**PIM for Azure AD Roles**:
```
User → Requests Role → Approval (optional) → MFA → Time-limited activation (e.g., 8 hours) → Auto-expires
```

**PIM for Azure Resources** (RBAC):
- Same JIT concept for Azure Owner, Contributor, etc.
- Supports management groups, subscriptions, resource groups

**Eligible vs. Active**:
- **Eligible**: User can activate role when needed (PIM)
- **Active**: User has role permanently (traditional)

**Exam Tip**: PIM is always the preferred answer for managing privileged access. Permanent assignments are less secure.

---

#### **Privileged Access Workstations (PAW)**

**PAW Tiers**:
- **Tier 0**: Domain controllers, identity infrastructure (most secure)
- **Tier 1**: Servers and enterprise applications
- **Tier 2**: User workstations and devices

**PAW Best Practices**:
- Dedicated workstations for admin tasks
- No internet browsing or email on PAWs
- Application whitelisting
- Multi-factor authentication enforced
- Just-In-Time access

---

#### **Privileged Access Management (PAM)**

**PAM vs. PIM**:
- **PIM**: Cloud-based (Azure AD, Azure Resources)
- **PAM**: On-premises (AD forests, bastion forests)

**PAM Use Cases**:
- Temporary access to on-premises AD admin groups
- Requires Microsoft Identity Manager (MIM)
- Creates shadow groups in bastion forest

---

#### **Entitlement Management**

**Azure AD Entitlement Management**: Automates access request workflows

**Key Concepts**:
- **Access Packages**: Bundles of resources (groups, apps, SharePoint sites)
- **Policies**: Define who can request access, approval requirements, duration
- **Catalogs**: Collections of access packages
- **Connected Organizations**: External partners/vendors

**Use Case Example**:
- New contractor joins → Requests "Vendor Access" package → Manager approves → Auto-added to groups → Access expires in 90 days → Auto-removed

---

### 🎓 Exam Tips - Domain 3 (Identity)

1. **Always choose PHS** for hybrid identity unless scenario requires on-prem validation
2. **Conditional Access is testable** - Memorize signal → decision → enforcement flow
3. **PIM > permanent assignments** - Always prefer Just-In-Time for privileged roles
4. **Know role differences** - Azure AD roles (tenant) vs. Azure RBAC (resources)
5. **MFA is mandatory** - For admins, high-risk sign-ins, always enforce MFA
6. **Block legacy auth** - Modern auth only; legacy protocols are insecure
7. **B2B vs. B2C** - B2B for partners, B2C for customers
8. **Entitlement Management** - Automates access lifecycle for guests/contractors
9. **PAW for admins** - Dedicated workstations for privileged tasks
10. **Continuous Access Evaluation (CAE)** - Near real-time token revocation (newer feature)

---

<a name="domain-4"></a>
## 🎯 DOMAIN 4: Regulatory Compliance & Risk (10-15%)

### Chapter 4: Regulatory Compliance Strategy

#### **Compliance Frameworks**

**Common Regulations**:
- **GDPR**: EU General Data Protection Regulation (data privacy)
- **HIPAA**: US health data protection
- **PCI-DSS**: Payment card industry security
- **SOC 2**: Service organization controls
- **ISO 27001**: Information security management
- **NIST CSF**: Cybersecurity framework
- **FedRAMP**: US federal cloud security

**Microsoft Compliance Tools**:
- **Microsoft Purview Compliance Manager**: Assess compliance posture
- **Microsoft Defender for Cloud Regulatory Compliance**: Map controls to standards
- **Azure Policy**: Enforce compliance rules
- **Azure Blueprints**: Deploy compliant environments

---

#### **Microsoft Purview Compliance Manager**

**Components**:
1. **Compliance Score**: 0-100% based on implemented controls
2. **Assessments**: Pre-built templates for regulations
3. **Improvement Actions**: Recommended controls to implement
4. **Solutions**: Direct links to configure controls

**Assessments Available**:
- GDPR, ISO 27001, NIST 800-53, PCI-DSS, SOC 2, HIPAA, FedRAMP

**Improvement Actions** prioritized by:
- Impact on score
- User impact (low/medium/high)
- Implementation complexity

**Exam Tip**: Compliance Manager is for **Microsoft 365** compliance. Defender for Cloud handles **Azure** compliance.

---

#### **Microsoft Defender for Cloud Compliance**

**Regulatory Compliance Dashboard**:
- Shows compliance % against standards
- Control assessment: Passed / Failed / Not assessed
- Recommendations to remediate failures

**Supported Standards**:
- Azure Security Benchmark (default)
- PCI-DSS 3.2.1
- ISO 27001
- SOC 2 Type 2
- NIST SP 800-53
- HIPAA/HITRUST
- Canada Federal PBMM
- UK Official and NHS
- And more...

**Adding Standards**:
```
Defender for Cloud → Regulatory Compliance → Manage compliance policies
→ Select subscription → Add standards → Choose standard
```

---

#### **Azure Policy**

**Purpose**: Enforce and audit compliance rules across Azure resources

**Key Concepts**:
- **Policy Definition**: JSON rule (e.g., "VMs must use managed disks")
- **Initiative Definition**: Group of policies (e.g., "PCI-DSS compliance initiative")
- **Assignment**: Apply policy/initiative to scope (management group, subscription, resource group)
- **Exemption**: Exclude specific resources from policy
- **Compliance State**: Compliant / Non-compliant / Not started / Conflicting

**Policy Effects**:
- **Deny**: Block resource creation/update
- **Audit**: Log non-compliance (no blocking)
- **Append**: Add properties (e.g., tags)
- **AuditIfNotExists**: Audit if related resource doesn't exist
- **DeployIfNotExists**: Auto-deploy related resource
- **Modify**: Add/update/remove properties
- **Disabled**: Turn off policy

**Example Policies**:
- Allowed virtual machine SKUs
- Require tag on resources
- Storage accounts should use private link
- SQL databases should have TDE enabled
- Key Vault should use soft delete

**Exam Tip**: Policy is **preventive** (deny before creation). Defender for Cloud is **detective** (alerts after deployment).

---

#### **Data Residency**

**Data Sovereignty**: Data must stay in specific geographic location

**Azure Geographies**:
- **Americas**: US, Canada, Brazil
- **Europe**: EU countries, UK
- **Asia Pacific**: Australia, Japan, India, Southeast Asia
- **Middle East & Africa**

**Data Residency Tools**:
- **Azure Regions**: Choose region for resource deployment
- **Geo-replication**: Can violate residency if cross-region
- **Azure Policy**: Restrict allowed locations
  - "Allowed locations" policy
  - "Allowed locations for resource groups" policy

**Example Policy**:
```json
{
  "if": {
    "not": {
      "field": "location",
      "in": ["westeurope", "northeurope"]
    }
  },
  "then": {
    "effect": "deny"
  }
}
```

---

#### **Privacy Requirements**

**Microsoft Purview for Privacy**:
- **Priva**: Privacy risk management
  - Data overexposure (too many people have access)
  - Data transfers (cross-border)
  - Data minimization (delete unneeded data)
- **Subject Rights Requests (SRR)**: Automate GDPR data subject requests
  - Right to access
  - Right to delete (erasure)
  - Right to portability

**Privacy Controls**:
- **Data classification**: Sensitive info types (SSN, credit card, etc.)
- **DLP policies**: Block sharing of sensitive data
- **Encryption**: Protect data at rest and in transit
- **Retention policies**: Auto-delete after period
- **Information barriers**: Prevent communication between groups

---

### 🎓 Exam Tips - Domain 4 (Compliance)

1. **Compliance Manager = M365**, **Defender for Cloud = Azure**
2. **Azure Policy is preventive** - Blocks before creation
3. **Know policy effects**: Deny vs. Audit vs. DeployIfNotExists
4. **Data residency** - Use "Allowed locations" policy to enforce
5. **GDPR key concepts** - Right to access, delete, portability
6. **Compliance score** - Higher score = more controls implemented
7. **Initiatives = bundles of policies** - E.g., PCI-DSS initiative
8. **Exemptions** - Can exclude resources from policies (use sparingly)
9. **Soft delete** - Policy can enforce soft delete on Key Vaults
10. **Know common regulations** - GDPR, HIPAA, PCI-DSS, ISO 27001

---

<a name="domain-5"></a>
## 🎯 DOMAIN 5: Security Posture & Risk Management (10-15%)

### Chapter 5: Security Posture and Risk

#### **Security Benchmarks**

**Azure Security Benchmark (ASB)** - Microsoft's baseline

**ASB Control Domains**:
1. **Network Security** (NS)
2. **Identity Management** (IM)
3. **Privileged Access** (PA)
4. **Data Protection** (DP)
5. **Asset Management** (AM)
6. **Logging and Threat Detection** (LT)
7. **Incident Response** (IR)
8. **Posture and Vulnerability Management** (PV)
9. **Endpoint Security** (ES)
10. **Backup and Recovery** (BR)
11. **DevOps Security** (DS)
12. **Governance and Strategy** (GS)

**CIS Benchmarks**: Industry-standard hardening guides
- CIS Azure Foundations
- CIS Microsoft 365 Foundations
- CIS Windows Server
- CIS Linux

---

#### **Microsoft Defender for Cloud**

**Core Capabilities**:
1. **Security Posture Management (CSPM)**: Free
   - Secure Score
   - Recommendations
   - Compliance dashboard
   - Network map

2. **Cloud Workload Protection (CWP)**: Paid (Defender plans)
   - Defender for Servers (VM protection)
   - Defender for App Service
   - Defender for SQL
   - Defender for Storage
   - Defender for Containers (AKS, ACR)
   - Defender for Key Vault
   - Defender for Resource Manager
   - Defender for DNS

**Secure Score**:
- 0-100% score based on recommendations completed
- Weighted by impact
- Recommendations grouped by security controls
- Track score over time

**Secure Score Formula**:
```
Secure Score = (Completed recommendations points / Total available points) × 100
```

**Recommendation Severity**:
- **High**: Critical security gap (e.g., MFA not enabled)
- **Medium**: Important but not critical
- **Low**: Best practice improvement

**Recommendation Example**:
- **Title**: "MFA should be enabled on accounts with owner permissions"
- **Severity**: High
- **Description**: Accounts with owner permissions should have MFA
- **Remediation**: Enable MFA in Azure AD CA policies
- **Impact**: +4 points to Secure Score

---

#### **Security Hygiene of Workloads**

**Workload Types**:
- **Compute**: VMs, App Service, Functions, Containers
- **Data**: SQL Database, Cosmos DB, Storage Accounts
- **Network**: Virtual networks, NSGs, Firewalls
- **Identity**: Azure AD, Key Vault

**Common Workload Security Issues**:
- Unpatched VMs (CVEs)
- Public IP addresses on VMs
- Storage accounts with public access
- SQL databases without TDE
- Key Vaults without soft delete
- Containers running as root
- Missing endpoint protection

**Remediation Workflow**:
```
1. Defender for Cloud generates recommendation
2. Review recommendation details and affected resources
3. Apply "Quick fix" (automated remediation) OR
4. Manual remediation via portal/CLI/PowerShell
5. Recommendation marked as "Healthy"
6. Secure Score increases
```

---

#### **Azure Landing Zones**

**Purpose**: Enterprise-scale architecture for secure, compliant Azure deployments

**Landing Zone Design Principles**:
1. **Subscription Democratization**: Many subscriptions (not one big sub)
2. **Policy-Driven Governance**: Azure Policy enforces standards
3. **Single Control Plane**: Azure Resource Manager for all ops
4. **Application-Centric**: Design around workload needs
5. **Subscription-scoped**: Isolate by subscription

**Landing Zone Architecture**:
```
┌──────────────────────────────────────────────┐
│       Management Group Hierarchy             │
│  Tenant Root                                 │
│  ├─ Platform                                 │
│  │  ├─ Management (Sentinel, Log Analytics)  │
│  │  ├─ Connectivity (Hub VNets, Firewalls)   │
│  │  └─ Identity (AD, DNS)                    │
│  └─ Landing Zones                            │
│     ├─ Corp (Internal apps, hybrid)          │
│     └─ Online (Internet-facing, PaaS)        │
└──────────────────────────────────────────────┘
```

**Security Design Areas**:
1. **Identity & Access Management**: Azure AD, PIM, RBAC
2. **Network Topology & Connectivity**: Hub-spoke, segmentation
3. **Security**: Defender for Cloud, Sentinel, DDoS, Firewall
4. **Management**: Monitoring, patching, backup
5. **Governance**: Azure Policy, Blueprints, tags
6. **Platform Automation**: Infrastructure as Code (Bicep/Terraform)

**Landing Zone Security Controls**:
- Azure Policy assigned at management group level
- Defender for Cloud enabled on all subscriptions
- Sentinel workspace in management subscription
- Azure Firewall in connectivity subscription
- Private DNS zones for private endpoints
- DDoS Protection Standard on hub VNet

---

#### **Threat Intelligence & Risk Mitigation**

**Threat Intelligence Sources**:
- **OSINT**: Open-source intelligence (VirusTotal, abuse.ch)
- **Commercial**: Recorded Future, CrowdStrike, Mandiant
- **Microsoft**: Defender Threat Intelligence (43+ trillion signals/day)
- **ISACs/ISAOs**: Information sharing groups (FS-ISAC, MS-ISAC)

**Types of Intelligence**:
1. **Strategic**: High-level trends for executives
2. **Tactical**: TTPs (Tactics, Techniques, Procedures) for SOC analysts
3. **Operational**: Campaign/actor info for IR teams
4. **Technical**: IOCs (IPs, domains, hashes) for SIEM/EDR

**Risk Mitigation Controls**:

| **Risk** | **Control** |
|---------|------------|
| Ransomware | Backups (offline), MFA, EDR, network segmentation |
| Phishing | Email security, anti-phishing training, MFA |
| Insider threats | DLP, UBA, least privilege, access reviews |
| Brute force | Account lockout, MFA, IP restrictions |
| Data breach | Encryption, DLP, classification, monitoring |
| Supply chain attack | SBOMs, code signing, vulnerability scanning |

**Defender for Cloud Integration**:
- Threat intelligence feeds in Azure Firewall
- IOC correlation in Sentinel
- Vulnerability assessments (Qualys, Rapid7)
- Just-In-Time VM access to reduce attack surface

---

### 🎓 Exam Tips - Domain 5 (Posture & Risk)

1. **Secure Score is key** - Understand how it's calculated and prioritized
2. **Know ASB domains** - Network Security, Identity, Data Protection, etc.
3. **Defender for Cloud plans** - CSPM is free, CWP is paid per-resource
4. **Recommendation severity** - High = critical, Medium = important, Low = best practice
5. **Landing Zones** - Management groups, policy-driven governance, hub-spoke
6. **Threat intel types** - Strategic, tactical, operational, technical (STIX/TAXII)
7. **Risk mitigation** - Match control to risk (ransomware → backups + EDR)
8. **Quick fix** - Automated remediation for common recommendations
9. **CIS Benchmarks** - Industry-standard hardening guides
10. **Always prefer prevention** - Block at creation with Policy, detect with Defender

---

## 🎯 DOMAIN 6: Infrastructure Security (10-15%)

### Chapter 6: Securing Infrastructure

#### **Server & Client Endpoint Security**

**Security Baselines**:
- **Windows Security Baseline**: Group Policy settings (STIG, CIS)
- **Linux Security Baseline**: hardening scripts, SELinux, AppArmor
- **Server Hardening**: Disable unnecessary services, ports, protocols

**Endpoint Protection**:
- **Microsoft Defender for Endpoint**: EDR solution
  - Threat & Vulnerability Management
  - Attack Surface Reduction (ASR) rules
  - Next-gen antivirus (real-time protection)
  - Endpoint Detection & Response (EDR)
  - Automated investigation & remediation
  - Advanced hunting (KQL queries)

**Intune (Endpoint Manager)**:
- **Mobile Device Management (MDM)**: Manage company-owned devices
- **Mobile Application Management (MAM)**: Manage apps on BYOD
- **Compliance Policies**: Define device health requirements
- **Configuration Profiles**: Deploy settings (Wi-Fi, VPN, security)
- **Conditional Access Integration**: Block non-compliant devices

**Device Security**:
- **BitLocker**: Full disk encryption (Windows)
- **Secure Boot**: Prevent bootkits/rootkits
- **TPM (Trusted Platform Module)**: Hardware-based key storage
- **Credential Guard**: Protect NTLM/Kerberos credentials
- **Application Guard**: Isolate browser in container

---

#### **Active Directory Security**

**AD DS Hardening**:
- **Tiered Administration Model**: Separate Tier 0/1/2 accounts
- **PAWs (Privileged Access Workstations)**: For admin tasks only
- **Disable NTLM**: Prefer Kerberos authentication
- **LDAP Signing & Channel Binding**: Prevent LDAP relays
- **SMB Signing**: Prevent man-in-the-middle attacks
- **Protected Users Group**: High-security accounts (no NTLM, no DES)

**Microsoft Defender for Identity** (formerly Azure ATP):
- Monitors AD DS for threats
- Detects attacks: Pass-the-Hash, Pass-the-Ticket, Golden Ticket, DCSync
- Anomaly detection: Unusual behavior, lateral movement
- Requires on-premises sensor on Domain Controllers

**Securing AD FS**:
- Deploy Extranet Lockout Protection
- Use WAP (Web Application Proxy) for external access
- Certificate-based authentication where possible
- Monitor sign-in logs in Azure AD

---

#### **Secrets, Keys, & Certificates Management**

**Azure Key Vault**:
- **Secrets**: Passwords, connection strings, API keys
- **Keys**: Encryption keys (RSA, EC)
- **Certificates**: SSL/TLS certs (can auto-renew from CA)

**Key Vault Security**:
- **Access Policies** or **RBAC**: Control who can access secrets/keys
- **Soft Delete**: Recoverable deletion (7-90 days retention)
- **Purge Protection**: Prevent permanent deletion during soft-delete period
- **Network Restrictions**: Firewall rules, private endpoints
- **Managed HSM**: FIPS 140-2 Level 3 hardware security module

**Best Practices**:
- Store all secrets in Key Vault (no hardcoding)
- Use Managed Identities for apps to access Key Vault
- Enable soft delete + purge protection
- Rotate secrets regularly (automate with Key Vault SDK)
- Use Key Vault references in App Service, Functions

**Certificate Management**:
- **Let's Encrypt**: Free, auto-renewable certs
- **DigiCert**: Integrated with Key Vault
- **Custom CA**: Import your own certs
- **Automatic Rotation**: Key Vault notifies before expiry

---

#### **Secure Remote Access**

**VPN Types**:

1. **Point-to-Site (P2S) VPN**: Individual user → Azure
   - Protocols: IKEv2, SSTP, OpenVPN
   - Auth: Certificate, Azure AD, RADIUS
   - Use: Remote workers

2. **Site-to-Site (S2S) VPN**: On-premises network → Azure
   - IPsec/IKE tunnel
   - Use: Hybrid connectivity

3. **VNet-to-VNet VPN**: Azure VNet → Azure VNet
   - Cross-region, cross-subscription
   - Use: Multi-region deployments

**ExpressRoute**: Private, dedicated connection (no internet)
- Higher reliability and speed than VPN
- Use cases: Hybrid cloud, large data transfers, compliance

**Azure Bastion**: Browser-based RDP/SSH
- No public IP needed on VM
- No NSG rule to allow RDP/SSH from internet
- Integrated with JIT VM access
- Use: Secure VM management

**Just-In-Time (JIT) VM Access**:
- Blocks management ports (3389, 22) by default
- Opens ports temporarily on-demand
- Requires approval workflow (optional)
- Logs all access requests

**Example JIT Workflow**:
```
1. User requests JIT access to VM
2. Defender for Cloud opens NSG rule (e.g., RDP from user's IP)
3. User connects (time-limited, e.g., 3 hours)
4. NSG rule auto-reverts after expiration
```

---

### 🎓 Exam Tips - Domain 6 (Infrastructure)

1. **Endpoint protection** - Defender for Endpoint is the Microsoft EDR solution
2. **Intune = MDM/MAM** - Manages devices and apps, integrates with CA
3. **Key Vault is mandatory** - Never hardcode secrets; always use Key Vault
4. **Soft delete + purge protection** - Always enable both for Key Vault
5. **Azure Bastion** - Preferred for VM access (no public IP needed)
6. **JIT VM access** - Temporary NSG rules for RDP/SSH
7. **Defender for Identity** - Monitors on-prem AD for threats
8. **Tiered admin model** - Tier 0 = domain controllers (most secure)
9. **P2S vs. S2S** - P2S for users, S2S for networks
10. **ExpressRoute** - Private connection, not over internet

---

## 🎯 DOMAIN 7: PaaS, IaaS, SaaS Security (10-15%)

### Chapter 7: Securing Cloud Services

#### **Security Baselines by Service Model**

**SaaS (Software-as-a-Service)**:
- **Microsoft's Responsibility**: App, data at rest encryption, patching
- **Customer's Responsibility**: Identity, data classification, DLP, access policies
- **Examples**: Microsoft 365, Dynamics 365
- **Controls**: Conditional Access, DLP, Cloud App Security

**PaaS (Platform-as-a-Service)**:
- **Microsoft's Responsibility**: OS, runtime, patching
- **Customer's Responsibility**: App code, data, network config
- **Examples**: App Service, SQL Database, Cosmos DB
- **Controls**: Private endpoints, TDE, network restrictions

**IaaS (Infrastructure-as-a-Service)**:
- **Microsoft's Responsibility**: Physical, hypervisor
- **Customer's Responsibility**: OS, patching, network, applications
- **Examples**: Virtual Machines, VNets, Storage
- **Controls**: NSGs, disk encryption, patching, Bastion

---

#### **IoT & OT Security**

**Microsoft Defender for IoT**:
- Agentless network monitoring for OT/ICS devices
- Detects vulnerabilities, misconfigurations, threats
- Integrates with Sentinel for alerts

**IoT Security Best Practices**:
- **Device Identity**: Each device has unique identity (X.509 cert)
- **Secure Communication**: TLS 1.2+ for device-to-cloud
- **Least Privilege**: Limit device permissions
- **Firmware Updates**: OTA (Over-The-Air) updates
- **Network Segmentation**: Isolate IoT devices in separate VNet

**Azure IoT Hub Security**:
- Per-device authentication (SAS tokens or X.509)
- Encrypted communication (TLS)
- DPS (Device Provisioning Service) for zero-touch provisioning
- Integration with Defender for IoT

---

#### **Data Workload Security**

**Azure SQL Database**:
- **TDE (Transparent Data Encryption)**: Encrypts data at rest (enabled by default)
- **Always Encrypted**: Client-side encryption (data encrypted in app)
- **Dynamic Data Masking**: Obfuscate sensitive data in queries
- **Row-Level Security (RLS)**: Filter rows based on user
- **Auditing**: Track database access and queries
- **Advanced Threat Protection**: Detects SQL injection, anomalies
- **Private Link**: Access via private IP (no internet exposure)

**Azure Cosmos DB**:
- **Encryption at Rest**: Always enabled
- **Encryption in Transit**: TLS 1.2 enforced
- **RBAC**: Control plane access
- **Resource Tokens**: Data plane access (per-container permissions)
- **Private Endpoints**: No public access
- **Firewall**: IP restrictions

**Azure Synapse Analytics**:
- **Column-Level Security**: Restrict access to specific columns
- **Row-Level Security**: Filter data by user
- **TDE**: Encrypt data warehouses
- **Managed VNet**: Isolate from internet
- **Private Endpoints**: Secure connectivity

---

#### **Web Workload Security**

**Azure App Service**:
- **Managed Identities**: No secrets for Azure resource access
- **Authentication/Authorization**: Built-in auth (Azure AD, Google, Facebook)
- **TLS/SSL**: Free certs, enforce HTTPS
- **Custom Domains**: Bring your own domain with cert
- **Deployment Slots**: Test in staging before production
- **VNet Integration**: Access private resources
- **Private Endpoints**: Inbound private connectivity

**App Service Security Best Practices**:
- Always use latest .NET/Node/Python runtime
- Disable FTP (use FTPS or deploy via CI/CD)
- Enable Application Insights for monitoring
- Use App Service Environment (ASE) for isolated workloads
- Implement rate limiting (Azure Front Door/APIM)

**Azure Front Door + WAF**:
- **Global Load Balancing**: Low-latency routing
- **WAF**: Protect against OWASP Top 10
  - SQL injection
  - Cross-site scripting (XSS)
  - Remote file inclusion
  - Command injection
- **DDoS Protection**: Integrated
- **Custom Rules**: Block by IP, geo, user-agent

---

#### **Storage Workload Security**

**Azure Storage Security**:
- **Encryption at Rest**: Always enabled (Microsoft-managed or customer-managed keys)
- **Encryption in Transit**: HTTPS enforced
- **Shared Access Signatures (SAS)**: Time-limited, scoped access
- **Stored Access Policies**: Centrally manage SAS tokens
- **Azure AD Integration**: RBAC for blob/queue access
- **Private Endpoints**: No public access
- **Firewall**: IP/VNet restrictions
- **Soft Delete**: Recover deleted blobs/containers
- **Immutable Storage**: WORM (Write-Once-Read-Many) for compliance

**Storage Access Tiers**:
- **Hot**: Frequent access
- **Cool**: Infrequent access (30+ days)
- **Archive**: Long-term retention (180+ days, offline)

**Blob Versioning & Snapshots**:
- **Versioning**: Automatic version history
- **Snapshots**: Point-in-time copy
- **Soft Delete**: Undelete within retention period

---

#### **Container Security**

**Microsoft Defender for Containers**:
- **Image Scanning**: Detect vulnerabilities in container images (ACR)
- **Runtime Protection**: Threat detection on running containers
- **Kubernetes Security**: Misconfigurations, privilege escalation
- **Supply Chain Security**: Scan at build time

**AKS (Azure Kubernetes Service) Security**:
- **Azure AD Integration**: RBAC for K8s API access
- **Pod Security Policies**: Define allowed capabilities (deprecated, use Pod Security Standards)
- **Network Policies**: Control pod-to-pod traffic (Calico, Azure CNI)
- **Azure Policy for AKS**: Enforce cluster configs
- **Private Cluster**: API server not exposed to internet
- **Managed Identities**: Pods access Azure resources securely

**Container Best Practices**:
- Use minimal base images (distroless, Alpine)
- Don't run as root
- Scan images in CI/CD pipeline
- Use Azure Container Registry (ACR) for private images
- Enable Content Trust (image signing)

---

#### **Container Orchestration Security**

**Kubernetes Security (Defense-in-Depth)**:
1. **Cluster**: RBAC, network policies, private cluster
2. **Node**: OS hardening, automatic upgrades
3. **Pod**: Security context, non-root user
4. **Container**: Read-only filesystem, drop capabilities
5. **Image**: Scan for CVEs, sign images

**Azure Policy for Kubernetes**:
- Enforce security policies cluster-wide
- Examples:
  - Containers must not run as root
  - No privileged containers
  - Only allowed image registries (ACR)
  - Require pod labels

**Service Mesh (Istio, Linkerd)**:
- mTLS between services
- Traffic encryption in-cluster
- Policy enforcement

---

### 🎓 Exam Tips - Domain 7 (PaaS/IaaS/SaaS)

1. **Know service models** - SaaS/PaaS/IaaS and security responsibilities
2. **TDE is default** - SQL, Cosmos DB, Storage all encrypted at rest
3. **Always Encrypted** - Client-side encryption for SQL (application change required)
4. **Private endpoints** - Preferred over public access for all PaaS
5. **Defender for Containers** - Scans images and runtime
6. **AKS security** - Azure AD RBAC, network policies, private cluster
7. **App Service** - Use managed identities, enable auth, enforce HTTPS
8. **IoT** - Device identity (X.509), network segmentation
9. **SAS tokens** - Time-limited, scoped access for storage
10. **WAF** - Protects against OWASP Top 10 (SQL injection, XSS)

---

## 🎯 DOMAIN 8: Application & Data Security (15-20%)

### Chapter 8: Applications & Data Strategy

#### **Application Security Strategy**

**Threat Modeling** (STRIDE):
- **S**poofing: Fake identity
- **T**ampering: Modifying data/code
- **R**epudiation: Deny actions
- **I**nformation Disclosure: Data breach
- **D**enial of Service: Unavailability
- **E**levation of Privilege: Unauthorized access

**Microsoft Threat Modeling Tool**:
- Visual diagram of app architecture
- Automated threat identification
- Mitigation recommendations

**Secure SDLC (Software Development Lifecycle)**:
1. **Requirements**: Security requirements defined
2. **Design**: Threat modeling, secure architecture
3. **Development**: Secure coding, code reviews
4. **Testing**: SAST, DAST, penetration testing
5. **Deployment**: Secure CI/CD, secrets management
6. **Operations**: Monitoring, patching, incident response

---

#### **DevSecOps**

**Shift-Left Security**: Integrate security early in SDLC

**DevSecOps Practices**:
- **SAST (Static Application Security Testing)**: Scan code for vulnerabilities
  - Tools: SonarQube, Checkmarx, GitHub Advanced Security
- **DAST (Dynamic Application Security Testing)**: Test running app
  - Tools: OWASP ZAP, Burp Suite
- **SCA (Software Composition Analysis)**: Scan dependencies for CVEs
  - Tools: WhiteSource, Snyk, Dependabot
- **Secret Scanning**: Detect hardcoded secrets in code
  - Tools: GitHub Secret Scanning, GitLeaks
- **Container Scanning**: Scan images for vulnerabilities
  - Tools: Trivy, Clair, Defender for Containers

**CI/CD Security**:
- Sign commits (GPG keys)
- Require code review before merge
- Run security scans in pipeline
- Store secrets in Key Vault (not in code/pipeline)
- Use managed identities for Azure deployments

---

#### **API Security**

**Azure API Management (APIM)**:
- **API Gateway**: Single entry point for all APIs
- **Authentication**: Azure AD, OAuth 2.0, certificates
- **Rate Limiting**: Throttle requests per user/app
- **IP Filtering**: Allow/deny specific IPs
- **Request Validation**: Schema validation, payload limits
- **Response Transformation**: Mask sensitive fields

**OWASP API Security Top 10**:
1. Broken Object Level Authorization
2. Broken Authentication
3. Excessive Data Exposure
4. Lack of Resources & Rate Limiting
5. Broken Function Level Authorization
6. Mass Assignment
7. Security Misconfiguration
8. Injection
9. Improper Assets Management
10. Insufficient Logging & Monitoring

**API Security Best Practices**:
- Use OAuth 2.0 for authorization
- Validate all inputs (schema validation)
- Implement rate limiting
- Log all API calls (success and failures)
- Use HTTPS only (TLS 1.2+)
- Version APIs (/v1/, /v2/)
- Don't expose sensitive data in URLs (use POST body)

---

#### **Data Security Strategy**

**Data Classification**:

| **Level** | **Description** | **Examples** | **Controls** |
|-----------|----------------|--------------|--------------|
| **Public** | No harm if disclosed | Marketing materials | None required |
| **Internal** | Minimal harm | Internal memos, org charts | Access control |
| **Confidential** | Moderate harm | Financial reports, contracts | Encryption, DLP |
| **Highly Confidential** | Severe harm | SSN, credit cards, PHI | Encryption, MFA, DLP, auditing |

**Microsoft Purview Information Protection**:
- **Sensitivity Labels**: Apply classification (Public, Confidential, etc.)
- **Auto-Labeling**: ML detects sensitive data and applies labels
- **Label Inheritance**: Labels follow data (file copied → label copied)
- **Encryption**: Can auto-encrypt files with specific labels
- **Watermarks**: Visual marking on documents

**Sensitive Information Types (SITs)**:
- Built-in: Credit card, SSN, passport, SWIFT code
- Custom: Define your own regex patterns

**Microsoft Purview Data Loss Prevention (DLP)**:
- **Policies**: Block sharing of sensitive data
- **Locations**: Exchange, SharePoint, OneDrive, Teams, Devices
- **Conditions**: If content contains SSN, credit card, etc.
- **Actions**: Block, notify user, generate alert
- **Overrides**: Allow business justification

**Example DLP Policy**:
```
IF email contains credit card numbers
AND recipient is external
THEN block email + notify user + alert admin
```

---

#### **Encryption Strategy**

**Encryption at Rest**:
- **Azure Storage**: Always encrypted (AES-256)
  - Microsoft-managed keys (default)
  - Customer-managed keys (BYOK - Bring Your Own Key)
- **SQL Database**: TDE enabled by default
- **Cosmos DB**: Always encrypted
- **Managed Disks**: Azure Disk Encryption (BitLocker/dm-crypt)

**Encryption in Transit**:
- **TLS 1.2+** enforced for all Azure services
- **HTTPS** required (HTTP redirects to HTTPS)
- **VPN/ExpressRoute**: Encrypted tunnels
- **Private Link**: Traffic stays on Azure backbone

**Encryption in Use**:
- **Azure Confidential Computing**: Encrypted memory (SGX enclaves)
- **Always Encrypted (SQL)**: Data encrypted in application
  - Column Encryption Key (CEK)
  - Column Master Key (CMK) stored in Key Vault
  - Data decrypted only in client app

**Key Management**:
- **Azure Key Vault**: Store and manage keys
- **Managed HSM**: FIPS 140-2 Level 3 hardware
- **Key Rotation**: Automate key rotation
- **Key Versioning**: Maintain key history

---

#### **Data Protection Capabilities**

**Microsoft Purview Capabilities**:

1. **Information Protection**:
   - Sensitivity labels
   - DLP policies
   - Encryption

2. **Data Lifecycle Management**:
   - Retention policies (auto-delete after X years)
   - Retention labels (manual classification)
   - Records management (immutable, regulatory hold)

3. **Data Governance**:
   - Data Map: Scan on-prem, multi-cloud data sources
   - Data Catalog: Searchable inventory of data assets
   - Data Estate Insights: Compliance dashboard

4. **Insider Risk Management**:
   - Detect risky user behavior
   - Data exfiltration, sabotage, policy violations
   - ML-based anomaly detection

5. **eDiscovery**:
   - Legal hold for litigation
   - Search across M365 data sources
   - Export for legal review

**Retention vs. Records**:
- **Retention**: Auto-delete after period (e.g., 7 years)
- **Records**: Immutable, cannot be deleted/modified (regulatory compliance)

---

### 🎓 Exam Tips - Domain 8 (Apps & Data)

1. **STRIDE** - Know threat modeling categories
2. **DevSecOps** - Shift-left, SAST/DAST, secret scanning
3. **API Security** - OAuth 2.0, rate limiting, APIM
4. **Data classification** - Public, Internal, Confidential, Highly Confidential
5. **Sensitivity labels** - Auto-apply, encryption, watermarks
6. **DLP** - Block, notify, alert (conditions + actions)
7. **Encryption at rest** - Always on for Storage, SQL, Cosmos DB
8. **TLS 1.2+** - Minimum version for encryption in transit
9. **Always Encrypted** - Client-side encryption (app changes required)
10. **Purview** - Information Protection, DLP, Insider Risk, eDiscovery

---

<a name="final-tips"></a>
## 🎯 DOMAIN 9: Security Best Practices (20-25%)

### Chapter 9: Best Practices & Ransomware

#### **Microsoft Cybersecurity Best Practices**

**Zero Trust Rapid Modernization Plan (RaMP)**:

**Month 1-3**: User Access
- Enable MFA for all users
- Deploy Conditional Access policies
- Implement passwordless (Windows Hello, FIDO2)

**Month 4-6**: Device Integrity
- Enroll devices in Intune
- Deploy compliance policies
- Block non-compliant devices

**Month 7-9**: Data Protection
- Apply sensitivity labels
- Deploy DLP policies
- Enable encryption

**Month 10-12**: Apps & Infrastructure
- Migrate to modern auth (block legacy protocols)
- Segment networks
- Deploy Defender for Cloud

---

#### **Ransomware Protection Strategy**

**3-2-1-1-0 Backup Rule**:
- **3** copies of data
- **2** different media types
- **1** off-site backup
- **1** immutable/offline backup
- **0** errors after backup verification

**Microsoft Ransomware Protection Pillars**:

1. **Prepare & Prevent**:
   - Backups (immutable Azure Backup)
   - MFA on all accounts
   - Privileged Access Management
   - Network segmentation
   - EDR (Defender for Endpoint)

2. **Limit Blast Radius**:
   - Least privilege (JIT, PIM)
   - Segment networks (NSGs, Firewall)
   - Restrict lateral movement

3. **Detect & Respond**:
   - Defender for Cloud alerts
   - Sentinel detection rules
   - Automated playbooks for isolation

4. **Recover**:
   - Restore from immutable backups
   - Test recovery procedures regularly
   - Disaster Recovery Plan (DRP)

**Azure Backup for Ransomware**:
- **Soft Delete**: 14-day retention after deletion
- **Security PIN**: Required for critical operations
- **MFA**: Required for backup operations
- **RBAC**: Separate roles for backup vs. restore
- **Immutable Vault**: Prevents backup deletion

**Defender for Storage - Malware Scanning**:
- Scans blobs for malware on upload
- Quarantines infected files
- Integrates with Defender for Cloud

---

#### **Insider Threat Protection**

**Microsoft Purview Insider Risk Management**:

**Risk Indicators**:
- Large data downloads
- USB device usage
- Sharing data with personal accounts
- Access to sensitive data after resignation notice

**Policies**:
- Data theft by departing users
- General data leaks
- Security policy violations
- Risky browser usage

**Workflow**:
```
1. Risk signal detected → 2. User added to watch list → 3. Admin reviews activity
→ 4. Escalate to HR/Legal or dismiss
```

---

#### **Cloud Adoption Framework (CAF) Security**

**CAF Security Methodology**:

1. **Access Control**: Identity, least privilege, JIT
2. **Security Operations**: SIEM, SOAR, incident response
3. **Asset Protection**: Encryption, backups, patching
4. **Security Governance**: Policies, compliance, risk management
5. **Innovation Security**: Secure DevOps, threat modeling

**CAF Landing Zone**: Secure by default
- Policies enforced at management group
- Defender for Cloud enabled
- Sentinel deployed
- Hub-spoke network topology

---

#### **Azure Security Benchmark - Key Best Practices**

**Network Security (NS)**:
- Segment networks with NSGs
- Use Azure Firewall for egress filtering
- Enable DDoS Protection Standard
- Deploy WAF for web apps

**Identity Management (IM)**:
- Enforce MFA for all users
- Use Conditional Access policies
- Implement PIM for privileged roles
- Disable legacy authentication

**Privileged Access (PA)**:
- Separate accounts for admin vs. user tasks
- Use PAWs for admin activities
- Implement JIT access
- Regularly review access

**Data Protection (DP)**:
- Classify and label sensitive data
- Encrypt data at rest and in transit
- Implement DLP policies
- Use customer-managed keys where required

**Asset Management (AM)**:
- Maintain inventory of all assets
- Apply tags for ownership and cost center
- Use Azure Resource Graph for queries
- Automate compliance checks

**Logging & Threat Detection (LT)**:
- Enable diagnostic logs on all resources
- Send logs to Log Analytics Workspace
- Deploy Sentinel for threat detection
- Configure alerts for critical events

**Incident Response (IR)**:
- Define roles and responsibilities
- Create runbooks for common incidents
- Automate response with playbooks
- Conduct tabletop exercises

**Posture & Vulnerability Management (PV)**:
- Use Defender for Cloud Secure Score
- Prioritize high-severity recommendations
- Patch systems regularly
- Scan for vulnerabilities

**Endpoint Security (ES)**:
- Deploy Defender for Endpoint
- Enable EDR on all devices
- Configure ASR rules
- Block untrusted apps

**Backup & Recovery (BR)**:
- Implement 3-2-1-1-0 backup rule
- Test restores regularly
- Use immutable backups
- Document DR procedures

**DevOps Security (DS)**:
- Integrate security into CI/CD
- Scan code for vulnerabilities (SAST/DAST)
- Use managed identities in pipelines
- Store secrets in Key Vault

**Governance & Strategy (GS)**:
- Define security policies
- Assign responsibilities
- Track compliance
- Continuously improve

---

### 🎓 Exam Tips - Domain 9 (Best Practices)

1. **Zero Trust RaMP** - Know the phased approach (users → devices → data → apps)
2. **3-2-1-1-0 rule** - Memorize for ransomware protection
3. **Immutable backups** - Can't be deleted or modified (ransomware protection)
4. **ASB controls** - 12 domains (NS, IM, PA, DP, AM, LT, IR, PV, ES, BR, DS, GS)
5. **Insider Risk Management** - Detects data exfiltration, policy violations
6. **CAF Landing Zones** - Policy-driven governance, hub-spoke, Defender/Sentinel
7. **Always prefer prevention** - Block at Policy level before deployment
8. **MFA everywhere** - Admins, users, high-risk sign-ins
9. **Segment networks** - NSGs, Firewall, hub-spoke topology
10. **Automate response** - Playbooks for incident remediation

---

<a name="key-tools"></a>
## 🛠️ Key Tools & Commands

### PowerShell Commands

```powershell
# Connect to Azure
Connect-AzAccount

# Get Azure AD users
Get-AzureADUser

# Get Conditional Access policies
Get-AzureADMSConditionalAccessPolicy

# Enable MFA for a user
Set-MsolUser -UserPrincipalName user@domain.com -StrongAuthenticationRequirements @($mfa)

# Get Azure Policy assignments
Get-AzPolicyAssignment

# Get Defender for Cloud alerts
Get-AzSecurityAlert

# Get NSG rules
Get-AzNetworkSecurityGroup -Name "myNSG" -ResourceGroupName "myRG" | Get-AzNetworkSecurityRuleConfig

# Get Key Vault secrets
Get-AzKeyVaultSecret -VaultName "myKV"

# Get Azure role assignments
Get-AzRoleAssignment -SignInName user@domain.com
```

### Azure CLI Commands

```bash
# Login to Azure
az login

# Get Azure AD users
az ad user list

# Get Conditional Access policies
az ad policy list

# Create NSG rule
az network nsg rule create \
  --resource-group myRG \
  --nsg-name myNSG \
  --name AllowSSH \
  --priority 100 \
  --source-address-prefixes '*' \
  --source-port-ranges '*' \
  --destination-address-prefixes '*' \
  --destination-port-ranges 22 \
  --access Allow \
  --protocol Tcp

# Get Defender for Cloud recommendations
az security recommendation list

# Get Azure Policy compliance
az policy state list --resource-group myRG

# Create Key Vault
az keyvault create --name myKV --resource-group myRG --location eastus
```

### KQL Queries for Sentinel/Log Analytics

```kql
// High-severity Defender for Cloud alerts
SecurityAlert
| where AlertSeverity == "High"
| project TimeGenerated, AlertName, CompromisedEntity, RemediationSteps
| order by TimeGenerated desc

// Failed MFA attempts
SigninLogs
| where Status.errorCode == 50074  // MFA denied
| summarize FailedCount = count() by UserPrincipalName, IPAddress
| where FailedCount > 3

// Privileged role activations (PIM)
AuditLogs
| where OperationName == "Add member to role completed (PIM activation)"
| extend RoleName = tostring(TargetResources[0].modifiedProperties[1].newValue)
| project TimeGenerated, Identity, RoleName

// Unusual data transfer from Storage
StorageBlobLogs
| summarize TotalBytes = sum(ResponseBodySize) by AccountName, CallerIpAddress, bin(TimeGenerated, 1h)
| where TotalBytes > 10737418240  // >10GB
| order by TotalBytes desc

// New user added to privileged group
SecurityEvent
| where EventID == 4728  // User added to security-enabled global group
| where TargetUserName in ("Domain Admins", "Enterprise Admins")
| project TimeGenerated, SubjectUserName, TargetUserName, Computer
```

---

<a name="acronyms"></a>
## 📚 Acronyms Master List

| Acronym | Full Form |
|---------|-----------|
| **AAD** | Azure Active Directory (now "Microsoft Entra ID") |
| **ACR** | Azure Container Registry |
| **AD FS** | Active Directory Federation Services |
| **ADE** | Azure Disk Encryption |
| **AKS** | Azure Kubernetes Service |
| **ALE** | Annualized Loss Expectancy |
| **APIM** | API Management |
| **ARO** | Annualized Rate of Occurrence |
| **ASB** | Azure Security Benchmark |
| **ASG** | Application Security Group |
| **ASR** | Attack Surface Reduction |
| **B2B** | Business-to-Business |
| **B2C** | Business-to-Consumer |
| **CA** | Conditional Access |
| **CAE** | Continuous Access Evaluation |
| **CAF** | Cloud Adoption Framework |
| **CEF** | Common Event Format |
| **CEK** | Column Encryption Key |
| **CIS** | Center for Internet Security |
| **CMK** | Column Master Key (or Customer-Managed Key) |
| **CSPM** | Cloud Security Posture Management |
| **CSA** | Cloud Security Alliance |
| **CVE** | Common Vulnerabilities and Exposures |
| **CWP** | Cloud Workload Protection |
| **DAST** | Dynamic Application Security Testing |
| **DDoS** | Distributed Denial of Service |
| **DFIR** | Digital Forensics and Incident Response |
| **DLP** | Data Loss Prevention |
| **DRP** | Disaster Recovery Plan |
| **EDR** | Endpoint Detection and Response |
| **EF** | Exposure Factor |
| **FIDO2** | Fast Identity Online 2 |
| **GDPR** | General Data Protection Regulation |
| **GRC** | Governance, Risk, and Compliance |
| **HSM** | Hardware Security Module |
| **IaaS** | Infrastructure-as-a-Service |
| **IAM** | Identity and Access Management |
| **IDPS** | Intrusion Detection and Prevention System |
| **IOC** | Indicator of Compromise |
| **IPS** | Intrusion Prevention System |
| **IR** | Incident Response |
| **JEA** | Just-Enough-Access |
| **JIT** | Just-In-Time |
| **KQL** | Kusto Query Language |
| **MAM** | Mobile Application Management |
| **MCRA** | Microsoft Cybersecurity Reference Architecture |
| **MDM** | Mobile Device Management |
| **MFA** | Multi-Factor Authentication |
| **MITRE ATT&CK** | MITRE Adversarial Tactics, Techniques & Common Knowledge |
| **MSRC** | Microsoft Security Response Center |
| **NIST** | National Institute of Standards and Technology |
| **NSG** | Network Security Group |
| **OT** | Operational Technology |
| **OWASP** | Open Web Application Security Project |
| **P2S** | Point-to-Site |
| **PaaS** | Platform-as-a-Service |
| **PAM** | Privileged Access Management |
| **PAW** | Privileged Access Workstation |
| **PCI-DSS** | Payment Card Industry Data Security Standard |
| **PHI** | Protected Health Information |
| **PHS** | Password Hash Synchronization |
| **PII** | Personally Identifiable Information |
| **PIM** | Privileged Identity Management |
| **PTA** | Pass-Through Authentication |
| **RaMP** | Rapid Modernization Plan |
| **RBAC** | Role-Based Access Control |
| **RLS** | Row-Level Security |
| **S2S** | Site-to-Site |
| **SaaS** | Software-as-a-Service |
| **SASE** | Secure Access Service Edge |
| **SAST** | Static Application Security Testing |
| **SCA** | Software Composition Analysis |
| **SecOps** | Security Operations |
| **SIEM** | Security Information and Event Management |
| **SIT** | Sensitive Information Type |
| **SLE** | Single Loss Expectancy |
| **SOAR** | Security Orchestration, Automation, and Response |
| **SOC** | Security Operations Center |
| **SRR** | Subject Rights Request |
| **SSO** | Single Sign-On |
| **STRIDE** | Spoofing, Tampering, Repudiation, Info Disclosure, DoS, Elevation of Privilege |
| **TAXII** | Trusted Automated Exchange of Intelligence Information |
| **TDE** | Transparent Data Encryption |
| **TIP** | Threat Intelligence Platform |
| **TLS** | Transport Layer Security |
| **TPM** | Trusted Platform Module |
| **TTP** | Tactics, Techniques, and Procedures |
| **UBA** | User Behavior Analytics |
| **VNet** | Virtual Network |
| **WAF** | Web Application Firewall |
| **WORM** | Write-Once-Read-Many |
| **XDR** | Extended Detection and Response |
| **Zero Trust** | Never trust, always verify |

---

<a name="final-tips"></a>
## 🎯 Final Exam Tips & Strategy

### Study Strategy

**2 Weeks Before Exam**:
1. Review all 9 chapters' Exam Tips sections
2. Practice KQL queries in Log Analytics demo workspace
3. Take practice exams (aim for 85%+)
4. Revisit weak areas identified in practice exams

**1 Week Before Exam**:
1. Review MCRA diagrams
2. Memorize shared responsibility model
3. Practice drawing zero-trust architecture
4. Review all acronyms

**Day Before Exam**:
1. Review this study guide's key concepts
2. Get good sleep (don't cram)
3. Prepare exam environment (quiet room, stable internet for online exam)

---

### Common Exam Question Patterns

**Scenario-Based Questions**:
- "A company wants to..." → Identify the Microsoft service that solves the problem
- "Which solution provides..." → Match requirement to capability
- "What is the BEST way to..." → Choose most secure, automated, or Azure-native option

**Multiple Choice**:
- Read carefully: "Which THREE of the following..."
- Eliminate obviously wrong answers first
- When in doubt, choose the most secure option

**Drag-and-Drop**:
- Sequence questions (order of steps)
- Mapping questions (match component to description)

**Case Studies**:
- Read the scenario thoroughly
- Identify requirements (security, compliance, cost, management)
- Map requirements to solutions

---

### Exam Day Tips

✅ **DO**:
- Read each question carefully (twice if needed)
- Mark uncertain questions for review
- Manage your time (40-60 questions in 100 minutes = ~2 min per question)
- Use process of elimination
- Trust your first instinct
- Stay calm

❌ **DON'T**:
- Overthink simple questions
- Change answers without good reason
- Rush through the exam
- Panic if you see unfamiliar topics

---

### Key Concepts to Memorize

**Defense-in-Depth Layers**: Data → Apps → Compute → Network → Perimeter → Identity → Physical

**Zero Trust Principles**: Verify explicitly, Least privilege, Assume breach

**STRIDE**: Spoofing, Tampering, Repudiation, Information Disclosure, DoS, Elevation of Privilege

**3-2-1-1-0 Backup Rule**: 3 copies, 2 media, 1 offsite, 1 immutable, 0 errors

**Azure AD Auth Methods (Best to Worst)**: Windows Hello > FIDO2 > Authenticator (passwordless) > Certificate > Authenticator (MFA) > SMS > Password

**Conditional Access**: Signal → Decision → Enforcement

**PIM Benefits**: JIT, Time-bound, Approval, MFA, Access reviews, Audit

**MITRE ATT&CK Key Stages**: Reconnaissance, Initial Access, Execution, Persistence, Privilege Escalation, Lateral Movement, Exfiltration, Impact

---

## 🎓 Summary of All Exam Domains

| **Domain** | **Weight** | **Key Topics** |
|------------|-----------|----------------|
| **1. Zero Trust Strategy & Architecture** | 30-35% | MCRA, Defense-in-depth, Shared responsibility, Identity (CA, PIM, MFA), Hybrid/multi-cloud, Network segmentation |
| **2. GRC & Security Operations** | 10-15% | Compliance (Purview, Defender for Cloud, Azure Policy), Security posture (Secure Score, benchmarks), Risk management |
| **3. Security Operations** | (Included in Domain 1) | Logging, SIEM/SOAR (Sentinel), Incident response, Threat intelligence, KQL queries |
| **4. Infrastructure** | 10-15% | Endpoint security (Defender for Endpoint, Intune), Key Vault, Remote access (Bastion, JIT, VPN), AD security |
| **5. PaaS/IaaS/SaaS** | 10-15% | Service model security, IoT (Defender for IoT), Data workloads (SQL TDE, Cosmos DB), Containers (AKS, Defender for Containers) |
| **6. Apps & Data** | 15-20% | Threat modeling (STRIDE), DevSecOps, API security (APIM), Data classification, DLP, Encryption (at rest, in transit, Always Encrypted) |
| **7. Best Practices** | 20-25% | Zero Trust RaMP, Ransomware protection (3-2-1-1-0), Insider risk, CAF, Azure Security Benchmark best practices |

---

## 📖 Additional Resources

**Official Microsoft Learn Paths**:
- SC-100 Learning Path: `https://learn.microsoft.com/en-us/certifications/exams/sc-100`
- Microsoft Cybersecurity Reference Architecture: `https://aka.ms/MCRA`
- Azure Security Benchmark: `https://aka.ms/azsecbm`
- Cloud Adoption Framework Security: `https://aka.ms/caf-security`

**Practice & Labs**:
- Microsoft Learn Labs (free): Hands-on exercises
- Azure Free Account: $200 credit for 30 days
- Microsoft Sentinel Ninja Training: Sentinel labs

**Community**:
- Reddit: r/AzureCertification
- Microsoft Tech Community: Security forums
- LinkedIn: SC-100 study groups

---

## ✅ Pre-Exam Checklist

- [ ] Understand all 12 Azure Security Benchmark domains
- [ ] Can draw zero-trust architecture from memory
- [ ] Know shared responsibility for IaaS/PaaS/SaaS
- [ ] Memorized MCRA key components
- [ ] Can write basic KQL queries
- [ ] Understand Conditional Access signal → decision → enforcement
- [ ] Know when to use PIM vs. PAM
- [ ] Familiar with Defender for Cloud Secure Score
- [ ] Can map MITRE ATT&CK stages to defenses
- [ ] Understand difference between SIEM and SOAR
- [ ] Know when to use Azure Policy vs. Defender for Cloud
- [ ] Memorized 3-2-1-1-0 backup rule
- [ ] Can explain TDE vs. Always Encrypted
- [ ] Know STRIDE threat modeling categories
- [ ] Understand DLP policy conditions and actions
- [ ] Taken 3+ practice exams scoring 85%+

---

## 🎉 Good Luck!

**Remember**: 
- SC-100 tests **design and architecture** skills, not just configuration
- Think like an architect: scalable, secure, cost-effective
- Always prefer **Azure-native** solutions when available
- **Zero Trust** and **defense-in-depth** are fundamental
- **Automation** and **least privilege** are always preferred
- If stuck, choose the **most secure** option

**You've got this! 🚀**

---

*Last Updated: October 2025*
*Exam Version: SC-100 (Latest objectives)*
*Total Study Time Recommended: 40-60 hours*

---

## End of Study Notes
