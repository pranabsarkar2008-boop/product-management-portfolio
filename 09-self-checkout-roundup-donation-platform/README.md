# Self-Checkout Round-Up Donation & Charitable Giving Platform

![Domain](https://img.shields.io/badge/Domain-Retail%20FinTech-blue)
![Technology](https://img.shields.io/badge/Technology-Self%20Checkout-purple)
![Product](https://img.shields.io/badge/Product-Donation%20Platform-green)
![Impact](https://img.shields.io/badge/Social%20Impact-%24100K%20Collected-success)
![Role](https://img.shields.io/badge/Role-Senior%20Product%20Manager-orange)

## 1. Project Overview

| Parameter | Details |
|---|---|
| Organization | Techblocks |
| Client | North American Retail Client |
| Role | Senior Product Manager |
| Project | Self-Checkout Round-Up and Donation Platform |
| Business Domain | Retail Technology, FinTech and Corporate Social Responsibility |
| Deployment | Enterprise-wide Retail Store Network |
| Customer Channel | Self-Checkout (SCO) |
| Donation Model | Voluntary Transaction Round-Up |
| Beneficiaries | Orphaned Children and Children Receiving Hospital Care |
| Campaign Management | Configurable Schedule, Geography and Store Selection |
| Customer Recognition | Donation Certificate / Acknowledgment |
| Actual Business Impact | $100,000 in Charitable Donations Collected |

## 2. Executive Summary

As part of an enterprise retail Self-Checkout transformation initiative, I worked on introducing a voluntary Round-Up and Donate capability across the retail store network.

The initiative enabled customers to make small charitable contributions during their regular shopping transactions by rounding up their final purchase amount to the next whole dollar.

The collected donations supported charitable initiatives focused on providing meaningful gifts to orphaned children and children receiving hospital care.

For example, if a customer's purchase total was $9.65, the Self-Checkout application displayed an optional donation prompt requesting customer consent to round up the payable amount to $10.00.

The additional $0.35 was recorded as a charitable contribution rather than merchandise revenue.

The solution included:

- Automated round-up amount calculation.
- Customer-facing NGO campaign imagery.
- Explicit customer consent.
- Optional charitable contributions.
- Separate donation accounting.
- Donation acknowledgment or certificate issuance.
- Configurable campaign scheduling.
- Geographical and store-level campaign targeting.
- Enterprise-wide Self-Checkout deployment.
- Donation collection reporting.

The initiative successfully collected $100,000 in charitable donations.

## 3. Business Problem

Traditional charitable fundraising frequently depends on separate donation drives, manual contributions or dedicated fundraising activities.

Enterprise retailers have an opportunity to integrate voluntary charitable giving into existing customer shopping journeys without creating unnecessary transaction friction.

### Key Challenges

- Limited customer access to convenient donation opportunities.
- Dependence on separate fundraising campaigns.
- Manual donation collection processes.
- Limited campaign scheduling flexibility.
- Difficulty targeting campaigns by geography and store.
- Lack of customer-facing charitable campaign information.
- Need for transparent donation accounting.
- Need for explicit customer consent.
- Potential checkout friction.
- Financial reconciliation complexity.

## 4. Product Vision

Create a scalable charitable giving platform integrated into the Self-Checkout experience that enables customers to support meaningful social causes through small, voluntary donations.

### Product Objectives

- Make charitable giving convenient.
- Support children in need.
- Enable micro-donations through purchase round-up.
- Provide transparent customer communication.
- Obtain explicit customer consent.
- Enable authorized campaign scheduling.
- Support location-specific charitable campaigns.
- Maintain accurate donation accounting.
- Provide customer acknowledgment.
- Minimize disruption to the checkout journey.
- Strengthen the retailer's social responsibility initiatives.

## 5. My Role & Responsibilities

As a Senior Product Manager, I worked on translating the charitable giving initiative into a customer-facing Self-Checkout product capability.

My contribution included:

- Understanding the charitable campaign objectives.
- Defining the Round-Up and Donate customer journey.
- Establishing donation calculation requirements.
- Defining customer consent requirements.
- Working with UI/UX teams to finalize the donation prompt.
- Defining NGO thumbnail and campaign imagery requirements.
- Aligning customer interaction and donation acceptance flows.
- Defining the customer decline journey.
- Establishing campaign scheduling requirements.
- Defining geographical campaign targeting.
- Supporting location and store-level campaign configuration.
- Aligning donation treatment with finance and compliance requirements.
- Defining donation acknowledgment requirements.
- Supporting cross-functional delivery.
- Aligning enterprise-wide rollout requirements.
- Focusing on charitable collection and customer experience outcomes.

My role was to connect social impact objectives, customer experience, business requirements and technical delivery.

## 6. Application Landscape & Integration Responsibilities

| Business Function | Application Name | Integration Purpose |
|---|---|---|
| Self-Checkout | SCO Application | Displays donation prompt and captures customer consent |
| Campaign Content Management | Contentstack | Reference for NGO imagery, campaign descriptions and customer-facing content |
| Campaign Scheduling | Campaign Administration Portal | Configures campaign dates, duration and store eligibility |
| Retail Merchandise Management | Oracle RMS 12 | Reference for store and retail merchandise master information |
| Sales Tax Calculation | Vertex | Reference for separating merchandise tax calculation from eligible charitable contributions |
| Payment Authorization | Chase Payment Gateway | Reference for processing final payable transaction amount |
| Retail Sales Audit | Oracle ReSA | Reference for recording and auditing purchase and donation transactions |
| Financial Accounting | Oracle Finance | Reference for donation accounting and financial reconciliation |
| Enterprise Integration | TIBCO | Reference for campaign and transaction data exchange |
| Transactional Email | SendGrid | Reference for delivering digital donation acknowledgments |
| Business Intelligence | Power BI | Reference for donation performance dashboards |
| Operational Monitoring | Grafana | Reference for application and integration monitoring |
| UI/UX Design | Figma | Reference for customer interaction design and prototyping |
| Agile Delivery | Jira / Confluence | Product backlog, requirements and delivery documentation |

The Self-Checkout donation capability is the confirmed project scope.

Supporting applications are enterprise technology references. Exact vendor configurations and production integration mappings are not disclosed.

## 7. Round-Up Donation Business Logic

The donation amount is calculated as the difference between the final purchase total and the next whole dollar.

For a purchase total already equal to a whole dollar, the round-up donation is zero.

### Formula

Donation Amount = Next Whole Dollar - Final Purchase Total

Final Payable Amount = Purchase Total + Accepted Donation Amount

The donation is added only after the customer provides consent.

### Practical Examples

| Purchase Total | Rounded Amount | Optional Donation |
|---:|---:|---:|
| $9.65 | $10.00 | $0.35 |
| $24.10 | $25.00 | $0.90 |
| $49.75 | $50.00 | $0.25 |
| $78.99 | $79.00 | $0.01 |
| $100.00 | $100.00 | $0.00 |
| $149.50 | $150.00 | $0.50 |

### Financial Treatment

Under the implemented business requirements, the charitable contribution was treated as a separate non-taxable donation rather than a merchandise sale.

Applicable merchandise taxes are calculated before determining the round-up amount.

The customer donation must not increase the taxable merchandise subtotal.

Actual tax treatment must follow approved finance and jurisdiction-specific compliance requirements.

## 8. High-Level System Architecture

```mermaid
flowchart TD

    A["Customer Scans Products (Self-Checkout)"]

    A --> B["Calculate Purchase Total"]

    B --> C["Applicable Sales Tax (Vertex)"]

    C --> D["Final Purchase Amount"]

    E["Campaign Administration Portal"] --> F["Schedule and Store Eligibility"]

    G["Campaign Content Management (Contentstack)"] --> F

    F --> H["Donation Campaign Validation"]

    D --> H

    H --> I{"Active Campaign and Round-Up Available?"}

    I -->|No| J["Standard Checkout"]

    I -->|Yes| K["Calculate Round-Up Donation"]

    K --> L["Display NGO Thumbnail and Donation Prompt"]

    L --> M{"Customer Consent?"}

    M -->|No| J

    M -->|Yes| N["Add Separate Donation Line"]

    N --> O["Final Payment Amount"]

    J --> O

    O --> P["Payment Authorization (Chase)"]

    P --> Q{"Payment Successful?"}

    Q -->|No| R["Payment Recovery - No Donation Recorded"]

    Q -->|Yes| S["Complete Transaction"]

    S --> T["Sales Audit (Oracle ReSA)"]

    T --> U["Donation Accounting (Oracle Finance)"]

    S --> V["Donation Acknowledgment - If Accepted"]

    U --> W["Donation Analytics (Power BI)"]
```

This architecture is independently reconstructed for professional portfolio demonstration.

## 9. End-to-End Customer Journey

1. Customer scans products at Self-Checkout.
2. The application calculates the purchase total, including applicable tax.
3. The system checks whether a donation campaign is active for the store.
4. The round-up donation amount is calculated.
5. The customer sees an NGO thumbnail and campaign message.
6. The application requests voluntary customer consent.
7. The customer accepts or declines the donation.
8. If accepted, the donation is added as a separate transaction line.
9. The customer reviews the final payable amount.
10. Payment is processed.
11. The completed transaction records the charitable contribution.
12. The customer receives a donation acknowledgment.
13. Donation information is available for financial reconciliation.
14. Authorized stakeholders monitor campaign performance.

## 10. UI/UX Design & Customer Interaction

### Product Management Contribution

I collaborated with the UI/UX team to finalize the donation experience within the existing Self-Checkout journey.

The objective was to create an emotionally meaningful but transparent and completely voluntary interaction.

### UI/UX Requirements

| Component | Requirement |
|---|---|
| NGO Thumbnail | Display approved charitable campaign imagery |
| Campaign Headline | Communicate the social cause |
| Campaign Description | Explain how the donation supports children |
| Purchase Amount | Display the current payable purchase amount |
| Donation Amount | Clearly display the proposed contribution |
| Rounded Total | Display the new total payable amount |
| Accept Button | Obtain explicit donation consent |
| Decline Button | Allow checkout without donating |
| Confirmation Message | Acknowledge the contribution |
| Accessibility | Support readable text, clear contrast and accessible controls |
| Payment Confirmation | Issue acknowledgment after successful transaction |

### Illustrative UI Wireframe

```text
------------------------------------------------

             BRING BACK THEIR SMILE

                 [NGO THUMBNAIL]

   Help provide meaningful gifts to children
                    in need.

   Your purchase total:              $9.65

   Would you like to round up your purchase
   and donate 35 cents?

   Your donation:                    $0.35
   New total:                       $10.00

   [ YES, DONATE $0.35 ]   [ NO, THANK YOU ]

------------------------------------------------
```

### Customer Experience Principles

- Donation must be voluntary.
- No preselected donation consent.
- No hidden charges.
- Clear communication of the donation amount.
- Easy acceptance and decline options.
- No penalty or unnecessary friction for declining.
- No misleading claims about charitable beneficiaries.
- Use approved imagery that respects the dignity and privacy of children.
- Maintain a fast Self-Checkout experience.

## 11. Campaign Administration & Scheduling

One of the important product capabilities was enabling authorized business teams to configure when and where charitable campaigns should run.

Rather than permanently displaying a donation prompt across every location, the platform supported configurable campaign scheduling and geographical targeting.

### Campaign Configuration Requirements

| Configuration | Business Purpose |
|---|---|
| Campaign Name | Identify the charitable initiative |
| NGO Name | Identify the beneficiary organization |
| Campaign Description | Explain the supported cause |
| Campaign Thumbnail | Display approved NGO imagery |
| Start Date | Determine campaign activation |
| End Date | Determine campaign expiration |
| Start Time | Configure applicable start time |
| End Time | Configure applicable end time |
| Country / Market | Define eligible markets |
| Region | Define geographical eligibility |
| Store Location | Select participating stores |
| Channel | Configure eligible checkout channel |
| Campaign Status | Enable or disable the campaign |
| Donation Method | Configure round-up donation |
| Approval Status | Control authorized campaign publication |
| Acknowledgment Template | Configure customer donation acknowledgment |

### Illustrative Campaign Configuration

| Parameter | Example |
|---|---|
| Campaign ID | DEMO-CSR-001 |
| Campaign Name | Bring Back Their Smile |
| Beneficiary | Approved Children's Charity |
| Channel | Self-Checkout |
| Market | Configured Retail Market |
| Region | Selected Regions |
| Participating Stores | Configured Store List |
| Start Date | December 1 |
| End Date | December 31 |
| Donation Type | Round-Up |
| Customer Consent | Mandatory |
| Campaign Status | Active |

This example uses synthetic campaign configuration information.

## 12. Campaign Management Workflow

```mermaid
flowchart TD

    A["Authorized CSR or Marketing Team"]

    A --> B["Create Donation Campaign"]

    B --> C["Configure NGO and Campaign Content"]

    C --> D["Campaign Content (Contentstack - Reference)"]

    B --> E["Configure Start and End Schedule"]

    B --> F["Configure Market, Region and Store Eligibility"]

    D --> G["Campaign Approval"]

    E --> G

    F --> G

    G --> H["Publish Approved Campaign"]

    H --> I["Campaign Configuration Available to SCO"]

    I --> J{"Campaign Active for Store?"}

    J -->|Yes| K["Display Eligible Donation Prompt"]

    J -->|No| L["Standard Checkout"]

    K --> M["Donation Collection"]

    M --> N["Performance Analytics (Power BI)"]

    H --> O["Automatic Expiration at Scheduled End"]
```

### Representative Campaign Lifecycle

- Draft.
- Pending Approval.
- Approved.
- Scheduled.
- Active.
- Paused.
- Completed.
- Archived.

The campaign administration design should support store-local scheduling, campaign expiration and controlled handling of overlapping campaigns.

## 13. Donation Calculation — Reference Implementation

The following independently created TypeScript function demonstrates the basic calculation logic using integer cents to avoid floating-point currency errors.

```typescript
function calculateRoundUpDonation(
  purchaseTotalCents: number
) {
  if (
    !Number.isSafeInteger(purchaseTotalCents) ||
    purchaseTotalCents < 0
  ) {
    throw new Error("Invalid purchase total");
  }

  const donationCents =
    (100 - (purchaseTotalCents % 100)) % 100;

  return {
    purchaseTotalCents,
    donationCents,
    roundedTotalCents:
      purchaseTotalCents + donationCents
  };
}

console.log(calculateRoundUpDonation(965));
```

### Expected Output

```json
{
  "purchaseTotalCents": 965,
  "donationCents": 35,
  "roundedTotalCents": 1000
}
```

This function only calculates the optional donation.

It does not authorize a payment or add a donation without customer consent.

## 14. Payment Integration & Transaction Processing

### Application References

- Self-Checkout (SCO).
- Sales Tax Calculation (Vertex).
- Payment Authorization (Chase Payment Gateway).
- Retail Sales Audit (Oracle ReSA).
- Financial Accounting (Oracle Finance).

### Representative Transaction Breakdown

| Transaction Component | Amount |
|---|---:|
| Merchandise Purchase Including Applicable Tax | $9.65 |
| Voluntary Charitable Donation | $0.35 |
| Final Payment | $10.00 |

### Payment Requirements

- Preserve the original purchase amount.
- Calculate the optional round-up amount.
- Capture affirmative customer consent.
- Record the donation separately from merchandise.
- Apply approved tax treatment.
- Authorize the final payable amount.
- Confirm donation only after successful payment.
- Prevent duplicate donation processing.
- Associate the donation with the completed transaction.
- Support approved payment reversal and reconciliation policies.

The donation is not an additional product sale and must not be counted as merchandise revenue.

## 15. Donation Acknowledgment & Customer Recognition

Customers who successfully completed a charitable contribution received an acknowledgment or certificate recognizing their donation.

### Representative Acknowledgment Content

```text
------------------------------------------------
            DONATION ACKNOWLEDGMENT

              THANK YOU FOR GIVING

Your generosity helps bring meaningful gifts
and smiles to children in need.

Campaign: Bring Back Their Smile

Purchase Amount:                 $9.65
Charitable Donation:             $0.35
Total Paid:                     $10.00

Donation Reference: DEMO-DON-10001

Thank you for making a difference.

------------------------------------------------
```

### Product Requirements

- Generate acknowledgment after successful payment.
- Display the donation amount.
- Include applicable campaign information.
- Include a unique transaction or donation reference.
- Prevent acknowledgment of unsuccessful donations.
- Support approved printed or digital delivery.
- Maintain appropriate transaction records.

A donation acknowledgment is not automatically equivalent to a legally valid tax-deduction certificate. Tax-related wording must be approved by the responsible charitable organization and compliance stakeholders.

## 16. End-to-End Sequence Diagram

```mermaid
sequenceDiagram

    participant C as Customer
    participant S as Self-Checkout
    participant M as Campaign Administration
    participant V as Tax Calculation (Vertex)
    participant P as Payment Gateway (Chase)
    participant R as Sales Audit (Oracle ReSA)
    participant F as Finance (Oracle Finance)

    C->>S: Scan merchandise

    S->>V: Calculate applicable merchandise tax

    V-->>S: Return tax calculation

    S->>M: Check active donation campaign for store

    M-->>S: Return eligible campaign configuration

    S->>S: Calculate optional round-up

    S-->>C: Display NGO imagery and donation prompt

    alt Customer accepts donation

        C->>S: Provide consent

        S->>S: Add separate donation amount

        S-->>C: Display revised payable total

    else Customer declines donation

        C->>S: Decline donation

        S-->>C: Retain original purchase total

    end

    S->>P: Authorize final payment

    alt Payment successful

        P-->>S: Confirm payment

        S->>R: Record completed transaction

        R->>F: Reconcile applicable donation amount

        opt Donation accepted

            S-->>C: Issue donation acknowledgment

        end

    else Payment unsuccessful

        P-->>S: Payment failed

        S->>S: Do not finalize donation

    end
```

## 17. Sample Campaign Configuration API

The following is an independently created reference API.

```http
GET /api/v1/donation-campaigns/active?storeId=DEMO-STORE-001
```

### Synthetic Response

```json
{
  "campaignId": "DEMO-CSR-001",
  "campaignName": "Bring Back Their Smile",
  "beneficiaryType": "CHILDREN_CHARITY",
  "campaignDescription": "Support meaningful gifts for children in need.",
  "donationType": "ROUND_UP",
  "consentRequired": true,
  "channel": "SELF_CHECKOUT",
  "campaignStatus": "ACTIVE",
  "storeEligible": true,
  "acknowledgmentRequired": true
}
```

## 18. Sample Donation Transaction API

```http
POST /api/v1/donations
Content-Type: application/json
```

### Request

```json
{
  "transactionId": "DEMO-TXN-10001",
  "campaignId": "DEMO-CSR-001",
  "storeId": "DEMO-STORE-001",
  "channel": "SELF_CHECKOUT",
  "currency": "USD",
  "purchaseAmountCents": 965,
  "donationAmountCents": 35,
  "finalPayableAmountCents": 1000,
  "customerConsent": true,
  "paymentStatus": "COMPLETED",
  "taxTreatment": "NON_TAXABLE_DONATION",
  "idempotencyKey": "DEMO-TXN-10001-DONATION"
}
```

### Response

```json
{
  "donationId": "DEMO-DON-10001",
  "transactionId": "DEMO-TXN-10001",
  "campaignId": "DEMO-CSR-001",
  "donationAmountCents": 35,
  "currency": "USD",
  "donationStatus": "CONFIRMED",
  "acknowledgmentStatus": "GENERATED",
  "financialReconciliationStatus": "PENDING"
}
```

In an actual implementation, payment completion, donation amounts and campaign eligibility must be independently validated using trusted transaction records rather than relying solely on client-supplied values.

These endpoints and payloads are synthetic examples, not original production API contracts.

## 19. Application Integration Matrix

| Source Application | Target Application | Data Exchange |
|---|---|---|
| Campaign Administration | Self-Checkout | Campaign schedule and store eligibility |
| Content Management (Contentstack) | Self-Checkout | NGO thumbnail and campaign messaging |
| Store Master (Oracle RMS) | Campaign Administration | Store and region reference information |
| Tax Calculation (Vertex) | Self-Checkout | Applicable merchandise tax |
| Self-Checkout | Payment Gateway (Chase) | Final payable transaction amount |
| Payment Gateway (Chase) | Self-Checkout | Payment authorization outcome |
| Self-Checkout | Sales Audit (Oracle ReSA) | Purchase and donation transaction records |
| Sales Audit (Oracle ReSA) | Accounting (Oracle Finance) | Donation accounting information |
| Donation Platform | Receipt / Email Integration (SendGrid) | Donation acknowledgment information |
| Donation Transaction Data | Analytics (Power BI) | Campaign collection metrics |
| Integration Components | Monitoring (Grafana) | Operational health and error information |

These are illustrative application integration responsibilities. Exact production interfaces are not disclosed.

## 20. Financial Accounting & Donation Reconciliation

### Application References

- Retail Sales Audit (Oracle ReSA).
- Financial Accounting (Oracle Finance).
- Payment Processing (Chase).
- Business Intelligence (Power BI).

### Business Requirements

- Maintain separate merchandise and donation amounts.
- Record charitable collections in the appropriate accounting category.
- Prevent donation amounts from inflating retail sales revenue.
- Reconcile customer payments with completed donation transactions.
- Track donations by campaign, store and geography.
- Maintain financial audit references.
- Reconcile applicable payment reversals.
- Support authorized reconciliation of funds payable to beneficiary organizations.
- Identify unsuccessful or duplicate transactions.
- Provide transparent reporting to authorized business stakeholders.

Donation collection, financial reconciliation and actual disbursement to charitable organizations are distinct business events.

## 21. Cross-Functional Collaboration & My Contribution

| Team | Application / Responsibility | Product Management Contribution |
|---|---|---|
| Business Leadership | Social Impact Strategy | Align initiative objectives |
| CSR Team | NGO and Charitable Campaigns | Define beneficiary and campaign requirements |
| Marketing Team | Campaign Communication | Align customer-facing charitable messaging |
| UI/UX Team | Figma / SCO Experience | Finalize prompt design and customer interactions |
| SCO Engineering | Self-Checkout Application | Define round-up calculation and consent requirements |
| CMS Team | Contentstack | Reference for campaign imagery and content management |
| Backend Engineering | Campaign Administration | Define campaign scheduling requirements |
| Store Operations | Retail Store Network | Define location targeting and rollout readiness |
| Payment Team | Chase | Align transaction amount and payment requirements |
| Tax Compliance | Vertex / Finance Policies | Align separate donation tax treatment |
| Finance Team | Oracle Finance | Define donation accounting and reconciliation |
| Sales Audit Team | Oracle ReSA | Align transaction reporting requirements |
| Integration Engineering | TIBCO / REST APIs | Identify application dependencies |
| QA / UAT | End-to-End Testing | Establish acceptance criteria and edge cases |
| Analytics Team | Power BI | Define campaign success measurement |
| DevOps / SRE | Grafana | Reference for operational monitoring |

My confirmed involvement included UI/UX collaboration, customer interaction design, round-up donation requirements, campaign scheduling, geographical targeting and the broader product delivery initiative.

The application and stakeholder matrix illustrates a representative enterprise delivery model.

## 22. Representative Product Requirements Document

| ID | Functional Requirement | Priority |
|---|---|---|
| FR-001 | Create charitable donation campaigns | P0 |
| FR-002 | Configure NGO information and thumbnail | P0 |
| FR-003 | Configure campaign start and end schedules | P0 |
| FR-004 | Configure campaign geography and store eligibility | P0 |
| FR-005 | Validate active campaign at checkout | P0 |
| FR-006 | Calculate round-up donation amount | P0 |
| FR-007 | Suppress prompt when round-up is zero | P0 |
| FR-008 | Display donation amount and rounded total | P0 |
| FR-009 | Capture explicit customer consent | P0 |
| FR-010 | Allow customer to decline | P0 |
| FR-011 | Preserve original purchase amount | P0 |
| FR-012 | Maintain separate donation transaction line | P0 |
| FR-013 | Apply approved non-taxable donation treatment | P0 |
| FR-014 | Process final payable amount | P0 |
| FR-015 | Confirm donation after successful payment | P0 |
| FR-016 | Generate donation acknowledgment | P0 |
| FR-017 | Prevent duplicate donation processing | P0 |
| FR-018 | Support financial reconciliation | P0 |
| FR-019 | Automatically deactivate expired campaigns | P0 |
| FR-020 | Report donations by campaign and store | P1 |
| FR-021 | Provide authorized campaign administration | P0 |
| FR-022 | Monitor campaign and integration failures | P0 |
| FR-023 | Support enterprise-wide rollout | P0 |

## 23. User Stories & Acceptance Criteria

### User Story 1 — Round-Up Donation

As a Self-Checkout customer, I want the option to donate the difference between my purchase amount and the next whole dollar.

Acceptance Criteria:

- Purchase amount is calculated accurately.
- Donation amount is clearly displayed.
- New payable amount is clearly displayed.
- Donation is added only after explicit consent.
- Declining does not affect the original purchase amount.

### User Story 2 — Campaign Scheduling

As an authorized CSR campaign manager, I want to configure the start and end dates of a donation campaign.

Acceptance Criteria:

- Campaign schedule can be configured.
- Invalid date ranges are rejected.
- Campaign activates according to its approved schedule.
- Campaign automatically expires.
- Authorized users can pause a campaign.

### User Story 3 — Geographical Targeting

As a business administrator, I want to select eligible regions and stores for a donation campaign.

Acceptance Criteria:

- Campaign supports configured locations.
- Only eligible stores display the campaign.
- Ineligible stores continue standard checkout.
- Configuration changes are auditable.

### User Story 4 — Donation Acknowledgment

As a contributing customer, I want acknowledgment of my donation.

Acceptance Criteria:

- Payment is successfully completed.
- Donation amount is recorded.
- Acknowledgment contains the applicable donation reference.
- Failed payments do not generate successful donation acknowledgments.
- Duplicate acknowledgment processing is controlled.

### User Story 5 — Financial Reconciliation

As a finance stakeholder, I want charitable contributions recorded separately from merchandise revenue.

Acceptance Criteria:

- Merchandise and donation amounts remain distinguishable.
- Approved tax treatment is applied.
- Donation transactions can be reconciled.
- Duplicate transactions are prevented.
- Collection reports are available.

## 24. UAT & Edge Case Scenarios

| Test Scenario | Expected Result |
|---|---|
| Purchase total $9.65 | Optional donation of $0.35 |
| Purchase total $49.99 | Optional donation of $0.01 |
| Purchase total $20.00 | No round-up donation prompt |
| Customer accepts donation | Donation added to final payable amount |
| Customer declines donation | Original purchase total retained |
| Customer changes basket after accepting | Donation recalculated and consent refreshed as needed |
| Campaign not yet active | Donation prompt suppressed |
| Campaign expired | Donation prompt suppressed |
| Store outside eligible region | Donation prompt suppressed |
| Eligible store and active campaign | Appropriate campaign displayed |
| NGO thumbnail unavailable | Approved fallback content displayed |
| Multiple active campaigns | Approved campaign priority applied |
| Payment declined | Donation not finalized |
| Checkout abandoned | No confirmed donation recorded |
| Duplicate transaction request | Duplicate donation prevented |
| Successful donation | Acknowledgment generated |
| Acknowledgment generation failure | Donation retained and acknowledgment recovery initiated |
| Merchandise return | Approved donation and refund policy applied |
| Full payment reversal | Donation status reconciled |
| Campaign application unavailable | Standard checkout remains available |
| Incorrect tax calculation | Controlled validation or exception |
| Unauthorized campaign change | Access rejected |

## 25. Non-Functional Requirements

- Reliable Self-Checkout transaction processing.
- Minimal checkout latency.
- Accurate currency calculations.
- Scalable enterprise-wide deployment.
- Secure campaign administration.
- Role-based access controls.
- Reliable campaign configuration synchronization.
- Explicit customer consent recording.
- Transaction idempotency.
- Financial auditability.
- Accessible customer experience.
- Graceful degradation during integration failures.
- Secure customer information handling.
- Operational monitoring.
- Configurable scheduling.
- Store-local timezone support.

## 26. Challenges & Resolution Strategy

### Challenge 1 — Customer Consent

Resolution:

Provide clear donation information and require affirmative customer selection before adding the contribution.

### Challenge 2 — Accurate Currency Calculation

Resolution:

Calculate monetary values using integer cents and prevent unintended rounding errors.

### Challenge 3 — Campaign Flexibility

Resolution:

Introduce configurable campaign schedules, geographical targeting and store-level eligibility.

### Challenge 4 — Customer Experience

Resolution:

Collaborate with UI/UX teams to provide meaningful NGO imagery, understandable donation messaging and simple customer interactions.

### Challenge 5 — Financial Accuracy

Resolution:

Maintain charitable contributions separately from merchandise revenue and apply approved tax treatment.

### Challenge 6 — Payment Failure

Resolution:

Record successful donations only after verified transaction completion.

### Challenge 7 — Enterprise Scalability

Resolution:

Provide centralized campaign configuration with controlled distribution across eligible Self-Checkout locations.

### Challenge 8 — Customer Recognition

Resolution:

Issue a donation acknowledgment confirming the customer's successful contribution.

## 27. Product Delivery Roadmap

```mermaid
flowchart TD

    A["CSR Initiative Discovery"]

    A --> B["Round-Up Donation Product Requirements"]

    B --> C["Customer Journey and Consent Design"]

    C --> D["UI UX Collaboration"]

    D --> E["NGO Campaign Content"]

    E --> F["Campaign Scheduling and Store Targeting"]

    F --> G["Self-Checkout Integration"]

    G --> H["Payment and Tax Treatment"]

    H --> I["Donation Acknowledgment"]

    I --> J["Financial Reconciliation"]

    J --> K["Functional Testing and UAT"]

    K --> L["Store Operational Readiness"]

    L --> M["Enterprise-Wide Rollout"]

    M --> N["Donation Collection Monitoring"]

    N --> O["Campaign Performance Analysis"]
```

This roadmap is a representative product delivery framework rather than a disclosure of the original internal implementation timeline.

## 28. Business KPIs & Success Measurement

| KPI | Measurement Objective |
|---|---|
| Total Donation Collection | Measure charitable contribution volume |
| Customer Donation Acceptance Rate | Measure participation |
| Average Donation Amount | Measure average contribution |
| Participating Store Count | Measure campaign coverage |
| Donations per Store | Measure location-level performance |
| Donations per Campaign | Measure individual campaign performance |
| Donation Prompt Conversion | Measure customer acceptance |
| Checkout Completion Rate | Monitor customer experience |
| Additional Checkout Time | Monitor donation-related friction |
| Donation Reconciliation Accuracy | Validate financial consistency |
| Acknowledgment Success Rate | Measure customer recognition reliability |
| Duplicate Donation Rate | Monitor transaction quality |
| Integration Failure Rate | Monitor technical reliability |

### KPI Formulas

Donation Acceptance Rate =

Accepted Donation Prompts / Total Eligible Donation Prompts x 100

Average Donation Amount =

Total Confirmed Donations / Number of Confirmed Donation Transactions

Campaign Collection =

Sum of Confirmed Charitable Contributions

Acknowledgment Success Rate =

Successfully Generated Acknowledgments / Confirmed Donations x 100

Financial Reconciliation Rate =

Reconciled Donation Transactions / Total Confirmed Donation Transactions x 100

## 29. Actual Project Achievement

| Metric | Reported Outcome |
|---|---|
| Total Charitable Donations Collected | $100,000 |
| Deployment Scope | Enterprise-Wide Store Network |
| Donation Channel | Self-Checkout |
| Donation Mechanism | Customer-Consented Round-Up |
| Campaign Capability | Configurable Scheduling and Store Targeting |
| Customer Recognition | Donation Acknowledgment |

The initiative successfully collected $100,000 in charitable donations through the retail Self-Checkout experience.

This amount represents charitable collections and should not be interpreted as incremental retailer revenue or profit.

Specific collection periods, individual store contributions, NGO allocations and customer participation metrics are not disclosed.

## 30. Illustrative Donation Impact Analysis

The following scenarios demonstrate how small customer contributions can accumulate into meaningful charitable funding.

| Assumed Average Donation | Transactions Required to Collect $100,000 |
|---:|---:|
| $0.20 | 500,000 |
| $0.25 | 400,000 |
| $0.35 | Approximately 285,715 |
| $0.40 | 250,000 |
| $0.50 | 200,000 |
| $0.75 | Approximately 133,334 |

These transaction counts are illustrative mathematical scenarios.

They are not actual production donation transaction volumes.

The actual reported collection amount is $100,000.

## 31. Risks & Mitigation

| Risk | Mitigation |
|---|---|
| Donation without consent | Mandatory affirmative customer selection |
| Incorrect rounding | Integer-based currency calculations |
| Customer confusion | Clear original and revised payable amounts |
| Checkout delays | Lightweight and accessible UI |
| Incorrect campaign location | Store-level eligibility validation |
| Expired campaign displayed | Schedule and configuration validation |
| Unauthorized campaign publication | Role-based approval controls |
| Incorrect donation tax treatment | Approved finance and compliance rules |
| Duplicate donation | Idempotent transaction processing |
| Failed payment recorded as donation | Verified payment completion |
| Financial reconciliation discrepancy | Separate transaction references |
| Inappropriate beneficiary imagery | Approved content and privacy controls |
| Campaign service outage | Standard checkout fallback |
| Incorrect acknowledgment | Generate only from confirmed donations |
| Misleading social impact reporting | Separate collection and disbursement reporting |

## 32. Before vs After Transformation

| Business Capability | Traditional Model | Round-Up Donation Platform |
|---|---|---|
| Charitable Giving | Separate donation initiatives | Integrated Self-Checkout experience |
| Donation Calculation | Manual or fixed contribution | Automated round-up calculation |
| Customer Interaction | Separate fundraising journey | Contextual checkout prompt |
| Customer Consent | Campaign-dependent | Explicit opt-in |
| NGO Visibility | Separate campaign material | Customer-facing NGO thumbnail |
| Campaign Scheduling | Operational coordination | Configurable schedule |
| Geographic Targeting | Manual coordination | Store and region eligibility |
| Donation Accounting | Separate operational process | Integrated transaction records |
| Customer Recognition | Separate acknowledgment process | Donation acknowledgment |
| Campaign Reporting | Manual consolidation | Structured donation reporting |
| Social Impact | Dependent on individual drives | Scalable micro-donation capability |

## 33. Project Contribution & Business Value

This initiative combined enterprise retail technology with a meaningful social responsibility objective.

My product management contribution helped translate the charitable fundraising concept into a scalable Self-Checkout capability.

### Customer Value

- Convenient charitable giving.
- Transparent donation amount.
- Completely voluntary participation.
- Minimal checkout disruption.
- Recognition through donation acknowledgment.
- Opportunity to support children in need.

### Enterprise Value

- Scalable charitable campaign management.
- Configurable campaign scheduling.
- Geographical and store-level targeting.
- Integration with the existing checkout journey.
- Structured donation collection records.
- Improved campaign measurement capabilities.
- Stronger corporate social responsibility engagement.

### Social Impact

- $100,000 in reported charitable collections.
- Support for initiatives providing meaningful gifts to orphaned and hospitalized children.
- Opportunities for customers to contribute through small, everyday transactions.
- A scalable platform for community-focused charitable campaigns.

The initiative demonstrated how product innovation can create meaningful social value beyond conventional retail revenue objectives.

## 34. Skills & Application Familiarity Demonstrated

### Product Management & Leadership

- Technical Product Management.
- Retail Product Innovation.
- Retail FinTech.
- Corporate Social Responsibility.
- Social Impact Product Strategy.
- Customer Experience Management.
- UI/UX Collaboration.
- Product Discovery.
- Business Requirements.
- Campaign Management.
- Enterprise Rollout.
- Geographical Targeting.
- Cross-Functional Leadership.
- Product Analytics.
- Financial Reconciliation.
- UAT and Acceptance Criteria.
- Stakeholder Management.

### Enterprise Application References

- Self-Checkout (SCO).
- Campaign Content Management (Contentstack).
- Campaign Administration Portal.
- Payment Authorization (Chase).
- Tax Calculation (Vertex).
- Retail Merchandise Management (Oracle RMS).
- Retail Sales Audit (Oracle ReSA).
- Financial Accounting (Oracle Finance).
- Enterprise Integration (TIBCO).
- Transactional Communication (SendGrid).
- Business Intelligence (Power BI).
- Operational Monitoring (Grafana).
- UI/UX Design (Figma).
- Agile Delivery (Jira / Confluence).
- REST APIs.
- Currency Calculation.
- Customer Consent Management.

## 35. Future Independent Working Prototype

An independently developed Round-Up Donation simulator could demonstrate:

- Self-Checkout purchase simulation.
- Automatic round-up calculation.
- NGO campaign imagery.
- Explicit donation consent.
- Donation acceptance and decline.
- Campaign creation.
- Campaign start and end scheduling.
- Geographical and store-level targeting.
- Payment simulation.
- Donation acknowledgment generation.
- Separate donation accounting.
- Campaign performance dashboard.
- Store-level donation reporting.
- Financial reconciliation simulation.

The prototype would use independently developed code and synthetic transaction information.

It would not process actual customer payments or charitable donations.

## Confidentiality & Disclaimer

This independently prepared professional case study is informed by my experience in enterprise retail technology, Self-Checkout product management, charitable giving and campaign management.

Client identity, NGO identities and confidential enterprise information have been excluded.

The $100,000 charitable collection amount is a reported professional project achievement.

Supporting application mappings, architecture diagrams, API contracts, technical implementations, UI/UX wireframes, product requirements, testing scenarios and transaction volume calculations are illustrative and independently reconstructed.

No proprietary source code, confidential production architecture, customer information or internal enterprise documentation is reproduced.

---

Author: Pranab Sarkar

Senior Product Manager | Product Engineering Leader | Digital Transformation

[LinkedIn](https://www.linkedin.com/in/pranab-sarkar-0b588446/) | [GitHub](https://github.com/pranabsarkar2008-boop)
