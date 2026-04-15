# 403 After Enabling Private Access

## Scenario
Private Endpoint enabled and public access restricted → requests now return HTTP 403.

## What This Means
- You are reaching the service
- The service is rejecting the request
- This is NOT a connectivity issue

## Decision Flow

### Step 1 – Check DNS Resolution
Run:
nslookup [resource].blob.core.windows.net

#### If result is a PUBLIC IP
You are hitting the public endpoint and being blocked by the firewall.

→ Go to:
[DNS Resolution Troubleshooting](#dns-resolution-troubleshooting)

#### If result is a PRIVATE IP (10.x.x.x)
You are hitting the private endpoint correctly.

→ Go to:
[Authentication Troubleshooting](#authentication-troubleshooting)

## DNS Resolution Troubleshooting
<a id="dns-resolution-troubleshooting"></a>

### What’s Happening
Your client is resolving the public endpoint instead of the private endpoint.

### Common Causes
- Missing Private DNS zone (privatelink.*)
- Missing A record
- Private DNS zone not linked to correct VNet
- Missing conditional forwarder (on-prem)
- DNS chain not forwarding to Azure (168.63.129.16)

### Validation Steps

#### 1. Validate Private DNS Zone Exists
- Example:
  privatelink.blob.core.windows.net

#### 2. Validate A Record
- `<resource>.privatelink.blob.core.windows.net → 10.x.x.x`

#### 3. Validate VNet Link
- Must be linked to VNet hosting:
  - DNS server
  - Private Resolver inbound endpoint

#### 4. Validate Conditional Forwarding (On-Prem)
- Forward:
  blob.core.windows.net
- To:
  Azure DNS server or Private Resolver

#### 5. Validate Azure DNS Forwarding
- Ensure forwarding to:
  168.63.129.16

## Authentication Troubleshooting
<a id="authentication-troubleshooting"></a>

### What’s Happening
You are correctly reaching the private endpoint, but access is denied.

### Common Causes
- Missing RBAC permissions
- Incorrect identity (managed identity, user, service principal)
- Invalid SAS token / expired token
- Incorrect connection string
- Storage account / service-level access restrictions

### Validation Steps

#### 1. Validate Identity
- Confirm which identity is being used
- Confirm it matches expected auth method

#### 2. Validate Permissions
- RBAC roles assigned correctly
- Scope includes target resource

#### 3. Validate Token / Credentials
- SAS token valid and not expired
- Connection string correct

#### 4. Validate Access Path
- Ensure application is not mixing:
  - Public endpoint + private auth expectations
  - Cached DNS entries

## Key Takeaways
- 403 = application-level denial, not network failure
- Most common cause is DNS resolving to public endpoint
- Use DNS resolution as the primary decision point
- Anchor-based navigation allows fast branching within a single TSG
