# Consento--DPDP-Consent-Management-Platform

Developing a Consent Management Platform (CMP) compliant with India’s Digital Personal Data Protection (DPDP) Act, 2023- 
The platform will be used by B2B organizations (Data Fiduciaries) to:
- Collect, store, validate, update, renew, and withdraw user consent
- Provide transparency and control to end users (Data Principals)
- Enforce consent in real time across internal systems and third-party processors
- Remain audit-ready and legally compliant at all times
- The system must be production-grade, secure, scalable, and API-first.

Comprehensive Design Document

1. Executive Summary
This document presents a production-grade Consent Management Platform (CMP) designed for strict compliance with India's Digital Personal Data Protection Act, 2023. The platform enables Data Fiduciaries to collect, manage, and enforce consent across their data processing ecosystem while empowering Data Principals with transparency and control.
Core Principles:

Purpose limitation and granular consent
User autonomy and transparency
Real-time enforcement
Immutable audit trails
Multi-tenant architecture
API-first design


2. System Architecture
2.1 Logical Architecture
┌─────────────────────────────────────────────────────────────────┐
│                     API Gateway & Auth Layer                     │
│              (mTLS, OAuth 2.0, API Keys, Rate Limiting)         │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                        Core Services Layer                       │
├──────────────┬──────────────┬──────────────┬───────────────────┤
│   Consent    │  Validation  │ Notification │   Grievance       │
│   Service    │   Service    │   Service    │   Service         │
└──────────────┴──────────────┴──────────────┴───────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                      Data & Storage Layer                        │
├──────────────┬──────────────┬──────────────┬───────────────────┤
│  Consent DB  │  Artifact    │  Audit Log   │  Notification     │
│ (PostgreSQL) │  Store (S3)  │Store (ClickHs)│  Queue (Kafka)   │
└──────────────┴──────────────┴──────────────┴───────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    Integration & UI Layer                        │
├──────────────┬──────────────┬──────────────┬───────────────────┤
│ User Portal  │  Admin/DPO   │  Webhook     │   SDK/Client      │
│   (React)    │  Console     │  Manager     │   Libraries       │
└──────────────┴──────────────┴──────────────┴───────────────────┘
2.2 Service Breakdown
Consent Service

Manages full consent lifecycle (create, update, renew, withdraw)
Generates tamper-proof consent artifacts
Handles consent versioning
Multi-language support

Validation Service

Real-time consent status checks
Purpose-based validation logic
Caching layer for performance (with TTL)
Distributed validation for scale

Notification Service

Event-driven architecture (Kafka consumers)
Multi-channel delivery (email, SMS, push, in-app)
Retry logic with exponential backoff
Delivery tracking and acknowledgment

Grievance Service

Ticket management for data rights requests
SLA tracking and escalation
Secure document exchange
Integration with DPO workflows

Audit Service

Immutable event logging
Compliance reporting
Real-time monitoring
Anomaly detection


3. Core Data Models
3.1 Consent Record
json{
  "consent_id": "uuid",
  "tenant_id": "uuid",
  "data_principal_id": "uuid",
  "consent_version": "integer",
  "status": "enum[active, expired, withdrawn, revoked]",
  "purposes": [
    {
      "purpose_id": "uuid",
      "purpose_code": "string",
      "purpose_name": "string",
      "purpose_description": "string",
      "language": "string",
      "retention_period_days": "integer",
      "data_categories": ["email", "phone", "location"],
      "processing_activities": ["marketing", "analytics"],
      "third_parties": ["processor_id_1", "processor_id_2"],
      "legal_basis": "consent",
      "is_sensitive": "boolean"
    }
  ],
  "consent_method": "enum[web_form, mobile_app, api, physical]",
  "consent_channel": "string",
  "ip_address": "string (hashed)",
  "user_agent": "string",
  "geolocation": "string",
  "consent_text_shown": "string",
  "consent_artifact_url": "string",
  "consent_artifact_hash": "string (SHA-256)",
  "given_at": "timestamp",
  "expires_at": "timestamp",
  "withdrawn_at": "timestamp",
  "renewal_required_at": "timestamp",
  "last_validated_at": "timestamp",
  "metadata": {
    "form_version": "string",
    "consent_request_id": "uuid",
    "parent_consent_id": "uuid (for renewals/updates)"
  },
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
3.2 Consent Artifact (Immutable)
json{
  "artifact_id": "uuid",
  "consent_id": "uuid",
  "tenant_id": "uuid",
  "data_principal_id": "uuid",
  "snapshot": {
    "full_consent_record": "object",
    "privacy_policy_version": "string",
    "privacy_policy_url": "string",
    "terms_version": "string"
  },
  "digital_signature": "string (HMAC or digital signature)",
  "hash": "string (SHA-256 of entire artifact)",
  "timestamp": "timestamp (RFC 3339)",
  "created_at": "timestamp (immutable)"
}
3.3 Purpose Registry
json{
  "purpose_id": "uuid",
  "tenant_id": "uuid",
  "purpose_code": "string (unique per tenant)",
  "purpose_name": {
    "en": "Marketing Communications",
    "hi": "विपणन संचार"
  },
  "purpose_description": {
    "en": "Send promotional emails and offers",
    "hi": "प्रचार ईमेल और ऑफ़र भेजें"
  },
  "is_active": "boolean",
  "requires_explicit_consent": "boolean",
  "default_retention_days": "integer",
  "data_categories_allowed": ["email", "name", "preferences"],
  "legal_basis": "consent",
  "is_sensitive_purpose": "boolean",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
3.4 Data Principal (User)
json{
  "principal_id": "uuid",
  "tenant_id": "uuid",
  "external_user_id": "string (tenant's user ID)",
  "email": "string (encrypted)",
  "phone": "string (encrypted)",
  "preferred_language": "string",
  "communication_preferences": {
    "email_enabled": "boolean",
    "sms_enabled": "boolean",
    "push_enabled": "boolean"
  },
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "last_login_at": "timestamp"
}
3.5 Validation Log
json{
  "validation_id": "uuid",
  "tenant_id": "uuid",
  "consent_id": "uuid",
  "data_principal_id": "uuid",
  "purpose_code": "string",
  "requester_service": "string",
  "validation_result": "enum[granted, denied, expired, not_found]",
  "denial_reason": "string",
  "ip_address": "string",
  "timestamp": "timestamp",
  "response_time_ms": "integer"
}
3.6 Grievance Ticket
json{
  "ticket_id": "uuid",
  "tenant_id": "uuid",
  "data_principal_id": "uuid",
  "ticket_type": "enum[access_request, correction_request, deletion_request, complaint]",
  "status": "enum[open, in_progress, resolved, closed, escalated]",
  "priority": "enum[low, medium, high, critical]",
  "subject": "string",
  "description": "string",
  "assigned_to": "uuid (DPO/admin)",
  "sla_due_date": "timestamp",
  "resolution": "string",
  "attachments": ["url_1", "url_2"],
  "communication_thread": [
    {
      "from": "enum[principal, dpo, system]",
      "message": "string",
      "timestamp": "timestamp"
    }
  ],
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "resolved_at": "timestamp"
}
3.7 Cookie Consent
json{
  "cookie_consent_id": "uuid",
  "tenant_id": "uuid",
  "data_principal_id": "uuid (optional, if logged in)",
  "session_id": "string",
  "preferences": {
    "essential": true,
    "functional": "boolean",
    "analytics": "boolean",
    "marketing": "boolean"
  },
  "banner_version": "string",
  "ip_address": "string (hashed)",
  "user_agent": "string",
  "given_at": "timestamp",
  "expires_at": "timestamp",
  "updated_at": "timestamp"
}

4. API Specifications
4.1 Consent Collection API
POST /api/v1/consents
Request:
json{
  "tenant_id": "uuid",
  "data_principal": {
    "external_user_id": "string",
    "email": "string",
    "phone": "string",
    "preferred_language": "en"
  },
  "purposes": [
    {
      "purpose_code": "MARKETING_EMAIL",
      "granted": true,
      "retention_period_days": 365
    },
    {
      "purpose_code": "ANALYTICS",
      "granted": false
    }
  ],
  "consent_method": "web_form",
  "consent_channel": "website",
  "metadata": {
    "form_version": "v2.1",
    "user_agent": "string",
    "ip_address": "string"
  }
}
Response:
json{
  "consent_id": "uuid",
  "status": "active",
  "purposes_granted": ["MARKETING_EMAIL"],
  "purposes_denied": ["ANALYTICS"],
  "consent_artifact_id": "uuid",
  "consent_receipt_url": "https://...",
  "expires_at": "2025-12-26T00:00:00Z",
  "created_at": "2024-12-26T10:30:00Z"
}
4.2 Consent Validation API
GET /api/v1/consents/validate
Query Parameters:

tenant_id (required)
external_user_id or email (required)
purpose_code (required)

Response:
json{
  "valid": true,
  "consent_id": "uuid",
  "status": "active",
  "purpose_code": "MARKETING_EMAIL",
  "granted_at": "2024-12-26T10:30:00Z",
  "expires_at": "2025-12-26T00:00:00Z",
  "days_until_expiry": 365,
  "validation_id": "uuid",
  "validated_at": "2024-12-26T11:00:00Z"
}
Denial Response:
json{
  "valid": false,
  "reason": "consent_withdrawn",
  "withdrawn_at": "2024-12-20T14:00:00Z",
  "validation_id": "uuid",
  "validated_at": "2024-12-26T11:00:00Z"
}
4.3 Consent Withdrawal API
POST /api/v1/consents/{consent_id}/withdraw
Request:
json{
  "tenant_id": "uuid",
  "withdrawal_reason": "string (optional)",
  "notify_processors": true
}
Response:
json{
  "consent_id": "uuid",
  "status": "withdrawn",
  "withdrawn_at": "2024-12-26T11:30:00Z",
  "processors_notified": ["processor_1", "processor_2"],
  "withdrawal_artifact_id": "uuid"
}
4.4 Consent Update/Renewal API
POST /api/v1/consents/{consent_id}/renew
Request:
json{
  "tenant_id": "uuid",
  "purposes": [
    {
      "purpose_code": "MARKETING_EMAIL",
      "granted": true
    }
  ],
  "policy_version": "v3.0",
  "renewal_reason": "policy_update"
}
Response:
json{
  "new_consent_id": "uuid",
  "parent_consent_id": "uuid",
  "status": "active",
  "consent_version": 2,
  "expires_at": "2025-12-26T00:00:00Z"
}
4.5 Grievance Submission API
POST /api/v1/grievances
Request:
json{
  "tenant_id": "uuid",
  "data_principal_id": "uuid",
  "ticket_type": "deletion_request",
  "subject": "Request to delete my account data",
  "description": "I would like all my personal data deleted from your system",
  "preferred_contact_method": "email"
}
Response:
json{
  "ticket_id": "uuid",
  "ticket_number": "GRV-2024-001234",
  "status": "open",
  "sla_due_date": "2025-01-25T23:59:59Z",
  "created_at": "2024-12-26T12:00:00Z",
  "tracking_url": "https://portal.example.com/tickets/uuid"
}
4.6 Cookie Consent API
POST /api/v1/cookie-consents
Request:
json{
  "tenant_id": "uuid",
  "session_id": "string",
  "data_principal_id": "uuid (optional)",
  "preferences": {
    "essential": true,
    "functional": true,
    "analytics": false,
    "marketing": false
  },
  "banner_version": "v1.2"
}
Response:
json{
  "cookie_consent_id": "uuid",
  "preferences_applied": {
    "essential": true,
    "functional": true,
    "analytics": false,
    "marketing": false
  },
  "expires_at": "2025-12-26T00:00:00Z"
}
```

---

## 5. Key Workflows

### 5.1 Consent Collection Flow
```
1. Data Fiduciary → CMP: Request consent form
2. CMP → Data Principal: Display consent request
   - Show purpose(s) in user's language
   - Display clear descriptions
   - Show retention periods
   - List third parties (if any)
   - No pre-checked boxes
   - Each purpose separately selectable

3. Data Principal → CMP: Submit consent choices
4. CMP:
   a. Validate request structure
   b. Create consent record
   c. Generate consent artifact
   d. Calculate artifact hash
   e. Store artifact immutably
   f. Store consent record in DB
   g. Trigger notification event

5. CMP → Data Principal: Send consent receipt
6. CMP → Data Fiduciary: Return consent_id and status
7. CMP → Processors (if applicable): Notify consent granted
```

### 5.2 Real-Time Validation Flow
```
1. Data Fiduciary/Processor → CMP: Validate consent
   - Parameters: user_id, purpose_code, tenant_id

2. CMP:
   a. Check cache (Redis, TTL: 60s)
   b. If cache miss → Query consent DB
   c. Validate:
      - Consent exists
      - Status = active
      - Purpose matches
      - Not expired
      - Not withdrawn
   d. Log validation attempt
   e. Update cache

3. CMP → Requester: Return validation result
   - valid: true/false
   - reason (if denied)
   - expiry information
```

### 5.3 Consent Withdrawal Flow
```
1. Data Principal → CMP: Initiate withdrawal
   - Via user portal or API

2. CMP:
   a. Verify user identity
   b. Load consent record
   c. Update status to "withdrawn"
   d. Record withdrawal timestamp
   e. Create withdrawal artifact
   f. Trigger withdrawal event
   g. Invalidate all caches

3. CMP → Data Principal: Confirm withdrawal

4. Event System:
   a. Identify all dependent systems/processors
   b. Send webhook notifications
   c. Track acknowledgments
   d. Retry failed deliveries (3 attempts)
   e. Escalate if no acknowledgment

5. CMP → Data Fiduciary: Alert withdrawal
6. CMP → Processors: Alert to cease processing
7. Audit Service: Log complete withdrawal chain
```

### 5.4 Consent Renewal Flow
```
1. CMP Scheduler: Detect upcoming expiry
   - 30 days before expiration

2. CMP → Data Principal: Send renewal reminder
   - Email/SMS with renewal link
   - Show current consent details

3. Data Principal → CMP: Confirm renewal

4. CMP:
   a. Create new consent record (version++)
   b. Link to parent consent
   c. Generate new artifact
   d. Maintain consent history
   e. Update expiry date

5. CMP → Data Principal: Send updated receipt
6. CMP → Data Fiduciary: Notify renewal completed

If no response by expiry:
7. CMP: Auto-expire consent
8. CMP: Pause processing permissions
9. CMP → Systems: Send expiry alerts
```

### 5.5 Grievance Management Flow
```
1. Data Principal → CMP: Submit grievance
   - Type: access/correction/deletion/complaint

2. CMP:
   a. Create ticket with unique ID
   b. Calculate SLA due date (30 days from DPDP)
   c. Assign to DPO queue
   d. Send acknowledgment to principal

3. DPO → CMP: Review ticket
   a. Investigate request
   b. Gather required data
   c. Prepare response
   d. Update ticket status

4. CMP → Data Principal: Deliver resolution
   - Secure delivery
   - Allow response/escalation

5. Escalation (if SLA breach imminent):
   - Day 20: Escalate to senior DPO
   - Day 28: Alert compliance team
   - Day 30: Flag as overdue

6. Audit Service: Log entire interaction chain
```

---

## 6. User Interface Design

### 6.1 User Dashboard (Data Principal Portal)

**Home Screen**
- Active consents count
- Pending renewals
- Recent activity
- Quick actions (withdraw, update preferences)

**My Consents Tab**
- List view with filters (active, expired, withdrawn)
- Each consent shows:
  - Purpose name
  - Company name
  - Date granted
  - Expiry date
  - Status badge
  - Actions: View details, Withdraw, Download receipt

**Consent Details View**
- Full consent information
- Purpose descriptions
- Data categories being processed
- Third parties with access
- Retention period
- Consent history/versions
- Download options (PDF, JSON)

**Cookie Preferences**
- Category toggles (essential locked to ON)
- Category descriptions
- Detailed cookie list per category
- Save preferences button
- Last updated timestamp

**Data Rights Requests**
- Submit new request form
- Track existing requests
- View request history
- Download provided data (for access requests)

**Grievances**
- Submit complaint
- View ticket status
- Communication thread
- Upload supporting documents

### 6.2 Admin/DPO Console

**Dashboard**
- Total consents (active, expired, withdrawn)
- Consent trends (granted vs denied)
- Expiring soon alerts
- Compliance score
- Pending grievances
- SLA breach warnings

**Consent Management**
- Search and filter consents
- Bulk operations (export, renewal campaigns)
- Anomaly detection alerts
- Consent source breakdown

**Purpose Registry**
- Create/edit purposes
- Multi-language management
- Activation/deactivation
- Usage analytics per purpose

**Grievance Queue**
- Ticket list with filters
- SLA indicators (green/yellow/red)
- Assignment and routing
- Resolution workflows
- Template responses

**Audit & Compliance**
- Validation logs viewer
- Consent artifact verification
- Compliance reports
- Anomaly alerts
- Export for audits

**Notification Center**
- Configure notification templates
- Delivery status tracking
- Failed delivery management
- Retry queue

**Settings**
- Tenant configuration
- Integration management (webhooks, APIs)
- User/role management
- Branding and customization

---

## 7. Notification & Alert System

### 7.1 Architecture
```
Event Source → Kafka Topic → Notification Service → Delivery Channels
                    ↓
              Dead Letter Queue (DLQ)
                    ↓
              Retry Scheduler
```

### 7.2 Event Types

**User-Facing Events**
- `consent.granted` → Consent receipt
- `consent.withdrawn` → Withdrawal confirmation
- `consent.expired` → Expiry notification
- `consent.renewal_required` → Renewal reminder (30/15/7 days)
- `consent.updated` → Update confirmation
- `grievance.created` → Ticket acknowledgment
- `grievance.updated` → Status change notification
- `grievance.resolved` → Resolution delivery

**System Events**
- `consent.withdrawn` → Alert all processors
- `consent.expired` → Alert data fiduciary
- `consent.validation_failed` → Alert security team
- `consent.anomaly_detected` → Alert DPO
- `grievance.sla_warning` → Alert assigned DPO
- `grievance.sla_breach` → Escalation alert

### 7.3 Delivery Mechanism

**Multi-Channel Priority**
1. Primary channel (per user preference)
2. Fallback channel (after 1 hour)
3. Final fallback (email to registered address)

**Retry Logic**
- Attempt 1: Immediate
- Attempt 2: 5 minutes
- Attempt 3: 30 minutes
- After 3 failures → Move to DLQ
- Manual review and retry

**Acknowledgment Tracking**
- Email: Track opens and clicks
- SMS: Delivery receipts
- Push: Delivery confirmation
- Webhook: HTTP 200 response
- Store all acknowledgment data for audit

### 7.4 Template Management

Templates support:
- Multi-language (based on user preference)
- Variable substitution
- HTML and plain text versions
- Brand customization per tenant
- Version control

---

## 8. Security & Compliance

### 8.1 Security Measures

**Data Protection**
- Encryption at rest: AES-256 for databases
- Encryption in transit: TLS 1.3 minimum
- Field-level encryption for PII (email, phone)
- Key rotation every 90 days
- HSM for key management

**Access Control**
- Role-Based Access Control (RBAC)
- Multi-factor authentication for admin users
- API key rotation policy
- OAuth 2.0 for user authentication
- IP whitelisting for sensitive operations

**Audit Logging**
- Immutable logs in append-only storage
- Cryptographic integrity (hash chains)
- No log deletion (retention per compliance)
- Real-time log analysis
- SIEM integration

**API Security**
- Rate limiting (per tenant, per endpoint)
- Request signing for validation APIs
- mTLS for processor integrations
- OWASP API Security Top 10 compliance
- DDoS protection

### 8.2 DPDP Compliance Checklist

| DPDP Requirement | Implementation |
|-----------------|----------------|
| **Sec 6: Valid Consent** | Explicit opt-in, no pre-checked boxes, purpose-specific |
| **Sec 6(2): Clear & Plain Language** | Multi-language support, simple descriptions |
| **Sec 6(3): Separate Consent** | Unbundled consent per purpose, individual toggles |
| **Sec 6(4): Consent for Each Purpose** | Granular purpose registry, separate validations |
| **Sec 7: Proof of Consent** | Immutable artifacts, digital signatures, tamper-proof storage |
| **Sec 8: Consent Management** | Full lifecycle APIs, user dashboard, withdrawal support |
| **Sec 9: Right to Withdraw** | One-click withdrawal, immediate enforcement, no penalty |
| **Sec 10: Purpose Limitation** | Purpose validation on every data access, strict enforcement |
| **Sec 11: Data Accuracy** | Correction workflows, grievance system |
| **Sec 12: Data Retention** | Auto-expiry based on retention periods, purge workflows |
| **Sec 13: Data Erasure** | Deletion request handling, verification of erasure |
| **Sec 14: Grievance Redressal** | 30-day SLA, DPO assignment, secure communication |
| **Sec 31-34: Transparency** | Consent receipts, dashboard, audit logs, downloadable records |

### 8.3 Data Minimization

- Collect only data necessary for consent management
- Pseudonymization where possible (hashed IPs)
- No unnecessary metadata collection
- Automatic purging of expired/withdrawn consents (after legal retention period)
- Regular data inventory audits

---

## 9. Technical Implementation Details

### 9.1 Technology Stack Recommendations

**Backend Services**
- Language: Go or Java (Spring Boot) for high performance
- API Framework: REST with OpenAPI 3.0 specs
- Message Queue: Apache Kafka for event streaming
- Cache: Redis for validation caching
- Search: Elasticsearch for logs and analytics

**Data Storage**
- Primary DB: PostgreSQL (ACID compliance, JSONB support)
- Artifact Store: S3-compatible object storage (immutability)
- Audit Logs: ClickHouse (time-series, append-only)
- Cache: Redis Cluster (high availability)

**Frontend**
- User Portal: React with TypeScript
- Admin Console: React with TypeScript
- UI Framework: Tailwind CSS, shadcn/ui components
- State Management: Redux Toolkit or Zustand
- Accessibility: WCAG 2.1 AA compliance

**Infrastructure**
- Container Orchestration: Kubernetes
- Service Mesh: Istio (for mTLS, observability)
- CI/CD: GitLab CI or GitHub Actions
- Monitoring: Prometheus, Grafana
- Logging: ELK Stack or Loki
- APM: Datadog or New Relic

### 9.2 Database Schema Design

**Key Tables**
- `tenants`: Multi-tenant configuration
- `data_principals`: User records (encrypted PII)
- `purposes`: Purpose registry
- `consents`: Main consent records
- `consent_history`: Versioning and audit trail
- `consent_artifacts`: Metadata (actual files in object storage)
- `validation_logs`: All validation attempts
- `grievances`: Ticket management
- `notifications`: Notification queue and status
- `webhook_configs`: Processor webhook endpoints
- `audit_events`: Comprehensive audit trail

**Indexes**
- `consents(data_principal_id, status, expires_at)`
- `consents(tenant_id, status, created_at)`
- `validation_logs(consent_id, timestamp)`
- `grievances(tenant_id, status, sla_due_date)`

**Partitioning**
- `validation_logs`: Partitioned by month
- `audit_events`: Partitioned by month
- Hot data retention: 12 months
- Cold storage: 7 years (compliance)

### 9.3 Consent Artifact Integrity

**Generation Process**
```
1. Collect consent data
2. Create JSON snapshot
3. Add timestamp (RFC 3339, UTC)
4. Calculate SHA-256 hash of snapshot
5. Sign with tenant private key (optional)
6. Store in immutable storage
7. Store hash + metadata in DB
```

**Verification Process**
```
1. Retrieve artifact from storage
2. Recalculate SHA-256 hash
3. Compare with stored hash
4. Verify digital signature (if present)
5. Return verification status
```

### 9.4 Caching Strategy

**Validation Cache**
- Key: `{tenant_id}:{user_id}:{purpose_code}`
- TTL: 60 seconds
- Invalidate on: withdrawal, update, expiry
- Cache warming for high-traffic tenants

**Purpose Cache**
- Key: `{tenant_id}:purposes`
- TTL: 1 hour
- Invalidate on: purpose update

### 9.5 Multi-Tenancy Design

**Data Isolation**
- Tenant ID in every table as partition key
- Row-level security policies in PostgreSQL
- Separate encryption keys per tenant
- Isolated webhook configurations

**Resource Limits**
- API rate limits per tenant
- Storage quotas
- Concurrent connection limits
- Custom SLAs per tier

---

## 10. Deployment & Operations

### 10.1 Deployment Architecture
```
                    ┌─────────────────┐
                    │   Load Balancer │
                    │   (AWS ALB/GCP) │
                    └────────┬────────┘
                             │
            ┌────────────────┼────────────────┐
            │                │                │
    ┌───────▼──────┐ ┌──────▼──────┐ ┌──────▼──────┐
    │  API Gateway │ │ API Gateway │ │ API Gateway │
    │    (Pod)     │ │    (Pod)    │ │    (Pod)    │
    └───────┬──────┘ └──────┬──────┘ └──────┬──────┘
            │                │                │
            └────────────────┼────────────────┘
                             │
                    ┌────────▼─────────┐
                    │  Service Mesh    │
                    │  (Istio/Linkerd) │
                    └────────┬─────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼──────┐    ┌───────▼──────┐    ┌───────▼──────┐
│   Consent    │    │  Validation  │    │ Notification │
│   Service    │    │   Service    │    │   Service    │
└──────────────┘    └──────────────┘    └──────────────┘
High Availability

Minimum 3 replicas per service
Multi-zone deployment
Active-active configuration
Auto-scaling based on load
Health checks and circuit breakers

10.2 Monitoring & Observability
Key Metrics

Consent grant rate
Validation latency (p50, p95, p99)
API error rates
Cache hit ratio
Notification delivery rate
Grievance resolution time
SLA compliance rate

Alerts

API latency > 500ms
Error rate > 1%
Cache hit ratio < 80%
Notification delivery < 95%
SLA breach imminent
Unusual consent withdrawal spike
Security anomalies

10.3 Disaster Recovery
Backup Strategy

Database: Continuous replication, daily snapshots
Artifact Storage: Cross-region replication
RPO: 15 minutes
RTO: 1 hour

Recovery Procedures

Automated failover for databases
Continue19:23
Blue-green deployment for services
Regular DR drills (quarterly)
Documented runbooks


11. Integration Patterns
11.1 Webhook Integration for Processors
Registration
jsonPOST /api/v1/webhooks
{
  "tenant_id": "uuid",
  "processor_id": "string",
  "endpoint_url": "https://processor.example.com/consent-webhook",
  "events": ["consent.withdrawn", "consent.expired"],
  "secret": "string (for signature verification)",
  "retry_policy": {
    "max_attempts": 3,
    "backoff_seconds": [60, 300, 900]
  }
}
Webhook Payload
json{
  "event_id": "uuid",
  "event_type": "consent.withdrawn",
  "timestamp": "2024-12-26T12:00:00Z",
  "tenant_id": "uuid",
  "data": {
    "consent_id": "uuid",
    "data_principal_id": "uuid",
    "external_user_id": "string",
    "purpose_codes": ["MARKETING_EMAIL"],
    "withdrawn_at": "2024-12-26T12:00:00Z"
  },
  "signature": "HMAC-SHA256 signature"
}
11.2 SDK Support
JavaScript SDK
javascriptimport ConsentSDK from '@consent-platform/js-sdk';

const sdk = new ConsentSDK({
  tenantId: 'your-tenant-id',
  apiKey: 'your-api-key'
});

// Collect consent
const consent = await sdk.consent.create({
  userId: 'user-123',
  purposes: [
    { code: 'MARKETING_EMAIL', granted: true }
  ]
});

// Validate consent
const isValid = await sdk.consent.validate({
  userId: 'user-123',
  purposeCode: 'MARKETING_EMAIL'
});
11.3 Event-Driven Integration
Kafka Topics

consent.granted
consent.withdrawn
consent.expired
consent.renewed
grievance.created
grievance.resolved

Consumers can subscribe to relevant topics for real-time processing.

12. Cookie Consent Management
12.1 Cookie Banner Component
Features

Non-intrusive overlay (WCAG compliant)
Clear categorization
Essential cookies explanation
Accept all / Reject all / Customize buttons
Link to privacy policy
Persistent across pages until choice made

Categories

Essential (Always active, locked)

Session management
Security
Load balancing


Functional

User preferences
Language selection
Chat support


Analytics

Google Analytics
Heatmaps
Performance monitoring


Marketing

Ad targeting
Social media pixels
Retargeting



12.2 Script Blocking Mechanism
Implementation
javascript// Before consent
<script type="text/plain" data-category="analytics">
  // GA code
</script>

// After consent granted
<script type="text/javascript">
  // GA code executes
</script>
Dynamic Script Injection

Monitor consent changes
Inject/remove scripts in real-time
Clear cookies on withdrawal
No page reload required

12.3 Cookie Audit
Automatic Cookie Scanner

Detect all cookies on domain
Categorize based on patterns
Flag uncategorized cookies
Alert on new cookies
Generate compliance report


13. Assumptions & Edge Cases
13.1 Assumptions

Data Fiduciaries have legal basis to request consent
Users have verified email/phone for notifications
Third-party processors have webhook endpoints
Network connectivity for real-time validation
Users understand consent implications (supported by clear language)
Tenant configurations are validated before activation
Email/SMS delivery is eventual (handle async)

13.2 Edge Cases & Handling
Edge CaseHandling StrategyUser withdraws consent during active processingImmediate flag, allow completion of in-flight transaction, block new transactionsValidation API unavailableFail-safe to deny (or cached value with TTL warning)Consent expires during sessionReal-time validation on each sensitive action, not just session startUser deletes accountCascade withdrawal + erasure request, maintain legal minimum audit trailMultiple simultaneous consent updatesOptimistic locking, last-write-wins with conflict detectionNotification delivery failureRetry logic, escalate to manual review, don't block consent flowCookie consent for anonymous usersSession-based consent, convert to user consent on loginPurpose definition changesRequire fresh consent, notify all affected usersThird-party processor non-responsiveLog violation, escalate to DPO, consider suspensionBulk consent migrationStaged rollout, verification phase, fallback to legacy systemTime zone handlingAll timestamps in UTC, display in user's timezone in UILanguage not supportedFallback to English, flag for manual translationMinor attempting consentAge verification gate, parental consent workflowLegal hold on data deletionFlag in grievance system, separate retention policy, audit trail
13.3 Special Scenarios
Consent for Minors

Age verification required
Parental consent mechanism
Separate workflows
Enhanced privacy protections

Emergency Data Access

Override mechanism (with DPO approval)
Comprehensive logging
Post-event notification to user
Regular audit of usage

Data Breach Response

Immediate notification triggers
Consent status flagged
Enhanced monitoring
Transparent communication


14. Compliance Reporting
14.1 Standard Reports
Daily Reports

New consents granted/denied
Withdrawals processed
Validations performed
Failed notifications

Weekly Reports

Consent trends
Purpose popularity
Expiry projections
Grievance status

Monthly Reports

Compliance score
SLA adherence
Audit findings
Processor compliance

Quarterly Reports

Comprehensive compliance audit
Risk assessment
Improvement recommendations
Executive summary

14.2 Audit Exports
Available Formats

CSV (for analysis)
JSON (for integration)
PDF (for legal review)

Export Scopes

All consents for a user
All validations for a purpose
Complete audit trail for date range
Grievance resolution history


15. Future Enhancements
15.1 Phase 2 Features

AI-Powered Consent Analytics

Predict withdrawal likelihood
Optimize consent request timing
Detect anomalous patterns


Blockchain Integration

Immutable consent ledger
Cross-organization consent verification
Decentralized audit trail


Consent Preferences Hub

Cross-platform consent management
Universal consent ID
Industry-wide interoperability


Advanced Anomaly Detection

ML-based pattern recognition
Real-time fraud detection
Automated compliance checks


Voice-Based Consent

Voice recording and verification
Speech-to-text transcription
Biometric authentication



15.2 Scalability Roadmap
Year 1: 10M consents, 1K tenants
Year 2: 100M consents, 10K tenants
Year 3: 1B consents, 100K tenants
Technical Scaling

Horizontal scaling of all services
Database sharding by tenant
CDN for static assets
Edge computing for validation
Global data centers


16. Success Metrics
16.1 Platform Health

API Uptime: 99.95%
Validation Latency p99: < 100ms
Notification Delivery Rate: > 98%
Cache Hit Ratio: > 90%

16.2 Compliance Metrics

SLA Adherence: > 95%
Audit Findings: Zero critical
Consent Validity Rate: > 99%
Zero data breaches

16.3 User Satisfaction

User Portal NPS: > 70
Withdrawal Success Rate: 100%
Grievance Resolution Rate: > 95%
Average Resolution Time: < 20 days


17. Conclusion
This Consent Management Platform provides a comprehensive, DPDP-compliant solution for managing the entire consent lifecycle. The architecture prioritizes:

User Empowerment: Complete transparency and control
Legal Compliance: Strict adherence to DPDP Act, 2023
Technical Excellence: Scalable, secure, and performant
Operational Efficiency: Automated workflows, clear SLAs
Auditability: Immutable logs, comprehensive reporting

The platform is designed for production deployment and can scale to support thousands of tenants and billions of consent records while maintaining sub-second validation latency and complete audit trails.
