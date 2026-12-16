# Self-Checkout Bag Fee Automation & Retail Shrinkage Reduction

![Domain](https://img.shields.io/badge/Domain-Omnichannel%20Retail-blue)
![Product](https://img.shields.io/badge/Product-Self%20Checkout-purple)
![Focus](https://img.shields.io/badge/Focus-Loss%20Prevention-orange)
![Impact](https://img.shields.io/badge/Shrinkage%20Reduction-65%25-success)
![Scale](https://img.shields.io/badge/Retail%20Network-1200%2B%20Stores-blue)
![Role](https://img.shields.io/badge/Role-Senior%20Product%20Manager-green)

## 1. Project Overview

| Parameter | Details |
|---|---|
| Organization | Techblocks |
| Client | North American Retail Client |
| Role | Senior Product Manager |
| Project | Self-Checkout Bag Fee Automation |
| Business Domain | Retail Technology, Loss Prevention and FinTech |
| Retail Network | 1,200+ Stores |
| Primary Channel | Self-Checkout (SCO) |
| Bag Price Points | $0.10, $0.15 and $0.50 |
| Product Scope | Customer Behavior Analysis, Bag Selection, Quantity Management, Payment and Receipt Integration |
| Dependent Feature | Round-Up Donation Platform |
| Reported Business Impact | Approximately 65% Reduction in Bag-Related Shrinkage |

## 2. Executive Summary

As part of an enterprise Self-Checkout transformation initiative, I worked on addressing a significant retail revenue leakage problem associated with unpaid shopping and reusable bags.

Customers frequently collected bags, placed their purchased merchandise inside them and completed Self-Checkout transactions without paying for the bags.

Although individual bag prices ranged from $0.10 to $0.50, the cumulative financial exposure across a retail network of more than 1,200 stores and thousands of daily transactions was significant, with potential million-dollar-scale losses.

To address this problem, I closely analyzed customer behavior and collaborated with UI/UX, business stakeholders and engineering teams to introduce a mandatory bag-selection decision within the Self-Checkout journey.

When customers completed merchandise scanning and clicked the payment button, the application displayed a contextual prompt asking whether they had used any shopping bags.

Customers could:

- View available bag types with product images.
- View the price of each bag.
- Increase or decrease bag quantities.
- Select multiple bag types.
- Review automatically calculated bag charges.
- Explicitly confirm that they had not used any bags.

The selected bag charges were automatically added to the checkout transaction.

The application subsequently evaluated whether the existing Round-Up Donation campaign was active before proceeding to final payment.

Bag charges were also displayed as separate line items on physical and electronic receipts.

The initiative contributed to an approximately 65% reduction in bag-related shrinkage, based on reported project outcomes.

## 3. Business Problem

### Existing Customer Behavior

During Self-Checkout, customers typically completed the following activities:

1. Scan merchandise.
2. Collect shopping bags.
3. Place purchased merchandise inside the bags.
4. Proceed to payment.
5. Complete the transaction.
6. Leave the store.

However, bag usage was not consistently reflected in the final transaction.

Customers could complete checkout without scanning or paying for the bags they had used.

### Root Causes

- Bag payment was dependent on customer-initiated scanning.
- Customers were accustomed to using shopping bags.
- Low individual bag prices reduced perceived importance.
- No mandatory bag-selection checkpoint existed in the checkout journey.
- Some customers unintentionally forgot to scan bags.
- Some customers intentionally avoided bag payments.
- Existing checkout design did not sufficiently address this behavior.
- Manual store associate intervention was difficult at enterprise scale.

### Financial Exposure

| Bag Type | Individual Price |
|---|---:|
| Bag Type A | $0.10 |
| Bag Type B | $0.15 |
| Bag Type C | $0.50 |

The cumulative financial impact became material because of:

- More than 1,200 stores.
- Thousands of daily transactions.
- Multiple bag types.
- Multiple bags used within individual transactions.
- Repeated unpaid bag usage.

The exact historical financial loss is confidential and is not reproduced in this case study.

## 4. Product Discovery & Customer Behavioral Analysis

Before defining the solution, I focused on understanding how customers interacted with Self-Checkout.

### Observed Behavioral Patterns

| Observation | Product Insight |
|---|---|
| Customers focused primarily on scanning merchandise | Bag payment could easily be overlooked |
| Customers picked bags before completing payment | Bag selection needed to appear before final payment |
| Small bag charges were frequently ignored | Charges needed to be presented clearly |
| Customers used different bag types | A single yes-or-no question would be insufficient |
| Customers sometimes used multiple bags | Quantity selection controls were required |
| Some customers brought their own bags | An explicit No Bag option was necessary |
| Some customers bypassed bag payment | Self-declaration alone could not eliminate all shrinkage |
| Donation prompts already existed | The new feature needed to preserve the existing checkout sequence |

### Product Insight

The problem was not limited to payment processing.

It was a combination of customer behavior, checkout design, transaction accuracy and loss prevention.

Instead of introducing additional manual verification at every Self-Checkout station, I worked toward a scalable digital intervention.

## 5. Product Vision

Introduce a mandatory bag-usage decision within Self-Checkout that encourages customers to declare and pay for the bags they use while maintaining a convenient shopping experience.

### Product Objectives

- Reduce bag-related shrinkage.
- Prevent avoidable revenue leakage.
- Improve bag payment compliance.
- Reduce dependence on store associates.
- Provide a transparent customer experience.
- Support multiple bag types and quantities.
- Automatically calculate bag charges.
- Preserve the existing charitable donation workflow.
- Maintain accurate payment and receipt information.
- Enable enterprise-wide scalability.
- Identify remaining behavioral risks through analytics.

The product was designed to improve customer accountability without treating every customer as a potential offender.

## 6. My Role & Responsibilities

As a Senior Product Manager, I was responsible for translating the identified business problem into a scalable Self-Checkout product solution.

My contribution included:

- Understanding the financial impact of unpaid shopping bags.
- Observing and analyzing customer behavior.
- Identifying checkout flow weaknesses.
- Defining the Bag Fee product strategy.
- Working closely with UI/UX teams.
- Finalizing the customer interaction design.
- Defining bag image and price display requirements.
- Defining quantity increment and decrement controls.
- Introducing the explicit No Bag option.
- Defining automatic bag fee calculation.
- Aligning the bag-selection prompt with the payment journey.
- Ensuring compatibility with the existing Round-Up Donation program.
- Defining physical receipt and electronic receipt requirements.
- Coordinating product requirements with engineering stakeholders.
- Supporting cross-functional delivery.
- Analyzing the remaining customer behavioral gap.
- Documenting findings and sharing recommendations with the client.

My role connected customer behavior, revenue protection, UI/UX, enterprise integrations and business outcomes.

## 7. Application Landscape & Integration Responsibilities

| Business Function | Application Name | Integration Purpose |
|---|---|---|
| Self-Checkout | SCO Application | Displays bag selection, calculates fees and manages checkout |
| Merchandise Master | Oracle RMS 12 | Reference for bag item identifiers, product information and pricing |
| Product Information | Riversand PIM | Reference for bag images and product attributes |
| Headless Content Management | Contentstack | Reference for customer-facing prompts and configurable content |
| Sales Tax Calculation | Vertex | Reference for applicable bag and merchandise tax treatment |
| Payment Authorization | Chase Payment Gateway | Reference for processing the final payable amount |
| Donation Campaign | Round-Up Donation Platform | Evaluates active charitable campaigns after bag selection |
| Retail Sales Audit | Oracle ReSA | Reference for auditing bag fee and completed retail transactions |
| Financial Accounting | Oracle Finance | Reference for bag revenue and financial reconciliation |
| Enterprise Integration | TIBCO | Reference for enterprise data exchange |
| Physical Receipt | POS Receipt Printing Service | Displays bag charges on printed receipts |
| Electronic Receipt | E-Receipt Service / SendGrid | Reference for digital receipt communication |
| Customer Experience Analytics | Quantum Metric | Reference for checkout behavior analysis where instrumentation is supported |
| Business Intelligence | Power BI | Measures bag fee performance and shrinkage trends |
| Operational Monitoring | Grafana | Reference for checkout and integration monitoring |
| UI/UX Design | Figma | Reference for customer interaction design |
| Agile Delivery | Jira / Confluence | Product requirements, backlog and delivery documentation |

The Self-Checkout Bag Fee feature, donation workflow dependency and receipt changes are confirmed project elements.

Supporting application mappings are independently reconstructed technology references and do not disclose confidential production architecture.

## 8. Traditional Checkout Workflow — AS-IS

```mermaid
flowchart TD

    A["Customer Scans Merchandise"]

    A --> B["Customer Collects Shopping Bags"]

    B --> C["Customer Places Merchandise in Bags"]

    C --> D["Customer Clicks Pay"]

    D --> E["Payment Authorization"]

    E --> F["Checkout Completed"]

    F --> G["Customer Leaves Store"]

    B --> H["Bag Payment May Be Missed"]

    H --> I["Bag-Related Shrinkage"]
```

### Business Limitation

The checkout process relied on customers remembering to scan and pay for the bags independently.

There was no mandatory decision point asking customers to confirm their bag usage before payment.

## 9. Enhanced Checkout Workflow — TO-BE

```mermaid
flowchart TD

    A["Customer Scans Merchandise"]

    A --> B["Customer Clicks Pay"]

    B --> C["Display Bag Fee Prompt (SCO)"]

    D["Bag Product and Price Reference (Oracle RMS)"] --> C

    E["Bag Images and Content (Riversand PIM / Contentstack)"] --> C

    C --> F{"Customer Used Shopping Bags?"}

    F -->|Yes| G["Select Bag Types and Quantities"]

    F -->|No| H["Confirm No Bag Used"]

    G --> I["Calculate Bag Charges"]

    I --> J["Add Bag Line Items to Transaction"]

    H --> K["Continue Checkout"]

    J --> K

    K --> L["Check Active Round-Up Donation Campaign"]

    L --> M{"Donation Campaign Active?"}

    M -->|Yes| N["Display Eligible Donation Prompt"]

    M -->|No| O["Continue to Final Payment"]

    N --> P["Customer Accepts or Declines Donation"]

    P --> O

    O --> Q["Validate Final Amount and Applicable Tax (Vertex)"]

    Q --> R["Payment Authorization (Chase)"]

    R --> S["Complete Transaction"]

    S --> T["Physical Printed Receipt"]

    S --> U["Electronic Receipt"]

    S --> V["Retail Sales Audit (Oracle ReSA)"]

    V --> W["Financial Accounting (Oracle Finance)"]

    V --> X["Shrinkage Analytics (Power BI)"]
```

This independently reconstructed architecture demonstrates the Bag Fee feature and its relationship with the existing Round-Up Donation workflow.

## 10. Phase 1 — Bag Selection Trigger

### Business Requirement

Display the Bag Fee prompt when customers finish scanning their merchandise and select the payment button.

### Trigger Conditions

- Customer has an active checkout transaction.
- Merchandise scanning has been completed.
- Customer initiates payment.
- Bag Fee functionality is enabled for the store.
- Bag selection has not already been confirmed for the current checkout state.

### Product Decision

The prompt should appear before final payment authorization.

This allows the bag charges to be included in the final payable amount and applicable tax calculation.

The Bag Fee step requires a decision but does not force customers to purchase bags they did not use.

## 11. Phase 2 — UI/UX Design & Customer Interaction

I worked closely with the UI/UX team to design an intuitive and customer-friendly Bag Fee selection experience.

### UI/UX Requirements

| UI Component | Requirement |
|---|---|
| Prompt Heading | Ask whether the customer used any shopping bags |
| Bag Thumbnail | Display a recognizable image for each available bag |
| Bag Type | Clearly identify the available bag |
| Unit Price | Display the applicable bag price |
| Quantity Increase | Allow customers to increase quantity |
| Quantity Decrease | Allow customers to decrease quantity |
| Selected Quantity | Display the selected quantity |
| Individual Bag Total | Calculate price multiplied by quantity |
| Total Bag Fee | Display total selected bag charges |
| Confirm Button | Confirm selected bags |
| No Bag Button | Explicitly confirm no bags were used |
| Navigation | Continue to the next checkout step |
| Accessibility | Provide clear labels and sufficiently large touch controls |

### Illustrative UI Wireframe

```text
-----------------------------------------------------

             DID YOU USE ANY BAGS TODAY?

      Please select the bags used for your purchase.

 [BAG IMAGE]    Bag Type A            $0.10 each
                [ - ]   2   [ + ]         $0.20

 [BAG IMAGE]    Bag Type B            $0.15 each
                [ - ]   1   [ + ]         $0.15

 [BAG IMAGE]    Bag Type C            $0.50 each
                [ - ]   0   [ + ]         $0.00

 ---------------------------------------------------

 Total Bag Fee:                           $0.35

              [ CONFIRM & CONTINUE ]

          [ NO, I DID NOT USE ANY BAGS ]

-----------------------------------------------------
```

### Customer Experience Principles

- Clear product images.
- Simple quantity controls.
- No negative quantity values.
- Transparent pricing.
- Explicit bag confirmation.
- Easy No Bag selection.
- No hidden charges.
- Minimal checkout friction.
- No misleading or accusatory messaging.

The interface should encourage accurate customer declarations without penalizing customers who genuinely did not use retailer-provided bags.

## 12. Phase 3 — Automatic Bag Fee Calculation

### Business Logic

Each selected bag type contributes its unit price multiplied by its selected quantity.

Total Bag Fee = Sum of Individual Bag Price x Selected Quantity

### Practical Example

| Bag Type | Unit Price | Selected Quantity | Total |
|---|---:|---:|---:|
| Bag Type A | $0.10 | 2 | $0.20 |
| Bag Type B | $0.15 | 1 | $0.15 |
| Bag Type C | $0.50 | 0 | $0.00 |
| Total | | 3 | $0.35 |

### Product Requirements

- Recalculate charges when quantities change.
- Support multiple bag types.
- Prevent negative quantities.
- Display the correct total.
- Retrieve approved store-specific bag prices.
- Support applicable tax treatment.
- Add confirmed bag selections to the checkout transaction.
- Prevent duplicate bag charges.

Actual bag prices and applicable tax rules may vary by market or store location.

## 13. Bag Fee Calculation — Reference Code

The following TypeScript example demonstrates the calculation using integer cents.

```typescript
type BagSelection = {
  sku: string;
  unitPriceCents: number;
  quantity: number;
};

function calculateBagFees(bags: BagSelection[]): number {
  return bags.reduce((total, bag) => {
    if (
      !Number.isSafeInteger(bag.quantity) ||
      bag.quantity < 0 ||
      !Number.isSafeInteger(bag.unitPriceCents) ||
      bag.unitPriceCents < 0
    ) {
      throw new Error("Invalid bag selection");
    }

    return total + bag.unitPriceCents * bag.quantity;
  }, 0);
}

const selectedBags = [
  {
    sku: "DEMO-BAG-A",
    unitPriceCents: 10,
    quantity: 2
  },
  {
    sku: "DEMO-BAG-B",
    unitPriceCents: 15,
    quantity: 1
  }
];

console.log(calculateBagFees(selectedBags));
```

Expected result:

```text
35 cents
```

The example is independently developed reference code, not original enterprise source code.

Production pricing should be validated against authorized product and pricing records.

## 14. Phase 4 — Integration with Round-Up Donation Program

One of the important integration requirements was ensuring that the new Bag Fee functionality did not disrupt the existing Self-Checkout Round-Up Donation program.

### Checkout Feature Sequence

1. Customer completes merchandise scanning.
2. Customer clicks Pay.
3. Bag Fee prompt appears.
4. Customer confirms bag usage or selects No Bag.
5. Bag charges are added where applicable.
6. Checkout determines the applicable purchase total.
7. Application checks active donation campaign configuration.
8. If eligible, the Round-Up Donation prompt is displayed.
9. Customer accepts or declines the charitable donation.
10. Final payable amount is calculated.
11. Customer completes payment.
12. Printed and electronic receipts are generated.

### Application References

- Self-Checkout Application.
- Bag Fee Module.
- Round-Up Donation Platform.
- Campaign Administration Portal.
- Sales Tax Calculation (Vertex).
- Payment Authorization (Chase).

### Important Dependency

The round-up amount must be calculated after confirmed bag charges and applicable purchase taxes have been incorporated.

The donation amount is treated separately according to the approved charitable contribution requirements.

## 15. Practical End-to-End Checkout Example

The following example assumes no additional applicable tax on the selected bags for simplicity.

### Merchandise Purchase

| Transaction Component | Amount |
|---|---:|
| Merchandise Total | $24.30 |
| Bag Type A — 2 x $0.10 | $0.20 |
| Bag Type B — 1 x $0.15 | $0.15 |
| Total Bag Fee | $0.35 |
| Purchase Total | $24.65 |

### Donation Campaign

Assume a charitable donation campaign is active and the customer accepts the donation.

| Transaction Component | Amount |
|---|---:|
| Purchase Total | $24.65 |
| Voluntary Round-Up Donation | $0.35 |
| Final Payment Amount | $25.00 |

If the customer declines the charitable contribution, the final payable amount remains $24.65.

The bag charges are merchandise-related charges, whereas the donation is a separate charitable contribution.

## 16. Checkout Orchestration Sequence Diagram

```mermaid
sequenceDiagram

    participant C as Customer
    participant S as Self-Checkout
    participant B as Bag Fee Module
    participant D as Donation Platform
    participant V as Tax Calculation (Vertex)
    participant P as Payment Gateway (Chase)
    participant R as Receipt Service
    participant A as Sales Audit (Oracle ReSA)

    C->>S: Complete merchandise scanning

    C->>S: Click Pay

    S->>B: Retrieve eligible bag options

    B-->>S: Return bag images and prices

    S-->>C: Display bag selection prompt

    alt Customer uses retailer bags

        C->>S: Select bag types and quantities

        S->>B: Validate bag selections

        B-->>S: Return total bag charges

        S->>S: Add bag line items

    else No retailer bags used

        C->>S: Select No Bag

        S->>S: Record zero bag charges

    end

    S->>V: Calculate applicable purchase tax

    V-->>S: Return final purchase total

    S->>D: Check active donation campaign

    alt Campaign active and eligible

        D-->>S: Return campaign information

        S-->>C: Display round-up donation option

        C->>S: Accept or decline donation

    else Campaign inactive

        S->>S: Skip donation prompt

    end

    S->>P: Authorize final payable amount

    alt Payment completed

        P-->>S: Confirm successful payment

        S->>R: Generate printed and electronic receipts

        R-->>C: Provide transaction receipt

        S->>A: Record completed retail transaction

    else Payment unsuccessful

        P-->>S: Return payment failure

        S-->>C: Display payment recovery options

    end
```

## 17. Phase 5 — Printed Receipt & Electronic Receipt Integration

### Business Requirement

Every confirmed bag purchase must appear as a transaction line item on both physical and electronic receipts.

### Application References

- Self-Checkout Application.
- POS Receipt Printing Service.
- Electronic Receipt Service.
- Transactional Email (SendGrid — reference).
- Retail Sales Audit (Oracle ReSA).

### Illustrative Receipt

```text
------------------------------------------------
                  SALES RECEIPT
------------------------------------------------

Merchandise Total                       $24.30

Shopping Bag Type A
2 x $0.10                                $0.20

Shopping Bag Type B
1 x $0.15                                $0.15

------------------------------------------------

Purchase Total                          $24.65

Charitable Donation                      $0.35

TOTAL PAID                              $25.00

------------------------------------------------

Transaction ID: DEMO-TXN-10001

Thank you for shopping with us.

------------------------------------------------
```

### Receipt Requirements

- Display bag product description.
- Display selected bag quantity.
- Display unit price.
- Display individual bag line amount.
- Include charges in the final purchase total.
- Display applicable taxes.
- Display charitable donations separately.
- Maintain consistency between physical and electronic receipts.
- Associate receipts with the completed transaction.

The receipt should not display charges for bags that were not purchased.

## 18. Product Catalogue & Price Management

### Application References

- Retail Merchandise Management (Oracle RMS 12).
- Product Information Management (Riversand PIM).
- Content Management (Contentstack).

### Representative Product Attributes

| Attribute | Purpose |
|---|---|
| Bag SKU | Unique item identifier |
| Bag Description | Customer-facing product description |
| Bag Image | Visual product identification |
| Unit Price | Approved selling price |
| Currency | Applicable market currency |
| Store Eligibility | Determines availability by location |
| Effective Date | Determines applicable pricing period |
| Tax Classification | Supports approved tax treatment |
| Active Status | Determines whether the bag option is available |

### Product Management Considerations

Bag pricing and availability should be centrally manageable rather than requiring an application deployment for every approved product or price change.

Specific store-level bag regulations and pricing rules must be managed according to approved business and compliance requirements.

## 19. Sample API — Retrieve Available Bag Options

The following endpoint is independently created for demonstration.

```http
GET /api/v1/checkout/bags?storeId=DEMO-STORE-001
```

### Synthetic Response

```json
{
  "storeId": "DEMO-STORE-001",
  "currency": "USD",
  "bagFeeEnabled": true,
  "bags": [
    {
      "sku": "DEMO-BAG-A",
      "name": "Shopping Bag Type A",
      "unitPriceCents": 10,
      "imageReference": "demo-bag-a.png",
      "active": true
    },
    {
      "sku": "DEMO-BAG-B",
      "name": "Shopping Bag Type B",
      "unitPriceCents": 15,
      "imageReference": "demo-bag-b.png",
      "active": true
    },
    {
      "sku": "DEMO-BAG-C",
      "name": "Shopping Bag Type C",
      "unitPriceCents": 50,
      "imageReference": "demo-bag-c.png",
      "active": true
    }
  ]
}
```

## 20. Sample API — Confirm Bag Selection

```http
POST /api/v1/checkout/bag-selection
Content-Type: application/json
```

### Request

```json
{
  "transactionId": "DEMO-TXN-10001",
  "storeId": "DEMO-STORE-001",
  "customerDeclaration": "BAGS_USED",
  "selectedBags": [
    {
      "sku": "DEMO-BAG-A",
      "quantity": 2
    },
    {
      "sku": "DEMO-BAG-B",
      "quantity": 1
    }
  ],
  "idempotencyKey": "DEMO-TXN-10001-BAGS"
}
```

### Response

```json
{
  "transactionId": "DEMO-TXN-10001",
  "bagSelectionStatus": "CONFIRMED",
  "totalBagQuantity": 3,
  "totalBagFeeCents": 35,
  "currency": "USD",
  "transactionUpdated": true,
  "nextAction": "EVALUATE_DONATION_CAMPAIGN"
}
```

### No Bag Declaration Example

```json
{
  "transactionId": "DEMO-TXN-10002",
  "customerDeclaration": "NO_BAG_USED",
  "selectedBags": []
}
```

The checkout application records the customer's declaration without automatically treating a No Bag selection as fraudulent behavior.

All endpoints and payloads are synthetic reference examples.

## 21. Application Integration Matrix

| Source Application | Target Application | Data Exchange | Business Purpose |
|---|---|---|---|
| Oracle RMS | Self-Checkout | Bag SKU and price reference | Bag product selection |
| Riversand PIM | Self-Checkout | Bag attributes and images | Visual product identification |
| Contentstack | Self-Checkout | Customer-facing prompt content | UI communication |
| Self-Checkout | Bag Fee Module | Bag type and quantity selection | Fee calculation |
| Bag Fee Module | Checkout Transaction | Confirmed bag line items | Payment amount adjustment |
| Checkout | Vertex | Merchandise and bag transaction context | Applicable tax calculation |
| Checkout | Donation Platform | Validated purchase total | Round-up calculation |
| Campaign Administration | Donation Platform | Campaign eligibility | Donation prompt decision |
| Checkout | Chase | Final payable amount | Payment authorization |
| Checkout | Physical Receipt Service | Completed transaction details | Printed receipt |
| Checkout | E-Receipt Service | Completed transaction details | Electronic receipt |
| Checkout | Oracle ReSA | Bag sales and transaction details | Sales audit |
| Oracle ReSA | Oracle Finance | Financial transaction reference | Revenue reconciliation |
| Transaction Data | Power BI | Bag fees and checkout behavior | Loss prevention analytics |
| Integration Components | Grafana | Error and availability metrics | Operational monitoring |

The application relationships are illustrative reference integrations.

## 22. Cross-Functional Collaboration & My Contribution

| Cross-Functional Team | Application / Responsibility | Product Management Contribution |
|---|---|---|
| Business Leadership | Retail Revenue Protection | Align financial loss prevention objectives |
| Loss Prevention Team | Retail Shrinkage | Understand unpaid bag usage and remaining risks |
| UI/UX Team | Figma / SCO Interface | Finalize prompt, images, controls and customer interactions |
| SCO Engineering | Self-Checkout | Define mandatory bag-selection journey |
| Merchandise Team | Oracle RMS | Align bag SKU and price requirements |
| Product Catalogue Team | Riversand PIM | Align bag images and product information |
| CMS Team | Contentstack | Reference for configurable customer-facing messaging |
| Donation Product Team | Round-Up Donation Platform | Preserve the existing donation sequence |
| Tax and Compliance | Vertex | Align applicable bag and donation tax treatment |
| Payments Team | Chase | Define accurate final payment requirements |
| Receipt Engineering | Physical and Electronic Receipts | Define bag line-item presentation |
| Store Operations | Retail Store Network | Align store experience and rollout considerations |
| Finance Team | Oracle Finance | Define revenue recovery and reconciliation requirements |
| Sales Audit Team | Oracle ReSA | Align transaction reporting requirements |
| Integration Engineering | TIBCO / REST APIs | Identify enterprise application dependencies |
| QA / UAT | End-to-End Testing | Define customer behavior and transaction scenarios |
| Analytics Team | Power BI | Measure bag-related shrinkage and selection behavior |

My confirmed contribution included behavioral analysis, UI/UX collaboration, checkout requirements, bag fee calculation, donation sequence alignment, receipt requirements and documentation of remaining behavioral risks.

The broader team matrix represents relevant enterprise delivery responsibilities.

## 23. Representative Product Requirements Document

| ID | Functional Requirement | Priority |
|---|---|---|
| FR-001 | Display Bag Fee prompt after Pay is selected | P0 |
| FR-002 | Display eligible bag product images | P0 |
| FR-003 | Display individual bag prices | P0 |
| FR-004 | Support multiple bag types | P0 |
| FR-005 | Support quantity increment | P0 |
| FR-006 | Support quantity decrement | P0 |
| FR-007 | Prevent negative quantities | P0 |
| FR-008 | Calculate individual bag charges | P0 |
| FR-009 | Calculate total bag fees | P0 |
| FR-010 | Provide explicit No Bag option | P0 |
| FR-011 | Require confirmation before continuing | P0 |
| FR-012 | Add selected bags as transaction line items | P0 |
| FR-013 | Prevent duplicate bag charges | P0 |
| FR-014 | Apply approved bag tax treatment | P0 |
| FR-015 | Check active donation campaign after bag confirmation | P0 |
| FR-016 | Calculate round-up using updated purchase total | P0 |
| FR-017 | Support donation acceptance and decline | P0 |
| FR-018 | Calculate final payable amount | P0 |
| FR-019 | Display bag charges on physical receipts | P0 |
| FR-020 | Display bag charges on electronic receipts | P0 |
| FR-021 | Record customer bag declaration | P1 |
| FR-022 | Report bag fee collections | P1 |
| FR-023 | Measure remaining bag-related shrinkage | P1 |
| FR-024 | Support store-specific configuration | P1 |
| FR-025 | Monitor checkout and integration failures | P0 |

## 24. User Stories & Acceptance Criteria

### User Story 1 — Bag Usage Declaration

As a Self-Checkout customer, I want to identify the shopping bags I have used so that the correct bag charges are included in my transaction.

Acceptance Criteria:

- Bag selection appears after the payment button is selected.
- Available bag types and prices are displayed.
- Customers can select different bag types.
- Customers can increase or decrease quantities.
- Total bag charges are calculated automatically.

### User Story 2 — No Bag Selection

As a customer who has not used retailer-provided bags, I want to continue without paying a bag fee.

Acceptance Criteria:

- A clear No Bag option is available.
- Selecting No Bag clears unconfirmed bag selections.
- No bag charge is added.
- Customer can proceed to the next checkout step.

### User Story 3 — Donation Workflow

As a customer, I want the existing charitable donation option to remain available after confirming bag usage.

Acceptance Criteria:

- Bag confirmation is completed first.
- Applicable bag charges are included in the purchase total.
- Active donation campaign status is evaluated.
- Donation amount is calculated using the updated purchase total.
- Donation remains voluntary.

### User Story 4 — Receipt Transparency

As a customer, I want bag fees displayed on my receipt so that I understand what I paid for.

Acceptance Criteria:

- Bag descriptions are displayed.
- Quantities and unit prices are displayed.
- Bag charges are included in the transaction total.
- Physical and electronic receipts remain consistent.

### User Story 5 — Shrinkage Reporting

As a loss prevention stakeholder, I want to measure bag-related shrinkage so that the effectiveness of the product can be evaluated.

Acceptance Criteria:

- Confirmed bag sales can be measured.
- No Bag declarations can be measured.
- Reporting supports store-level analysis.
- Unpaid bag usage is assessed using appropriate independent observations or inventory reconciliation.
- Behavioral findings can be documented for further investigation.

## 25. Representative UAT Scenarios

| Test Scenario | Expected Result |
|---|---|
| Customer clicks Pay | Bag selection prompt displayed |
| Customer selects one $0.10 bag | $0.10 added |
| Customer selects two $0.15 bags | $0.30 added |
| Customer selects multiple bag types | Combined charges calculated |
| Customer increases quantity | Total recalculated |
| Customer decreases quantity | Total recalculated |
| Quantity reaches zero | Further decrement disabled |
| Customer selects No Bag | Zero bag fee |
| Customer changes bag selection | Existing charges updated without duplication |
| Customer returns to merchandise scanning | Bag confirmation refreshed as required |
| Bag price changes | Approved current price applied |
| Bag image unavailable | Approved fallback content displayed |
| Donation campaign active | Eligible donation prompt displayed after bag selection |
| Donation campaign inactive | Donation step skipped |
| Customer declines donation | Original purchase total retained |
| Customer accepts donation | Round-up amount added separately |
| Payment unsuccessful | Transaction remains incomplete |
| Payment successful | Correct final amount charged |
| Physical receipt generated | Bag line items displayed |
| Electronic receipt generated | Consistent bag line items displayed |
| Duplicate confirmation request | Duplicate bag fees prevented |
| Bag Fee service unavailable | Approved fallback and monitoring |
| Customer selects No Bag despite using a bag | Residual behavioral risk remains measurable |
| Unauthorized bag price update | Request rejected |

## 26. Non-Functional Requirements

- Minimal additional checkout latency.
- Reliable currency calculations.
- Responsive touchscreen experience.
- Accessible interaction controls.
- Accurate product and pricing data.
- Secure application communication.
- Transaction idempotency.
- Enterprise-wide scalability.
- Reliable payment processing.
- Consistent physical and electronic receipts.
- Financial auditability.
- Store-specific configuration.
- Operational monitoring.
- Graceful failure handling.
- Customer privacy protection.

## 27. Business KPIs & Success Measurement

| KPI | Measurement Objective |
|---|---|
| Bag-Related Shrinkage Reduction | Measure improvement in unpaid bag losses |
| Bag Fee Revenue | Measure confirmed bag sales |
| Bag Fee Attachment Rate | Measure transactions containing purchased bags |
| Average Bags per Paying Transaction | Understand customer bag usage |
| No Bag Declaration Rate | Monitor customer selection behavior |
| Bag Fee Revenue per Store | Compare location performance |
| Bag Fee Prompt Completion Rate | Evaluate checkout interaction |
| Additional Checkout Time | Monitor customer friction |
| Checkout Abandonment Rate | Identify adverse experience impact |
| Receipt Accuracy | Validate transaction transparency |
| Donation Participation Rate | Ensure donation experience remains functional |
| Financial Reconciliation Accuracy | Validate bag revenue reporting |

### Representative KPI Formulas

Bag-Related Shrinkage Reduction =

(Baseline Bag Shrinkage - Post-Launch Bag Shrinkage) / Baseline Bag Shrinkage x 100

Bag Fee Attachment Rate =

Transactions With Purchased Bags / Eligible SCO Transactions x 100

No Bag Declaration Rate =

Transactions Declaring No Bag / Transactions Completing Bag Selection x 100

Average Bag Fee Revenue =

Total Confirmed Bag Fee Revenue / Eligible SCO Transactions

Bag Revenue Recovery =

Additional Confirmed Bag Sales Compared With an Appropriate Baseline

Bag sales revenue, prevented losses and shrinkage reduction should be evaluated separately to avoid double-counting business value.

## 28. Actual Project Achievement

| Parameter | Reported Outcome |
|---|---|
| Retail Network | 1,200+ Stores |
| Bag Price Points | $0.10, $0.15 and $0.50 |
| Customer Channel | Self-Checkout |
| Bag-Related Shrinkage Reduction | Approximately 65% |
| Checkout Integration | Bag Fee followed by eligible Round-Up Donation |
| Receipt Coverage | Physical and Electronic Receipts |
| Residual Behavioral Challenge | Customers continuing to select No Bag |
| Client Deliverable | Behavioral Analysis and Findings Documentation |

The initiative contributed to an approximately 65% reduction in bag-related shrinkage.

The product introduced a scalable customer declaration mechanism and reduced dependence on customers independently remembering to scan shopping bags.

The original shrinkage baseline, measurement period and financial recovery amounts are not reproduced.

## 29. Remaining Behavioral Challenge & Limitations

Despite the introduction of the Bag Fee feature, the product did not eliminate all unpaid bag usage.

Approximately 35% of users were reported to select the No Bag option, highlighting a continuing behavioral challenge that warranted further analysis.

However, selecting No Bag is not necessarily evidence that a customer used an unpaid bag.

Customers may legitimately:

- Bring their own reusable bags.
- Carry merchandise without a bag.
- Use no retailer-provided bags.
- Require only minimal packaging.

The No Bag selection rate and the remaining shrinkage rate are different metrics and should not automatically be treated as equivalent.

### Product Management Contribution

I documented the remaining customer behavioral patterns, limitations and potential improvement opportunities and shared the analysis with the client.

This was important because product success required understanding both the measurable improvement and the limitations of customer self-declaration.

## 30. Future Optimization Opportunities

The following capabilities represent potential future enhancements, not completed historical implementations.

| Opportunity | Potential Product Approach |
|---|---|
| Improve Bag Awareness | Evaluate earlier contextual messaging |
| Reduce Accidental Non-Payment | Improve bag placement and scanning reminders |
| Measure Actual Unpaid Usage | Conduct representative store observations |
| Identify High-Loss Locations | Store-level analytics (Power BI) |
| Improve Store Operations | Targeted associate support in high-shrinkage locations |
| Improve Bag Visibility | Enhance bag product identification and signage |
| Optimize Customer Experience | Controlled UI/UX experiments |
| Validate Financial Recovery | Inventory and sales reconciliation |
| Improve Loss Prevention | Evaluate privacy-preserving detection capabilities |

Any further intervention should be evaluated against customer privacy, false-positive risks, accessibility, operational costs and checkout experience.

## 31. Illustrative Financial Business Case

The following model uses synthetic assumptions to demonstrate the potential scale of the problem.

| Parameter | Assumed Value |
|---|---:|
| Retail Stores | 1,200 |
| Unpaid Bags per Store per Day | 50 |
| Average Bag Price | $0.25 |
| Operating Days per Year | 365 |
| Illustrative Annual Bag Revenue Leakage | $5,475,000 |
| Assumed Revenue Leakage Reduction | 65% |
| Potential Annual Revenue Recovery | $3,558,750 |
| Remaining Annual Revenue Leakage | $1,916,250 |

### Calculation

Illustrative Annual Revenue Leakage:

1,200 x 50 x $0.25 x 365 = $5,475,000

Illustrative Revenue Recovery:

$5,475,000 x 65% = $3,558,750

This model assumes a stable transaction pattern and a proportional relationship between bag-related shrinkage reduction and retail-value revenue recovery.

Actual inventory shrinkage may be measured using acquisition cost rather than selling price.

These figures are not actual client financial losses, recovered revenue or realized profit.

## 32. Risks & Mitigation

| Risk | Proposed Mitigation |
|---|---|
| Incorrect customer declaration | Clear prompts and appropriate behavioral analysis |
| Customer selects No Bag despite usage | Residual loss prevention assessment |
| Legitimate No Bag customers incorrectly flagged | Avoid unsupported fraud assumptions |
| Incorrect bag price | Authorized product pricing validation |
| Duplicate bag charges | Transaction idempotency |
| Negative quantity | Input validation |
| Additional checkout friction | Simplified UI/UX and performance monitoring |
| Incorrect donation amount | Calculate donation after finalized purchase charges |
| Incorrect tax treatment | Approved tax configuration |
| Payment amount mismatch | Final transaction validation |
| Physical receipt mismatch | Consistent transaction line-item generation |
| Electronic receipt mismatch | Shared transaction data reference |
| Application failure | Approved fallback and operational monitoring |
| Inaccurate shrinkage reporting | Independent baseline and inventory reconciliation |
| Customer privacy concerns | Data minimization and appropriate access controls |

## 33. Product Delivery Roadmap

```mermaid
flowchart TD

    A["Identify Bag-Related Revenue Leakage"]

    A --> B["Observe and Analyze Customer Behavior"]

    B --> C["Define Product Requirements"]

    C --> D["UI UX Design and Interaction"]

    D --> E["Bag Product and Price Integration"]

    E --> F["Quantity Selection and Fee Calculation"]

    F --> G["Self-Checkout Payment Flow Integration"]

    G --> H["Round-Up Donation Sequence Integration"]

    H --> I["Physical and Electronic Receipt Updates"]

    I --> J["End-to-End Integration Testing"]

    J --> K["UAT and Store Readiness"]

    K --> L["Enterprise Rollout"]

    L --> M["Shrinkage Performance Measurement"]

    M --> N["Residual Behavioral Analysis"]

    N --> O["Client Findings and Recommendations"]
```

This roadmap illustrates the delivery approach without disclosing an original internal implementation timeline.

## 34. Before vs After Transformation

| Business Capability | Before | After |
|---|---|---|
| Bag Payment | Dependent on voluntary scanning | Mandatory bag declaration decision |
| Bag Visibility | Customers independently selected bags | Visual bag options in checkout |
| Bag Quantity | Manual scanning | Increment and decrement controls |
| Bag Fee Calculation | Dependent on correctly scanned items | Automated calculation |
| No Bag Confirmation | No explicit checkpoint | Explicit customer declaration |
| Donation Integration | Existing donation journey | Bag selection before donation evaluation |
| Payment | Potentially missing bag charges | Confirmed charges included |
| Physical Receipt | Unpaid bags absent | Purchased bags itemized |
| Electronic Receipt | Unpaid bags absent | Purchased bags itemized |
| Loss Prevention | Dependent on existing controls | Additional digital intervention |
| Bag-Related Shrinkage | Existing loss baseline | Approximately 65% reduction reported |
| Behavioral Analysis | Limited checkout intervention | Residual behavior documented |

## 35. Strategic Business Value

This initiative demonstrates how relatively small individual product charges can create significant enterprise-level financial exposure when multiplied across a large retail network.

The solution addressed the problem by combining:

- Customer behavioral research.
- Contextual checkout intervention.
- Mandatory customer decision.
- Clear UI/UX design.
- Automatic fee calculation.
- Existing application integration.
- Payment consistency.
- Receipt transparency.
- Loss prevention analytics.
- Post-launch behavioral analysis.

### Business Impact

- Approximately 65% reduction in reported bag-related shrinkage.
- Improved recovery of applicable bag charges.
- Reduced dependency on independent bag scanning.
- Improved transaction transparency.
- Enterprise-wide scalable product capability.
- Continued compatibility with the charitable donation program.
- Better visibility into unresolved customer behavior.

The project demonstrated the importance of combining product innovation with measurable financial outcomes and continuous improvement.

## 36. Skills & Application Familiarity Demonstrated

### Product Management & Leadership

- Technical Product Management.
- Retail Loss Prevention.
- Shrinkage Reduction.
- Revenue Leakage Prevention.
- Customer Behavioral Analysis.
- Product Discovery.
- Self-Checkout Product Management.
- UI/UX Collaboration.
- Customer Journey Optimization.
- Retail FinTech.
- Enterprise Product Integration.
- Business Process Automation.
- Product Requirements Documentation.
- Cross-Functional Leadership.
- UAT and Acceptance Criteria.
- Financial Business Case Development.
- Post-Launch Product Analytics.
- Stakeholder Management.

### Enterprise Application References

- Self-Checkout (SCO).
- Retail Merchandise Management (Oracle RMS).
- Product Information Management (Riversand PIM).
- Headless Content Management (Contentstack).
- Sales Tax Calculation (Vertex).
- Payment Processing (Chase).
- Round-Up Donation Platform.
- Physical Receipt Printing Service.
- Electronic Receipt Service.
- Transactional Email (SendGrid).
- Retail Sales Audit (Oracle ReSA).
- Financial Accounting (Oracle Finance).
- Enterprise Integration (TIBCO).
- Customer Experience Analytics (Quantum Metric).
- Business Intelligence (Power BI).
- Operational Monitoring (Grafana).
- UI/UX Design (Figma).
- Agile Delivery (Jira / Confluence).
- REST APIs.
- Checkout Orchestration.
- Transaction Management.

## 37. Future Independent Working Prototype

An independently developed Bag Fee simulator could demonstrate:

- Merchandise scanning simulation.
- Contextual Bag Fee prompt.
- Multiple bag images.
- Store-specific bag pricing.
- Quantity increment and decrement.
- Automatic bag fee calculation.
- Explicit No Bag declaration.
- Active donation campaign validation.
- Round-up donation calculation.
- Final payment simulation.
- Physical receipt preview.
- Electronic receipt preview.
- Bag sales analytics.
- Shrinkage reduction calculator.
- Store-level revenue recovery dashboard.
- Customer selection behavior analytics.

The prototype would use independently developed code and synthetic transaction data.

It would not connect to production retail or payment systems.

## Confidentiality & Disclaimer

This independently prepared professional case study is informed by my experience in enterprise Self-Checkout product management, retail loss prevention, customer behavioral analysis and checkout optimization.

Client identity has been excluded.

The approximately 65% bag-related shrinkage reduction represents a reported professional project achievement.

The reported No Bag selection percentage is not proof of customer misconduct.

Supporting application mappings, system architecture, API specifications, code examples, UI/UX wireframes, financial projections and testing scenarios are independently reconstructed and illustrative.

No proprietary source code, confidential production architecture, customer information or internal enterprise documentation is reproduced.

Hypothetical financial projections are not represented as actual recovered revenue or financial achievements.

---

Author: Pranab Sarkar

Senior Product Manager | Product Engineering Leader | Retail Technology & Digital Transformation

[LinkedIn](https://www.linkedin.com/in/pranab-sarkar-0b588446/) | [GitHub](https://github.com/pranabsarkar2008-boop)
