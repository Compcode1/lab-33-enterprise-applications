# Enterprise Applications — Conceptual Foundation (SC-300)

---

## 1. The One-Sentence Truth (Start Here)

An **Enterprise Application** is the identity-side representation of an application inside your tenant that Microsoft Entra ID can issue tokens to, apply access controls to, and log sign-ins for.

If **App Registrations** define what an app *is*, **Enterprise Applications** define how that app is *used and controlled* in your tenant.

This distinction is critical for the SC-300 exam.

---

## 2. What an Enterprise Application Actually Is

Technically, an **Enterprise Application** is a **Service Principal**.

A **Service Principal** is:

- A security object in Microsoft Entra ID  
- That represents an application *instance* in a specific tenant  
- That receives tokens (not users)  
- That acts as the enforcement point for access control  

Key consequence:

Every application that authenticates through Microsoft Entra ID **must** have a Service Principal in your tenant.  
That Service Principal appears in **Enterprise Applications**.

---

## 3. App Registration vs Enterprise Application (The Core Confusion)

### App Registration

- Defines the application globally  
- Describes how the app authenticates  
- Defines which permissions the app *can request*  
- Primarily developer-owned  
- Acts as a template or blueprint  

### Enterprise Application

- Exists per tenant  
- Represents the app *actually being used*  
- Enforces who can sign in  
- Enforces Conditional Access  
- Records sign-ins  
- Administrator-owned  

**SC-300 rule:**  
If the question mentions **access control, sign-ins, Conditional Access, assignments, disabling access, or monitoring**, you are in **Enterprise Applications**, not App Registrations.

---

## 4. Why You See “So Many” Enterprise Applications

Enterprise Applications include:

- Microsoft first-party applications (Exchange, SharePoint, Teams, Azure Portal, etc.)  
- Third-party SaaS applications (Salesforce, ServiceNow, Zoom, etc.)  
- Custom line-of-business applications  
- Background Microsoft service principals  

Important:

You did **not** manually create most of these.

They are created automatically when:

- A Microsoft service is enabled  
- An application is consented  
- A user signs in to an app for the first time  

**SC-300 trap:**  
Do not assume “Enterprise Application” means “custom app you added.”

---

## 5. Why Microsoft Apps Live Here (Major Confusion Point)

Microsoft applications appear as Enterprise Applications because:

- They also require tokens  
- They also enforce Conditional Access  
- They also generate sign-in logs  
- They can also be disabled or restricted  

Example:

- **Microsoft Exchange Online** is an Enterprise Application  
- Conditional Access applies to it  
- Disabling it breaks email access  

This concept appears frequently on the exam.

---

## 6. What You Configure Here (And Not Elsewhere)

Enterprise Applications is where you configure:

- User and group assignments  
- Whether assignment is required  
- Conditional Access targeting  
- Single Sign-On configuration (SAML / OIDC)  
- Application Proxy (for on-premises apps)  
- Sign-in behavior and restrictions  
- Access reviews  
- Application-specific policies  

If a configuration affects **who can access an application**, it lives here.

---

## 7. Assignments vs Consent (Critical Exam Distinction)

### Consent

- Answers: *Is the app allowed to request this permission?*  
- Granted during user or admin consent  
- Does **not** grant user access  

### Assignments

- Answer: *Which users or groups may sign in?*  
- Enforced in Enterprise Applications  
- Can block access even if consent exists  

**SC-300 trap:**  
Consent ≠ access.  
Assignments + Conditional Access = access control.

---

## 8. Conditional Access and Enterprise Applications

Conditional Access policies target:

- Users  
- Cloud apps (Enterprise Applications)  

That means:

Every Conditional Access policy involving an application is enforced via its **Enterprise Application**.  
The App Registration is irrelevant at enforcement time.

**SC-300 rule:**  
If a question says *“apply Conditional Access to an application”*, think **Enterprise Applications**.

---

## 9. Sign-In Logs and Troubleshooting

All application sign-ins are logged against the **Enterprise Application**.

Logs include:

- Success and failure events  
- Conditional Access results  
- MFA challenges  
- Token issuance details  

**SC-300 troubleshooting pattern:**  
Start with **Enterprise Applications → Sign-in logs**.

---

## 10. Access Reviews (Why They Live Here)

Access Reviews apply to:

- Users assigned to Enterprise Applications  

They answer:

*Should these users still have access to this application?*

**SC-300 scenarios frequently involve:**

- Periodic access reviews  
- Guest user access  
- Privileged application access  

These are always tied to Enterprise Applications.

---

## 11. On-Premises Apps and Application Proxy

Enterprise Applications also represent:

- On-premises applications published through **Application Proxy**  

The same enforcement model applies:

- Service Principal  
- Assignments  
- Conditional Access  
- MFA  

**SC-300 note:**  
Application Proxy questions always resolve in Enterprise Applications.

---

## 12. The SC-300 Mental Model (Memorize This)

- **App Registration** = definition and permissions  
- **Enterprise Application** = enforcement, access, and logs  

If you remember one thing:

Administrators live in **Enterprise Applications**.  
Developers live in **App Registrations**.

---

## 13. Why Microsoft’s Naming Feels Hostile (Intentional Callout)

“Enterprise Application” does **not** mean:

- Enterprise-only  
- Custom-only  
- Non-Microsoft  

It means:

*An application as Microsoft Entra ID sees it for enforcement.*

Microsoft does not explain this clearly.  
SC-300 assumes you already know it.

---

## End of Pass 1 — Conceptual Foundation

# Enterprise Applications — Pass 2: All Applications (UI + Exam Mechanics)

---

## What the “All applications” Page Really Is

The **All applications** page is a **list of Service Principals in your tenant**.

Each row represents:
- One application instance
- One enforcement point
- One object that can:
  - Issue tokens
  - Be targeted by Conditional Access
  - Be assigned users and groups
  - Generate sign-in logs

This page answers one question only:

> “Which applications does Microsoft Entra ID actively enforce identity controls for in this tenant?”

---

## Why This Page Is So Important for SC-300

Most SC-300 questions silently assume:
- The application already exists
- Users are signing in
- Access needs to be controlled, restricted, reviewed, or troubleshot

That means:
> **You are already in Enterprise Applications → All applications.**

---

## Application Type (Implicit, but Critical)

Although not always shown as a column, every entry falls into one of these categories:

- Microsoft first-party application  
- Third-party SaaS application  
- Custom enterprise application  
- On-premises application (via Application Proxy)

**Exam rule:**
All of these are treated identically by Conditional Access.

Microsoft apps do NOT get special exemptions unless explicitly configured.

---

## Status: Enabled / Disabled (Exam-Relevant)

Each Enterprise Application can be **enabled or disabled**.

What “Disabled” actually means:
- No tokens will be issued
- All sign-ins fail
- Conditional Access never evaluates because sign-in never starts

**SC-300 trap:**
Disabling an Enterprise Application is stronger than Conditional Access.
It is a hard stop.

Used when:
- Decommissioning apps
- Emergency containment
- Blocking compromised integrations

---

## Assignment Required (One of the Most Tested Toggles)

This setting lives inside the application, but governs behavior visible here.

### Assignment required = No
- Any authenticated user can attempt to sign in
- Conditional Access still applies

### Assignment required = Yes
- Only explicitly assigned users or groups can sign in
- Everyone else is denied before Conditional Access

**SC-300 rule:**
Assignment is a **pre-filter**.
Conditional Access is a **policy filter**.

Both must pass.

---

## Why Microsoft Applications Appear Here (Again, Because It Matters)

Examples you will see:
- Microsoft Exchange Online
- Microsoft SharePoint Online
- Microsoft Teams
- Microsoft Azure Management

These appear because:
- They authenticate through Entra ID
- They require tokens
- They are enforceable

**SC-300 exam pattern:**
“Apply Conditional Access to Exchange Online”  
→ Enterprise Applications → Microsoft Exchange Online

---

## Search, Filter, and Sort (Operational, Not Exam)

The UI allows:
- Searching by name
- Filtering by status
- Sorting by application type

**Exam relevance:**
Low.  
This exists to help humans, not to test concepts.

---

## Clicking an Application = Enforcement Surface

When you select an application from this list, you are entering:

- Assignment logic
- Conditional Access scope
- SSO configuration
- Provisioning
- Logs
- Access reviews

This is where **all enforcement decisions converge**.

**SC-300 anchor:**
If access is denied, misconfigured, or reviewed — you end up here.

---

## Common Exam Traps Tied to This Page

### Trap 1: Confusing App Registration with Enterprise Application
- App Registration defines permissions
- Enterprise Application enforces access

The exam often gives you the wrong blade as a distractor.

---

### Trap 2: Assuming Microsoft Apps Are “Special”
They are not.
They are Enterprise Applications with names you recognize.

---

### Trap 3: Thinking Consent = Access
Consent happens elsewhere.
Access is enforced here.

---

## How to Read SC-300 Questions That Imply This Page

When a question says:
- “Users can’t sign in to an app”
- “Restrict access to an application”
- “Apply Conditional Access to an app”
- “Review who has access”
- “Disable access quickly”

Mentally translate to:
> **Enterprise Applications → All applications → Select app**

That is always the correct starting point.

---

## One-Sentence UI Truth (Lock This In)

The **All applications** page is the list of every application Microsoft Entra ID can enforce identity policy against in your tenant.

---

## End of Pass 2 — All Applications UI

# Enterprise Applications — Manage Section (Completion)

This section completes the **Manage** area of Enterprise Applications, following the Microsoft Entra Admin Center UI order. Most items below are **low exam weight**, but they are included to prevent gaps and misinterpretation.

---

## Private Network Connectors

### What this is (PlainTalk)
Private network connectors are **on-premises agents** used by **Microsoft Entra Application Proxy** to publish internal applications to Entra ID without exposing them directly to the internet.

They:
- Run on Windows Server inside the private network
- Establish outbound connections to Entra ID
- Relay authentication and traffic securely

### Why it appears here
Each on-premises app published via Application Proxy is represented as an **Enterprise Application**, and the connectors are part of that access path.

### SC-300 relevance
- **Low to medium**
- Tested only in:
  - Hybrid access scenarios
  - “How do users access on-prem apps securely without VPN?”
- Know:
  - Application Proxy uses connectors
  - Enforcement still happens via Enterprise Applications + Conditional Access

---

## User Settings

### What this controls
These settings govern **default user behavior across Enterprise Applications**, such as:
- Whether users can consent to apps
- Whether users can add apps to My Apps
- Default access experience

### Key clarification
These are **tenant-wide defaults**, not per-application enforcement.

They do NOT:
- Override Conditional Access
- Grant access by themselves
- Replace assignments

### SC-300 relevance
- **Medium**
- Appears in questions about:
  - Restricting user consent
  - Delegating control
  - Preventing shadow IT

---

## App Launchers

### What this is
App Launchers control how applications appear in:
- **My Apps portal**
- Application tiles
- User-accessible launch surfaces

This affects:
- Visibility
- User experience
- Discoverability

### What it does NOT affect
- Authentication
- Authorization
- Conditional Access
- Token issuance

### SC-300 relevance
- **Low**
- Purely UX
- Often a distractor

---

## Custom Authentication Extensions

### What this is
Custom authentication extensions allow **external logic** to be executed during authentication flows, such as:
- Pre-token issuance checks
- Custom claims logic
- External decision systems

This is an **advanced extensibility feature**.

### Why it appears here
Extensions are applied to **Enterprise Applications**, because enforcement occurs at the service principal level.

### SC-300 relevance
- **Very low**
- Usually out of scope
- May appear as a “do not choose” option

---

## Manage Section Summary (Exam Lens)

Within **Enterprise Applications → Manage**:

- **All applications** → Core enforcement surface (**very high importance**)
- **Private network connectors** → Hybrid access support (**low–medium**)
- **User settings** → Consent and defaults (**medium**)
- **App launchers** → UX only (**low**)
- **Custom authentication extensions** → Advanced extensibility (**very low**)

The exam focuses on **access control and enforcement**, not UI polish or extensibility.

---

## One-Sentence Closure

In Enterprise Applications, only **All applications, assignments, Conditional Access, and logs** materially affect authentication and authorization; the remaining Manage items support hybrid access, defaults, or extensibility and are rarely central to SC-300 questions.

---

# Enterprise Applications → Security → Conditional Access (SC-300)

---

## What This Page Actually Represents (PlainTalk)

The **Conditional Access** section under an Enterprise Application does **not** create policies.

Instead, it answers one question:

> “Which Conditional Access policies currently apply to this application?”

This page is a **policy impact view**, not a policy configuration surface.

---

## Why This Page Exists (ConnectionDeep)

Conditional Access policies are created at the **tenant level**, but they are **enforced at the Enterprise Application level**.

This page exists to:
- Show enforcement scope
- Troubleshoot access issues
- Validate policy targeting
- Answer “why is access allowed or blocked?”

SC-300 uses this page conceptually in troubleshooting questions.

---

## What You Will See Here

For a selected Enterprise Application, this page shows:

- Conditional Access policies that:
  - Include this application explicitly, OR
  - Apply to “All cloud apps”
- Policy state:
  - On
  - Off
  - Report-only
- Grant controls applied:
  - Require MFA
  - Require compliant device
  - Block access
- Session controls (if configured)

This page does **not** allow editing policies.

---

## How Conditional Access Targets Applications (Critical Exam Logic)

Conditional Access policies target applications by referencing:

- **Cloud apps**
- Which are **Enterprise Applications**

That means:
- Every policy applied to an app is enforced through its Enterprise Application
- App registrations are irrelevant at enforcement time

**SC-300 rule:**
If Conditional Access affects an application, enforcement happens via the Enterprise Application’s service principal.

---

## “All cloud apps” vs “Selected apps” (Exam Trap)

### All cloud apps
- Policy applies to **every Enterprise Application**
- Including Microsoft first-party apps
- Including apps added in the future

### Selected apps
- Policy applies only to explicitly chosen Enterprise Applications

**SC-300 trap:**
“All cloud apps” includes Exchange, SharePoint, Teams, Azure Portal, etc.

This page makes that visible.

---

## Why This Page Matters for Troubleshooting (Very High Exam Value)

When users report:
- “I can’t sign in”
- “I’m being prompted for MFA unexpectedly”
- “Access is blocked only for this app”

Correct troubleshooting flow:
1. Go to **Enterprise Application**
2. Open **Conditional Access**
3. Identify applicable policies
4. Correlate with **Sign-in logs**

The exam expects you to know this flow.

---

## What This Page Does NOT Do (Important)

This page:
- Does NOT create policies
- Does NOT override policies
- Does NOT bypass policies
- Does NOT change policy priority

It is **read-only visibility**.

Any question implying you “configure Conditional Access here” is incorrect.

---

## Common SC-300 Traps Related to This Page

### Trap 1: Thinking Conditional Access is configured per app here
False. Policies are tenant-wide objects.

### Trap 2: Confusing this with Sign-in Logs
This page shows *which policies apply*, not *how they evaluated*.

### Trap 3: Forgetting Microsoft apps are affected
This page proves Microsoft apps are not special.

---

## Mental Model to Lock In

- Conditional Access policies live globally
- Enforcement happens per Enterprise Application
- This page is the enforcement lens

Or simpler:

> Policies are written once, but enforced everywhere.

---

## One-Sentence Exam Anchor

The Conditional Access section under an Enterprise Application shows which tenant-wide Conditional Access policies are enforced against that application and is primarily used for validation and troubleshooting, not configuration.

---

## End of Enterprise Applications → Conditional Access


# Enterprise Applications → Security → Consent and Permissions (UI-Accurate)

This page controls **how consent is governed in the tenant**, not per-app access.
It answers: who can grant consent, under what conditions, and how permissions are categorized.

It does NOT grant access to applications.
It does NOT replace assignments or Conditional Access.

---

## User Consent Settings

### What this section controls (PlainTalk)

User consent settings determine **whether non-admin users are allowed to grant consent to applications** when an app requests permissions.

This governs:
- Self-service app onboarding
- Shadow IT risk
- Whether users can approve OAuth permissions on their own

---

### The Three Options (Exam-Critical)

#### 1. Do not allow user consent
- Only administrators can grant consent
- Users cannot approve any permissions themselves

**Security posture:** strict  
**Exam signal:** high-security environments

---

#### 2. Allow user consent for apps from verified publishers, for selected permissions
- Users can consent only if:
  - The app is from a verified publisher
  - The permissions requested are considered low risk

**Security posture:** balanced  
**Exam signal:** recommended default in many tenants

---

#### 3. Allow user consent for all apps
- Users can consent to any app and any delegated permission

**Security posture:** permissive  
**Exam signal:** common wrong answer in security-focused questions

---

### SC-300 Anchor

User consent settings control **who may approve app permissions**, not who may sign in to apps.

---

## Admin Consent Settings

### What this section controls

Admin consent settings govern **how users request admin approval** when:
- User consent is restricted
- An app requests high-privilege permissions

This does NOT grant consent automatically.
It controls the **workflow**.

---

### Key Components

#### Admin consent requests
- Enables or disables the admin consent request feature
- Allows users to submit approval requests to admins

#### Reviewers
- Specifies which users or groups can approve requests
- Typically Global Admins or Privileged Role Admins

#### Notifications
- Controls who is notified when consent is requested or approved

---

### What this is NOT

Admin consent settings:
- Do NOT assign users to apps
- Do NOT bypass Conditional Access
- Do NOT approve permissions by themselves

They only manage **how approval happens**.

---

### SC-300 Anchor

Admin consent settings define the **approval process**, not the permission outcome.

---

## Permission Classifications

### What this section controls

Permission classifications allow administrators to **label delegated permissions** as:

- Low impact
- Medium impact
- High impact

These labels are then used to:
- Control which permissions users may consent to
- Guide admin consent decisions

---

### Important Clarification

Permission classifications:
- Apply only to **delegated permissions**
- Do NOT apply to application permissions
- Do NOT enforce access
- Are advisory and policy-driven

---

### Why this matters for the exam

SC-300 may test:
- How to restrict user consent without blocking all apps
- How to allow low-risk permissions while blocking high-risk ones

Correct answer almost always involves:
- Permission classifications + restricted user consent

---

## How These Three Sections Work Together

1. **Permission classifications** label permissions by risk
2. **User consent settings** decide what users may approve
3. **Admin consent settings** define how exceptions are approved

None of these:
- Grant app access
- Override assignments
- Override Conditional Access

---

## Common SC-300 Traps (Explicit)

- Confusing consent governance with access control
- Thinking admin consent assigns users
- Forgetting that application permissions always require admin consent
- Forgetting that these settings are tenant-wide

---

## One-Sentence Exam Anchor

The Consent and permissions page governs **who may approve application permissions and how approval is handled**, not who may access applications.

---

## End of Enterprise Applications → Consent and Permissions

# Enterprise Applications → Security → Application Policies (SC-300)

---

## What This Page Actually Is (PlainTalk)

The **Application policies** page is a place where certain **policy objects** can be **assigned to an Enterprise Application (service principal)**.

This page does **not** create policies.
It only **associates existing policy objects** with the application.

These policies affect:
- Token content
- Token behavior
- App-specific authentication behavior

They do NOT directly control:
- Who can sign in
- Whether access is allowed
- MFA or device requirements

Those are Conditional Access concerns.

---

## What Kind of Policies Appear Here

The policies that may appear here include:

- **Claims mapping policies**
- **Token lifetime policies** (largely legacy / deprecated)
- **Other app-scoped identity policies**, depending on tenant configuration

Important:
Not all tenants will show the same policy types.
Some tenants may show none at all.

This variability is one reason this blade has **low exam weight**.

---

## Claims Mapping Policies (The Most Relevant One)

### What a claims mapping policy is

A **claims mapping policy** controls:
- Which claims appear in tokens
- How claims are transformed
- What values are emitted to the application

This affects:
- SAML tokens
- OAuth / OpenID Connect tokens

Example use cases:
- Sending custom attributes to an app
- Renaming claims to match app expectations

---

### Why this is NOT commonly tested on SC-300

Claims mapping is:
- Advanced
- App-specific
- More developer / integration focused

SC-300 focuses on:
- Access control
- Identity governance
- Conditional Access
- User and group assignment

Claims mapping appears, at most, as a **recognition-level concept**.

---

## Token Lifetime Policies (Context Only)

Token lifetime policies:
- Control how long access tokens or refresh tokens are valid
- Are largely deprecated in favor of Conditional Access session controls

They still exist for:
- Backward compatibility
- Specific legacy scenarios

**SC-300 note:**
If token lifetime control is required, the exam almost always expects **Conditional Access session controls**, not application policies.

---

## What This Page Is NOT Used For (Important)

Application policies do NOT:
- Replace Conditional Access
- Override Conditional Access
- Grant or deny access
- Enforce MFA
- Control device requirements

Any question suggesting those actions belong here is incorrect.

---

## Why This Page Exists Under Enterprise Applications

Enterprise Applications are the **enforcement surface** for tokens.

If a policy affects:
- Token structure
- Token content
- App-specific token behavior

It must be attached to the **service principal**, which is why this page lives here.

---

## SC-300 Relevance Summary

- **Very low**
- Know that:
  - Policies can be attached to Enterprise Applications
  - Claims mapping exists
  - Token lifetime policies exist but are legacy
- Do NOT expect configuration-heavy exam questions here

Most SC-300 questions will **not** require you to choose Application policies.

---

## One-Sentence Exam Anchor

Application policies attach advanced token and claims behavior to an Enterprise Application but are not used for access control and have minimal relevance in SC-300 scenarios.

---

## End of Enterprise Applications → Application Policies

# Enterprise Applications → Activity → Sign-in Logs (SC-300)

---

## What These Sign-in Logs Represent (PlainTalk)

The **Sign-in logs** under an **Enterprise Application** show **all authentication attempts made to that specific application** through Microsoft Entra ID.

This is an **application-scoped view** of the same sign-in data that exists at the tenant level.

It answers one precise question:

> “What happened when users tried to sign in to *this application*?”

---

## How This Differs from Global Sign-in Logs (Critical Distinction)

### Global Sign-in Logs
- Show **all sign-ins across the tenant**
- Used for:
  - User-centric investigations
  - Broad Conditional Access analysis
  - Security monitoring

### Enterprise Application Sign-in Logs
- Filtered to **one application**
- Used for:
  - App-specific access failures
  - Conditional Access troubleshooting
  - Consent and token issues

**SC-300 rule:**  
If the question is about *one app misbehaving*, start here.

---

## What You Can See in This View (Exam-Relevant Fields)

Each sign-in entry shows:

- User or service principal
- Authentication method
- Conditional Access policies evaluated
- Conditional Access result (success / failure)
- MFA required or not
- Device state (managed, compliant, join type)
- Sign-in status and error codes
- Client app (browser, mobile, legacy)

This is the **authoritative source** for:
- “Why was access blocked?”
- “Why was MFA triggered?”
- “Why did Conditional Access fail?”

---

## Why SC-300 Loves This View

SC-300 troubleshooting questions often follow this pattern:

> “Users report they cannot access Application X.”

Correct reasoning path:
1. Go to **Enterprise Applications**
2. Select **Application X**
3. Open **Sign-in logs**
4. Identify:
   - Failed Conditional Access
   - Missing assignment
   - Device non-compliance
   - Consent or token errors

The exam expects you to know **where to look**, not just what the error means.

---

## Application vs User Perspective (ConnectionDeep)

- **User-centric question** → Global Sign-in Logs
- **Application-centric question** → Enterprise Application Sign-in Logs

Microsoft does not state this clearly.
The exam assumes you already know it.

---

## Common SC-300 Traps Related to This Page

### Trap 1: Looking in App Registration logs
App Registrations do not show sign-in enforcement.
They define permissions only.

### Trap 2: Assuming Conditional Access failure is configured per app
Policies are global.
Failures are visible per app.

### Trap 3: Confusing Sign-in logs with Audit logs
- Sign-in logs = authentication attempts
- Audit logs = configuration changes

---

## What This Page Does NOT Do

This page:
- Does NOT change policy
- Does NOT fix access
- Does NOT override Conditional Access

It is **diagnostic only**.

---

## SC-300 One-Sentence Anchor

Enterprise Application Sign-in logs are the primary tool for diagnosing why users can or cannot authenticate to a specific application.

---

## End of Enterprise Applications → Sign-in Logs


# Enterprise Applications → Activity (SC-300)

---

## Usage and Insights (Preview)

Usage and insights provides **aggregated, delayed, and opinionated reporting** about application usage and service principal activity.

It is **not authoritative**, **not real-time**, and **not used for troubleshooting**.

**SC-300 relevance:** very low. Know it exists; do not rely on it for access decisions.

---

## Audit Logs

### What this shows

Audit logs under an Enterprise Application record **configuration and administrative changes** made to that application.

Examples:
- Application created or deleted
- Permissions granted or revoked
- Users or groups assigned or removed
- Consent changes
- Policy associations updated

This answers:
> “What changed, who changed it, and when?”

---

### How this differs from sign-in logs

- **Sign-in logs** = authentication and access decisions
- **Audit logs** = configuration changes

They serve different purposes and are not interchangeable.

---

### SC-300 relevance

Medium.

Audit logs are used to:
- Investigate misconfigurations
- Determine cause of access changes
- Track administrative actions

Exam questions often ask **where to look** when access behavior changes unexpectedly.

Correct answer: **Audit logs**.

---

## Provisioning Logs

### What this shows

Provisioning logs track **automated identity lifecycle operations** between Microsoft Entra ID and applications.

Examples:
- User creation in SaaS apps
- Attribute updates
- Group assignment provisioning
- Deprovisioning failures

These logs are specific to **app provisioning**, not sign-in.

---

### When this matters

Provisioning logs are relevant only when:
- Automatic user provisioning is configured
- An application supports SCIM or gallery provisioning

---

### SC-300 relevance

Medium–low.

Know:
- Provisioning logs exist
- They are used to troubleshoot sync failures
- They are not used for authentication troubleshooting

---

## Access Reviews

### What this shows

Access reviews under an Enterprise Application support **periodic review of user or group access** to that application.

Used for:
- Governance
- Least privilege
- Compliance

Reviews can be:
- Manual or automated
- User- or group-based
- Time-bound

---

### SC-300 relevance

Medium.

Access reviews are part of **identity governance**, not daily access control.
Know when to use them conceptually.

---

## Admin Consent Requests

### What this shows

Admin consent requests display **pending and historical requests** from users who attempted to consent to applications but required admin approval.

This ties directly to:
- User consent settings
- Admin consent workflow

---

### SC-300 relevance

Medium.

Know:
- Where admin consent requests appear
- That approval does not assign users or bypass Conditional Access

---

## Bulk Operation Results

### What this shows

Bulk operation results display the outcome of **bulk administrative actions** such as:
- Bulk user assignment
- Bulk removal
- Bulk updates

This is purely operational feedback.

---

### SC-300 relevance

Low.

Know it exists; no deep knowledge required.

---

## Enterprise Applications → Activity Summary (Exam Focus)

- **Authoritative troubleshooting:** Sign-in logs
- **Change tracking:** Audit logs
- **Lifecycle automation:** Provisioning logs
- **Governance:** Access reviews
- **Consent workflow:** Admin consent requests
- **Operations:** Bulk operation results

---

## End of Enterprise Applications → Activity


