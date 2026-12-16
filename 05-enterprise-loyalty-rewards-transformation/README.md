# Enterprise Loyalty Transformation — Platinum Tier Launch, Data Migration & Customer Engagement

![Domain](https://img.shields.io/badge/Domain-Omnichannel%20Retail-blue)
![Product](https://img.shields.io/badge/Product-Loyalty%20and%20Rewards-green)
![Market](https://img.shields.io/badge/Market-USA%20and%20Canada-orange)
![Technology](https://img.shields.io/badge/Technology-Enterprise%20Integration-purple)
![Role](https://img.shields.io/badge/Role-Senior%20Product%20Manager-blue)

## 1. Project Overview

| Parameter | Details |
|---|---|
| Organization | Techblocks |
| Client | North American Retail Client |
| Geography | USA & Canada |
| Role | Senior Product Manager |
| Project | Platinum Loyalty Tier Launch |
| Existing Premium Tier | Gold — 6% Rewards |
| New Premium Tier | Platinum — 9% Rewards |
| Product Domain | Loyalty, Customer Retention and Omnichannel Retail |
| Project Scope | New Tier Introduction, Customer Data Migration, Rewards Migration and Marketing Campaign |
| Customer Engagement | Free Tote Bag Redemption Campaign |
| Business Objective | Customer Retention, Store Footfall, Repeat Purchases and Average Order Value Growth |

## 2. Executive Summary

As part of an enterprise customer loyalty transformation initiative, we introduced a new premium loyalty tier named Platinum across the USA and Canada markets.

The objective was to recognize high-value customers, strengthen customer retention and encourage continued engagement with the retail brand.

Eligible existing Gold members earning 6% rewards were identified based on qualifying spending around the $1,000 threshold and promoted to the newly introduced Platinum tier offering 9% rewards.

The initiative involved:

- Introducing a new Platinum membership tier.
- Identifying eligible existing Gold members.
- Migrating customer membership information.
- Preserving previously earned loyalty points and reward balances.
- Updating membership tier names and associated benefits.
- Enabling the new reward earning percentage.
- Updating customer-facing loyalty experiences.
- Launching a personalized Tote Bag redemption campaign.
- Encouraging eligible customers to revisit physical retail stores.
- Supporting additional purchases, store footfall and customer engagement.

The project combined loyalty product management, customer data migration, enterprise application integration, marketing automation and omnichannel retail strategy.

## 3. Business Problem

The existing Gold loyalty tier did not provide further tier differentiation for customers with higher annual qualifying spending.

High-value customers required stronger recognition and differentiated benefits to encourage continued engagement.

### Key Business Challenges

- Limited differentiation among high-value Gold members.
- Opportunities to strengthen customer retention.
- Limited incentives for premium customers to revisit physical stores.
- Opportunities to increase purchase frequency.
- Need to improve customer awareness of premium benefits.
- Complexity of introducing a new tier without losing existing customer rewards.
- Risk of data inconsistencies during customer migration.
- Need for consistent tier information across customer-facing channels.
- Opportunities to convert loyalty engagement into additional store purchases.

## 4. Product Vision & Strategy

Introduce a differentiated premium loyalty experience that recognizes high-value customers, preserves their existing rewards and encourages stronger engagement through enhanced earning benefits and personalized incentives.

### Product Strategy

1. Introduce a higher loyalty tier.
2. Identify existing customers eligible for the new tier.
3. Migrate eligible members without disrupting their loyalty experience.
4. Preserve previously earned points and rewards.
5. Communicate the upgraded membership status.
6. Provide an exclusive store-redemption incentive.
7. Encourage additional purchases during store visits.
8. Measure incremental customer engagement and commercial value.

The objective was not simply to increase reward percentages, but to make high-value customers feel recognized and encourage continued loyalty to the brand.

## 5. Existing vs New Loyalty Model

| Attribute | Gold Tier | Platinum Tier |
|---|---|---|
| Customer Segment | Existing Premium Customers | High-Value Premium Customers |
| Reward Earning Rate | 6% | 9% |
| Eligibility | Existing Gold Membership | Qualifying Gold Members Meeting the Spending Threshold |
| Membership Status | Premium | Higher Premium Tier |
| Customer Recognition | Gold Member | Platinum Member |
| Existing Rewards | Retained | Migrated and Preserved |
| Special Engagement | Existing Loyalty Benefits | Platinum Launch Incentive |
| Launch Campaign | Not Applicable | Free Tote Bag Redemption Offer |

The increase from 6% to 9% represented a 3-percentage-point increase in reward earning potential, subject to qualifying purchase rules.

Exact eligibility boundaries, qualifying periods, currency treatment and commercial program conditions are not reproduced in this case study.

## 6. My Role & Responsibilities

As a Senior Product Manager, I worked on the introduction of new loyalty capabilities and collaborated with cross-functional stakeholders to align business requirements, customer experience and enterprise technology delivery.

My contribution focused on:

- Understanding the business objective behind the Platinum tier introduction.
- Translating loyalty strategy into product requirements.
- Aligning Gold-to-Platinum customer migration requirements.
- Defining customer-facing tier information and reward visibility requirements.
- Coordinating with loyalty and engineering stakeholders on data migration considerations.
- Aligning existing reward preservation requirements.
- Collaborating with marketing teams on Platinum member engagement.
- Supporting the Tote Bag redemption campaign requirements.
- Connecting the digital loyalty experience with physical store operations.
- Identifying application dependencies.
- Supporting product prioritization and cross-functional delivery.
- Considering customer communication and operational readiness requirements.
- Aligning business objectives with customer retention, footfall and Average Order Value.

The detailed technical workflows, requirements and testing controls below represent independently reconstructed product management examples informed by this experience.

## 7. Application Landscape & Integration Responsibilities

The following enterprise applications represent relevant technology references from my broader retail experience.

Specific production integration mappings are not disclosed.

| Business Function | Application | What It Does | Role in the Reference Solution |
|---|---|---|---|
| Customer Loyalty Management | Enterprise Loyalty Platform | Maintains membership, reward balances and tier information | Creates and maintains Platinum membership |
| Customer Data Platform | Amperity | Unifies customer profiles and transaction information | Identifies eligible high-value customer segments |
| Digital Commerce | React.js / Google Cloud | Supports customer-facing commerce experiences | Displays updated membership and rewards information |
| Headless CMS | Contentstack | Manages structured customer-facing content | Publishes Platinum benefits and promotional messaging |
| Retail Checkout | Traditional POS | Processes physical store transactions | Recognizes membership and supports offer redemption |
| Self-Checkout | SCO | Enables customer-operated checkout | Displays applicable loyalty status and benefits |
| Order Management | Manhattan Omni OMS | Manages enterprise order lifecycle | Provides relevant completed purchase and return events |
| Retail Sales Audit | Oracle ReSA | Audits retail sales transactions | Supports purchase history and transaction reconciliation |
| Merchandise Management | Oracle RMS 12 | Manages retail merchandise and inventory information | Provides reference information for promotional merchandise |
| Coupon Validation | Koupon Media | Supports coupon-related validation capabilities | Reference for campaign code validation |
| Promotion Management | Enterprise Promotion Engine | Maintains promotional eligibility and offer rules | Configures Tote Bag redemption conditions |
| Enterprise Integration | TIBCO Integration Layer | Supports application interoperability | Facilitates authorized customer and transaction data exchange |
| Marketing Email | Salesforce Marketing Cloud (SFMC) | Manages targeted email campaigns | Delivers Platinum welcome and redemption communications |
| Marketing SMS | Attentive | Supports customer SMS engagement | Optional reference for consent-based campaign reminders |
| Transactional Email | SendGrid | Delivers transactional customer communications | Reference for membership confirmation messages |
| Transactional SMS | Twilio | Delivers transactional SMS | Reference for eligible account notifications |
| Customer Experience Analytics | Quantum Metric | Analyzes digital customer journeys | Evaluates loyalty-related customer interactions |
| Business Intelligence | Power BI | Provides business reporting and analytics | Measures migration, campaign and commercial performance |
| Monitoring | Grafana | Supports operational monitoring | Monitors migration and integration exceptions |

Application capabilities and integration responsibilities are presented as illustrative references, not claims that every listed platform was directly integrated by me during this initiative.

## 8. High-Level System Architecture

```mermaid
flowchart TD

    A["Purchase History and Sales Transactions"]

    B["Retail Sales Audit (Oracle ReSA)"]

    C["Digital Order History (Manhattan Omni OMS)"]

    A --> B
    A --> C

    B --> D["Enterprise Integration (TIBCO)"]
    C --> D

    D --> E["Customer Segmentation (Amperity)"]

    E --> F["Gold Member Eligibility Evaluation"]

    F --> G{"Eligible for Platinum?"}

    G -->|Yes| H["Customer Data Migration"]

    G -->|No| I["Retain Existing Gold Tier"]

    H --> J["Loyalty Points and Reward Balance Migration"]

    J --> K["Platinum Tier Activation (Loyalty Platform)"]

    K --> L["Digital Commerce (React.js)"]

    K --> M["Traditional POS and SCO"]

    K --> N["Customer Segmentation (Amperity)"]

    O["Platinum Content (Contentstack)"] --> L
    O --> M

    N --> P["Marketing Campaign (Salesforce Marketing Cloud)"]

    P --> Q["Platinum Welcome Email and Tote Bag Code"]

    Q --> R["Customer Visits Retail Store"]

    R --> S["Coupon Validation (Koupon Media / Promotion Engine)"]

    S --> T["Free Tote Bag Redemption"]

    T --> U["Additional Store Purchases"]

    U --> V["Sales Audit (Oracle ReSA)"]

    V --> W["Campaign and Loyalty Analytics (Power BI)"]
```

This is an independently reconstructed reference architecture illustrating the business workflow and relevant application responsibilities.

## 9. Customer Eligibility & Segmentation

### Business Requirement

Identify existing Gold members who meet the approved qualifying spending requirements for Platinum membership.

### Application References

- Customer Segmentation (Amperity).
- Retail Sales Audit (Oracle ReSA).
- Digital Order History (Manhattan Omni OMS).
- Membership Management (Enterprise Loyalty Platform).

### Eligibility Considerations

- Existing active Gold membership.
- Qualifying customer spending.
- Approved spending threshold.
- Applicable qualifying period.
- Completed eligible transactions.
- Applicable returns and refunds.
- Valid customer membership identifier.
- Appropriate market and currency rules.
- Exclusion of invalid or duplicate customer records.

### Product Management Approach

I would align loyalty, finance, analytics and engineering stakeholders on the eligibility definition and acceptance criteria.

For a multi-market rollout, USD and CAD qualification rules must be explicitly confirmed rather than treating both currencies as automatically equivalent.

## 10. Customer Data Migration Strategy

One of the most important product requirements was to ensure that customers moved to Platinum without losing previously earned rewards or experiencing inconsistent membership information.

### Data Migration Scope

| Data Attribute | Migration Requirement |
|---|---|
| Customer ID | Retain existing unique identifier |
| Loyalty Membership ID | Preserve existing membership relationship |
| Existing Tier | Gold |
| Target Tier | Platinum |
| Reward Earning Rate | Update from 6% to 9% |
| Existing Earned Points | Preserve valid earned points |
| Available Reward Balance | Preserve available rewards |
| Transaction History | Retain existing customer history |
| Qualifying Spend | Preserve qualifying purchase information |
| Reward Expiration | Preserve applicable expiration rules |
| Market | Retain customer market assignment |
| Communication Preferences | Preserve existing customer consent settings |
| Tier Effective Date | Establish approved Platinum activation date |

### Proposed Migration Process

```mermaid
flowchart TD

    A["Extract Eligible Gold Members"]

    A --> B["Validate Customer Membership Records"]

    B --> C["Validate Qualifying Purchase History"]

    C --> D["Capture Pre-Migration Rewards and Points"]

    D --> E["Create Migration Snapshot"]

    E --> F["Map Gold to Platinum Tier"]

    F --> G["Preserve Existing Rewards"]

    G --> H["Activate New 9 Percent Earning Rate"]

    H --> I["Update Customer Membership Records"]

    I --> J["Synchronize Customer-Facing Applications"]

    J --> K["Post-Migration Reconciliation"]

    K --> L{"Validation Successful?"}

    L -->|Yes| M["Approve Migration"]

    L -->|No| N["Exception Resolution or Controlled Rollback"]

    M --> O["Trigger Platinum Welcome Campaign"]
```

### Migration Controls

- No unintended loss of existing points or rewards.
- No duplicate loyalty accounts.
- No duplicate reward credits.
- No unintended modification of historical purchases.
- Correct membership tier assignment.
- Correct reward earning rate after activation.
- Preservation of applicable reward expiry information.
- Controlled handling of failed migration records.
- Auditability of migration results.
- Reconciliation of customer and reward balances.

These controls represent recommended migration practices and are not a reproduction of the original internal migration implementation.

## 11. Sample Customer Migration

The following example uses synthetic customer data.

### Before Migration

| Attribute | Value |
|---|---|
| Customer ID | DEMO-CUST-1001 |
| Membership Tier | Gold |
| Qualifying Spending | $1,250 |
| Reward Earning Rate | 6% |
| Earned Loyalty Points | 8,500 |
| Available Reward Balance | $45 |
| Membership Status | Active |

### After Migration

| Attribute | Value |
|---|---|
| Customer ID | DEMO-CUST-1001 |
| Membership Tier | Platinum |
| Qualifying Spending | $1,250 |
| Reward Earning Rate | 9% |
| Earned Loyalty Points | 8,500 |
| Available Reward Balance | $45 |
| Membership Status | Active |
| Platinum Welcome Offer | Free Tote Bag |

### Expected Customer Experience

The customer retains the existing points and reward balance while gaining access to the newly introduced Platinum membership benefits.

The customer does not need to create a new loyalty account.

## 12. Migration Reconciliation & Data Quality

### Application References

- Customer Data Platform (Amperity).
- Enterprise Loyalty Platform.
- Enterprise Integration (TIBCO).
- Business Intelligence (Power BI).
- Operational Monitoring (Grafana).

### Representative Validation Report

| Validation Parameter | Expected Result |
|---|---|
| Eligible customer records | All approved customers accounted for |
| Duplicate memberships | No unintended duplicates |
| Pre-migration points | Reconciled |
| Post-migration points | Equal to valid pre-migration balances, adjusted only for legitimate concurrent activity |
| Reward balances | Preserved |
| Tier assignment | Platinum for eligible migrated members |
| Non-eligible customers | Existing membership retained |
| Reward earning rate | Correct new rate |
| Customer communication | Triggered only after successful activation |
| Failed records | Identified and handled through an exception process |

### Important Technical Consideration

Customers may continue purchasing or redeeming rewards while migration activities are in progress.

A robust migration approach must account for transactions occurring between the initial data snapshot and final migration completion.

Possible controls include delta synchronization, transaction reconciliation, idempotent migration operations and controlled cutover planning.

## 13. Loyalty Tier Integration Across Customer Channels

### Digital Commerce

Applications:

- Digital Commerce Platform (React.js / Google Cloud).
- Headless CMS (Contentstack).
- Enterprise Loyalty Platform.

Representative capabilities:

- Platinum membership badge.
- Updated membership tier name.
- Current reward earning rate.
- Existing reward balance.
- Premium membership benefits.
- Platinum launch offer visibility.

### Traditional POS

Applications:

- Traditional POS.
- Enterprise Loyalty Platform.
- Promotion Engine.
- Retail Sales Audit (Oracle ReSA).

Representative capabilities:

- Recognition of Platinum customers.
- Display of applicable premium membership information.
- Application of eligible reward earning rules.
- Validation of the Tote Bag offer.
- Recording of customer purchases and offer redemption.

### Self-Checkout

Applications:

- Self-Checkout (SCO).
- Headless CMS (Contentstack).
- Enterprise Loyalty Platform.

Representative capabilities:

- Platinum tier recognition.
- Personalized loyalty messaging.
- Reward balance visibility.
- Premium member engagement.
- Applicable promotional messaging.

The objective was to provide a consistent premium membership experience across eligible customer touchpoints.

## 14. Platinum Welcome & Tote Bag Marketing Campaign

### Business Requirement

Encourage newly promoted Platinum members to revisit physical retail stores by offering an exclusive complimentary Tote Bag.

The campaign was designed to recognize customers as high-value loyalty members while creating an additional opportunity for in-store purchases.

### Application References

- Customer Segmentation (Amperity).
- Marketing Email (Salesforce Marketing Cloud).
- Coupon Management (Koupon Media / Promotion Engine).
- Merchandise Management (Oracle RMS).
- Traditional POS.
- Loyalty Management Platform.
- Campaign Analytics (Power BI).

### Campaign Objectives

- Communicate the Platinum tier upgrade.
- Recognize high-value loyalty customers.
- Highlight enhanced membership benefits.
- Provide an exclusive customer incentive.
- Encourage customers to visit physical retail stores.
- Increase store footfall.
- Create cross-selling opportunities.
- Support Average Order Value growth.
- Improve repeat purchase opportunities.
- Strengthen customer retention.

## 15. End-to-End Marketing Campaign Workflow

```mermaid
flowchart TD

    A["Successfully Migrated Platinum Members"]

    A --> B["Customer Audience Segmentation (Amperity)"]

    B --> C["Validate Customer Communication Preferences"]

    C --> D["Campaign Configuration (Salesforce Marketing Cloud)"]

    D --> E["Generate Eligible Redemption Codes"]

    E --> F["Send Platinum Welcome Email"]

    F --> G["Customer Receives Free Tote Bag Offer"]

    G --> H["Customer Visits Retail Store"]

    H --> I["Present Redemption Code at POS"]

    I --> J["Coupon Validation (Koupon Media / Promotion Engine)"]

    J --> K{"Valid and Eligible Code?"}

    K -->|Yes| L["Redeem Complimentary Tote Bag"]

    K -->|No| M["Display Appropriate Validation Message"]

    L --> N["Optional Additional Store Purchases"]

    N --> O["Apply Eligible Platinum Rewards"]

    O --> P["Sales Transaction Audit (Oracle ReSA)"]

    P --> Q["Campaign Attribution and Analytics (Power BI)"]
```

## 16. Sample Platinum Welcome Email

The following is an independently written example inspired by the campaign objective.

### Subject

Welcome to Platinum — Your Exclusive Gift Awaits

### Email Content

Congratulations! You have been upgraded to our Platinum loyalty tier.

As one of our valued customers, you can now enjoy enhanced rewards on qualifying purchases while retaining your existing earned points and available rewards.

To celebrate your new membership status, we have a complimentary Tote Bag waiting for you.

Visit an eligible retail store and present your redemption code to claim your gift, subject to applicable offer terms and availability.

Thank you for being a valued loyalty member.

### Sample Redemption Code

PLATINUM-DEMO-1001

The content and redemption code are synthetic examples, not original campaign assets.

## 17. Tote Bag Promotion & Redemption Rules

The following are representative product requirements for implementing a controlled redemption campaign.

| Business Rule | Proposed Requirement |
|---|---|
| Customer Eligibility | Successfully activated Platinum member |
| Offer Type | Complimentary promotional merchandise |
| Promotional Product | Tote Bag |
| Redemption Channel | Eligible physical retail store |
| Redemption Code | Valid campaign-specific code |
| Redemption Limit | Configurable according to campaign policy |
| Code Expiration | Configurable campaign validity |
| Duplicate Redemption | Prevent unauthorized repeated redemption |
| Store Availability | Subject to promotional inventory availability |
| Customer Identification | Validate applicable membership requirements |
| Additional Purchase | Optional unless otherwise specified by approved offer terms |
| Reporting | Track offer redemption and associated purchases |

Customer-facing communications should clearly explain applicable redemption conditions.

A complimentary gift should not be represented as requiring an additional purchase unless that condition is explicitly part of the approved offer.

## 18. Application Integration Matrix

| Source Application | Target Application | Representative Data Exchange | Business Purpose |
|---|---|---|---|
| Oracle ReSA | Customer Eligibility Layer | Eligible store purchase history | Spending qualification |
| Manhattan Omni OMS | Customer Eligibility Layer | Eligible digital purchases and returns | Omnichannel qualification |
| Amperity | Migration Layer | Eligible customer segments | Identify Platinum candidates |
| Loyalty Platform | Migration Layer | Customer ID, membership and balances | Preserve existing membership data |
| Migration Layer | Loyalty Platform | Updated tier and migration status | Activate Platinum membership |
| Loyalty Platform | Digital Commerce | Updated tier and rewards information | Display premium membership |
| Loyalty Platform | Traditional POS | Membership status and earning eligibility | Store recognition |
| Loyalty Platform | SCO | Updated customer loyalty information | Premium checkout experience |
| Contentstack | Digital Commerce / SCO | Platinum benefits and promotional content | Customer engagement |
| Loyalty Platform | Amperity | Successfully upgraded customer segment | Campaign audience |
| Amperity | Salesforce Marketing Cloud | Approved customer audience | Targeted communication |
| Promotion Engine | Salesforce Marketing Cloud | Eligible redemption code | Personalized offer |
| Traditional POS | Koupon Media / Promotion Engine | Redemption validation request | Gift eligibility |
| Oracle RMS | Store Inventory Reference | Promotional merchandise information | Tote Bag availability |
| Traditional POS | Oracle ReSA | Redemption and purchase transactions | Sales audit |
| Campaign and Transaction Data | Power BI | Redemption and purchase outcomes | Campaign measurement |
| Integration Components | Grafana | Migration and integration failures | Operational monitoring |

These interfaces are representative and independently reconstructed. Exact vendor connectivity and production integration methods are not claimed.

## 19. Sample API — Platinum Membership Migration

The following API contracts use synthetic data and are not original enterprise API specifications.

### Migration Request

```http
POST /api/v1/loyalty/membership/migrations
Content-Type: application/json
```

```json
{
  "migrationId": "DEMO-MIG-1001",
  "customerId": "DEMO-CUST-1001",
  "membershipId": "DEMO-MEMBER-1001",
  "currentTier": "GOLD",
  "targetTier": "PLATINUM",
  "currentRewardRate": 6,
  "targetRewardRate": 9,
  "qualifyingSpend": 1250.00,
  "currency": "USD",
  "earnedPoints": 8500,
  "availableRewardBalance": 45.00,
  "preserveExistingRewards": true,
  "preserveTransactionHistory": true,
  "idempotencyKey": "DEMO-MIG-1001"
}
```

### Migration Response

```json
{
  "migrationId": "DEMO-MIG-1001",
  "customerId": "DEMO-CUST-1001",
  "membershipId": "DEMO-MEMBER-1001",
  "previousTier": "GOLD",
  "currentTier": "PLATINUM",
  "rewardRate": 9,
  "earnedPoints": 8500,
  "availableRewardBalance": 45.00,
  "rewardReconciliationStatus": "PASSED",
  "migrationStatus": "SUCCESS",
  "welcomeCampaignEligible": true
}
```

### Integration Controls

- Unique migration identifier.
- Customer eligibility validation.
- Restricted authorization.
- Idempotent processing.
- Pre-migration and post-migration balance validation.
- Error logging.
- Audit history.
- Controlled recovery.
- Protection of customer information.

## 20. Sample API — Tote Bag Redemption

### Redemption Validation Request

```http
POST /api/v1/promotions/redemption/validate
Content-Type: application/json
```

```json
{
  "customerId": "DEMO-CUST-1001",
  "membershipTier": "PLATINUM",
  "promotionCode": "PLATINUM-DEMO-1001",
  "storeId": "DEMO-STORE-001",
  "promotionType": "FREE_GIFT",
  "productSku": "DEMO-TOTE-BAG-001",
  "quantity": 1
}
```

### Validation Response

```json
{
  "promotionCode": "PLATINUM-DEMO-1001",
  "customerEligible": true,
  "promotionValid": true,
  "previouslyRedeemed": false,
  "inventoryAvailable": true,
  "eligibleProduct": "TOTE_BAG",
  "discountPercentage": 100,
  "additionalPurchaseRequired": false,
  "redemptionStatus": "VALIDATED"
}
```

Validation does not itself complete redemption.

Final redemption should be confirmed against a successfully completed eligible transaction, with appropriate controls to prevent duplicate usage.

## 21. Cross-Functional Collaboration & My Contribution

| Cross-Functional Team | Application / Responsibility | Product Management Contribution |
|---|---|---|
| Business Leadership | Loyalty Strategy | Align objectives for premium customer recognition |
| Loyalty Product Team | Loyalty Platform | Define Platinum tier and reward requirements |
| Marketing Team | Salesforce Marketing Cloud | Align welcome campaign and customer communication |
| Customer Data Team | Amperity | Define eligible customer segmentation requirements |
| Data Engineering | Customer Migration | Define migration scope and data quality requirements |
| Finance Team | Oracle ReSA / Oracle Finance | Align qualifying spending and reward reconciliation |
| POS Engineering | Traditional POS | Define premium tier recognition and offer redemption requirements |
| SCO Engineering | Self-Checkout | Align applicable loyalty messaging |
| CMS Team | Contentstack | Define Platinum membership content requirements |
| Promotion Team | Koupon Media / Promotion Engine | Define offer eligibility and redemption conditions |
| Merchandising Team | Oracle RMS | Align promotional Tote Bag availability considerations |
| Store Operations | Physical Retail Stores | Align gift redemption and operational readiness |
| Digital Commerce Team | React.js / Google Cloud | Define customer-facing tier information |
| OMS Team | Manhattan Omni OMS | Align relevant purchase and return event dependencies |
| Enterprise Architecture | TIBCO / REST APIs | Identify integration dependencies |
| QA / UAT | End-to-End Testing | Define migration and redemption test scenarios |
| Analytics Team | Power BI | Establish campaign and loyalty success metrics |
| Customer Support | Membership Support | Identify customer queries and exception handling requirements |
| Information Security | Customer Data Protection | Establish appropriate privacy and access controls |

As a Product Manager, my role was to connect loyalty strategy, customer experience, marketing campaigns, migration requirements and technical delivery.

The wider collaboration matrix illustrates the relevant enterprise delivery responsibilities rather than claiming personal ownership of every application or team.

## 22. Representative Product Requirements

| ID | Product Requirement | Application Reference | Priority |
|---|---|---|---|
| FR-001 | Introduce Platinum membership tier | Loyalty Platform | P0 |
| FR-002 | Configure 9% reward earning rate | Loyalty Platform | P0 |
| FR-003 | Identify eligible Gold members | Amperity / Loyalty Platform | P0 |
| FR-004 | Validate qualifying customer spending | Oracle ReSA / Manhattan OMS | P0 |
| FR-005 | Migrate eligible membership records | Data Migration Layer | P0 |
| FR-006 | Preserve previously earned points | Loyalty Platform | P0 |
| FR-007 | Preserve available reward balances | Loyalty Platform | P0 |
| FR-008 | Maintain historical customer transactions | Loyalty Platform | P0 |
| FR-009 | Prevent duplicate migration | Integration Layer | P0 |
| FR-010 | Update customer-facing tier information | Digital Commerce / POS / SCO | P0 |
| FR-011 | Publish Platinum membership benefits | Contentstack | P1 |
| FR-012 | Create approved Platinum customer segment | Amperity | P0 |
| FR-013 | Send Platinum welcome campaign | Salesforce Marketing Cloud | P0 |
| FR-014 | Generate eligible Tote Bag redemption code | Promotion Engine | P0 |
| FR-015 | Validate redemption code | Koupon Media / Promotion Engine | P0 |
| FR-016 | Prevent unauthorized duplicate redemption | Promotion Engine | P0 |
| FR-017 | Support in-store gift redemption | Traditional POS | P0 |
| FR-018 | Capture additional store purchases | Oracle ReSA / POS | P1 |
| FR-019 | Measure campaign performance | Power BI | P1 |
| FR-020 | Monitor migration failures | Grafana | P0 |
| FR-021 | Support controlled migration recovery | Migration Layer | P0 |
| FR-022 | Respect marketing consent preferences | SFMC / Amperity | P0 |

## 23. User Stories & Acceptance Criteria

### User Story 1 — Platinum Membership Upgrade

As an eligible Gold member, I want to be automatically upgraded to Platinum so that I can access enhanced membership benefits.

Acceptance Criteria:

- Existing Gold membership is validated.
- Approved qualifying spending requirements are satisfied.
- Customer membership is updated to Platinum.
- The applicable new reward earning rate is activated.
- Existing membership identifier remains associated with the customer.

### User Story 2 — Reward Balance Preservation

As a loyalty customer, I want my previously earned rewards to remain available after migration.

Acceptance Criteria:

- Existing valid loyalty points are preserved.
- Available reward balances are reconciled.
- Historical transactions remain available.
- No duplicate rewards are credited.
- Legitimate transactions occurring during migration are accounted for.

### User Story 3 — Platinum Recognition

As a Platinum member, I want my upgraded status to be recognized across eligible shopping channels.

Acceptance Criteria:

- Updated membership tier is visible.
- Applicable premium benefits are displayed.
- Existing loyalty account is recognized.
- Customer-facing applications display consistent membership information.

### User Story 4 — Complimentary Tote Bag

As a newly upgraded Platinum member, I want to receive an exclusive gift offer so that I feel recognized as a valued customer.

Acceptance Criteria:

- Successfully migrated eligible members are selected.
- Approved customer communication is triggered.
- Valid redemption information is included.
- Applicable offer terms are communicated.
- Duplicate campaign processing is controlled.

### User Story 5 — Store Redemption

As a store associate, I want to validate the Tote Bag offer so that eligible Platinum members can receive their complimentary gift.

Acceptance Criteria:

- Redemption code is validated.
- Applicable customer eligibility is confirmed.
- Promotional product availability is considered.
- Unauthorized repeat redemption is prevented.
- Successful redemption is recorded.

## 24. Data Migration & UAT Scenarios

| Test Scenario | Expected Result |
|---|---|
| Gold member above qualifying threshold | Eligible for Platinum |
| Gold member exactly at threshold | Evaluated according to approved boundary rule |
| Gold member below threshold | Existing tier retained |
| Inactive customer membership | Handled according to eligibility rules |
| Existing customer with available rewards | Rewards preserved |
| Existing customer with accumulated points | Points preserved |
| Customer with recent eligible return | Qualifying spending recalculated where applicable |
| Duplicate migration request | No duplicate membership or reward creation |
| Migration fails midway | Controlled recovery or rollback |
| Purchase occurs during migration | Transaction reconciled |
| Reward redemption occurs during migration | Updated balance reconciled |
| USA customer migration | Correct applicable market rules |
| Canada customer migration | Correct applicable market and currency rules |
| Customer accesses digital account | Platinum status displayed |
| Customer identifies account at POS | Updated membership recognized |
| Customer accesses SCO | Applicable Platinum information displayed |
| Valid Tote Bag code | Eligible redemption allowed |
| Previously redeemed code | Unauthorized duplicate redemption prevented |
| Expired code | Appropriate rejection message |
| Gift unavailable at store | Applicable availability or exception process |
| Customer marketing consent unavailable | Promotional communication suppressed |
| Campaign trigger duplicated | Duplicate communication prevented |
| Loyalty application unavailable | Approved fallback behavior |

## 25. Product Launch & Migration Roadmap

```mermaid
flowchart TD

    A["Business Discovery and Loyalty Strategy"]

    A --> B["Define Platinum Tier and Reward Rules"]

    B --> C["Identify Eligible Gold Members"]

    C --> D["Application Dependency Mapping"]

    D --> E["Customer Data Migration Planning"]

    E --> F["Pre-Migration Points and Balance Validation"]

    F --> G["Configure Platinum Membership"]

    G --> H["Execute Controlled Migration"]

    H --> I["Post-Migration Reconciliation"]

    I --> J["Validate Digital Commerce, POS and SCO"]

    J --> K["Configure Tote Bag Campaign"]

    K --> L["End-to-End UAT"]

    L --> M["Operational Readiness"]

    M --> N["USA and Canada Launch"]

    N --> O["Campaign and Store Redemption Monitoring"]

    O --> P["Business Performance Measurement"]
```

This is a representative delivery framework and does not reproduce the original internal rollout schedule.

## 26. Customer Journey — From Gold to Platinum

```mermaid
flowchart LR

    A["Existing Gold Customer"]

    A --> B["Qualifies for Platinum"]

    B --> C["Automatic Membership Upgrade"]

    C --> D["Existing Rewards Preserved"]

    D --> E["Enhanced Reward Benefits"]

    E --> F["Personalized Welcome Email"]

    F --> G["Free Tote Bag Offer"]

    G --> H["Physical Store Visit"]

    H --> I["Gift Redemption"]

    I --> J["Opportunity for Additional Purchase"]

    J --> K["Continued Loyalty Engagement"]
```

## 27. Business KPIs & Success Measurement

| KPI | Business Objective | Measurement Reference |
|---|---|---|
| Eligible Customer Migration Rate | Validate migration completeness | Loyalty Platform |
| Reward Reconciliation Accuracy | Protect existing customer rewards | Loyalty Platform / Finance |
| Platinum Active Member Rate | Measure premium membership engagement | Amperity |
| Campaign Email Delivery Rate | Measure campaign reach | Salesforce Marketing Cloud |
| Email Engagement Rate | Evaluate customer interest | Salesforce Marketing Cloud |
| Tote Bag Redemption Rate | Measure campaign participation | Promotion Engine / POS |
| Incremental Store Footfall | Measure additional store visits | Store Analytics |
| Purchase Attachment Rate | Measure purchases associated with gift redemption | POS / Oracle ReSA |
| Average Order Value (AOV) | Measure average purchase value | Oracle ReSA / Power BI |
| Repeat Purchase Rate | Evaluate customer retention | Amperity / Power BI |
| Customer Lifetime Value | Evaluate long-term loyalty value | Amperity / Analytics |
| Customer Satisfaction | Assess perceived membership value | Customer Feedback |
| Incremental Gross Profit | Validate commercial performance | Oracle Finance / Power BI |
| Reward Program Expense | Monitor cost of enhanced rewards | Finance |
| Campaign Net Contribution | Evaluate overall financial value | Finance / Power BI |

### KPI Formulas

Migration Success Rate =

Successfully Migrated Members / Eligible Members x 100

Tote Bag Redemption Rate =

Unique Successful Redemptions / Eligible Customers Receiving the Offer x 100

Purchase Attachment Rate =

Gift Redemption Transactions With Additional Purchases / Total Gift Redemption Transactions x 100

Average Order Value =

Total Purchase Revenue / Number of Purchase Transactions

Incremental Store Footfall =

Observed Store Visits - Expected Store Visits Without the Campaign

Repeat Purchase Rate =

Customers Making Repeat Purchases / Total Purchasing Customers x 100

Campaign impact should be measured against an appropriate comparison group or historical baseline.

Gift redemption count alone should not be interpreted as incremental store footfall.

## 28. Illustrative Financial Business Case

The following example demonstrates how the campaign's commercial contribution could be evaluated.

All numbers are independently created hypothetical assumptions.

| Parameter | Assumed Value |
|---|---:|
| Platinum Customers Receiving Campaign | 50,000 |
| Gift Redemption Rate | 20% |
| Total Gift Redemptions | 10,000 |
| Redemption Visits With Additional Purchases | 60% |
| Purchase Transactions | 6,000 |
| Average Order Value | $65 |
| Associated Purchase Revenue | $390,000 |
| Assumed Incremental Revenue Share | 60% |
| Estimated Incremental Revenue | $234,000 |
| Gross Margin | 40% |
| Incremental Gross Profit | $93,600 |
| Tote Bag Cost per Unit | $3 |
| Total Gift Cost | $30,000 |
| Campaign and Operating Costs | $10,000 |
| Incremental Platinum Reward Expenses | $15,000 |
| Estimated Net Campaign Contribution | $38,600 |

### Financial Calculation

Incremental Gross Profit:

$234,000 x 40% = $93,600

Total Incremental Costs:

$30,000 + $10,000 + $15,000 = $55,000

Estimated Net Campaign Contribution:

$93,600 - $55,000 = $38,600

Illustrative Campaign ROI:

$38,600 / $55,000 x 100 = 70.18%

This calculation excludes any unaccounted implementation costs and uses assumed incremental revenue attribution.

The actual financial evaluation should also consider:

- Incremental reward expenses beyond the campaign period.
- Reward liability.
- Store operational costs.
- Promotional inventory availability.
- Customers who would have purchased without the campaign.
- Customer retention over time.
- Migration and technology implementation costs.
- Incremental contribution rather than total attributed revenue.

No actual client financial performance is disclosed.

## 29. Risks & Mitigation

| Risk | Proposed Mitigation |
|---|---|
| Incorrect Platinum eligibility | Approved deterministic qualification rules |
| Loss of existing points | Pre-migration and post-migration reconciliation |
| Incorrect reward balances | Financial and loyalty balance validation |
| Duplicate customer migration | Unique migration IDs and idempotent processing |
| Concurrent purchase during migration | Delta synchronization and reconciliation |
| Incorrect tier across channels | Application synchronization and end-to-end validation |
| Incorrect reward earning rate | Version-controlled business rules |
| Duplicate Tote Bag redemption | Code validation and redemption controls |
| Gift unavailable at store | Promotional inventory readiness and exception process |
| Excessive reward program expenses | Financial modeling and continuous monitoring |
| Incorrect customer communication | Audience validation and consent controls |
| Customer confusion | Clear Platinum benefits and offer information |
| Weak campaign attribution | Comparison groups and transaction linkage |
| Customer data exposure | Access controls and data minimization |

## 30. Project Contribution & Business Value

This professional initiative involved introducing a new Platinum loyalty tier across the USA and Canada markets, migrating eligible Gold customers and preserving their previously earned loyalty rewards.

The initiative combined:

- Premium membership strategy.
- Customer eligibility and segmentation.
- Membership data migration.
- Existing points and reward balance preservation.
- New tier activation.
- Updated reward earning benefits.
- Omnichannel customer recognition.
- Personalized marketing communication.
- Complimentary Tote Bag redemption.
- Physical retail store engagement.

### Business Value Created

The Platinum tier created an additional level of recognition for high-value loyalty members and provided enhanced earning benefits.

The complimentary Tote Bag campaign created an opportunity to reconnect premium customers with physical retail stores and encourage further shopping engagement.

### Intended Commercial Outcomes

- Increased store footfall.
- Increased opportunities for additional purchases.
- Improved Average Order Value.
- Stronger customer retention.
- Higher repeat purchase potential.
- Improved loyalty engagement.
- Stronger premium customer recognition.
- Improved customer satisfaction.
- Increased long-term customer value.

Measured financial impact and specific customer growth figures are not disclosed.

## 31. Skills & Application Familiarity Demonstrated

### Product Management & Leadership

- Enterprise Product Management.
- Technical Product Management.
- Loyalty Product Strategy.
- Customer Lifecycle Management.
- Customer Retention Strategy.
- Customer Segmentation.
- Product Launch Management.
- Cross-Functional Leadership.
- Data Migration Requirements.
- Enterprise Application Integration.
- Product Requirements and Acceptance Criteria.
- UAT and Operational Readiness.
- Marketing Campaign Planning.
- Financial Business Case Development.
- Business KPI Measurement.

### Enterprise Application References

- Customer Data Platform (Amperity).
- Headless Content Management (Contentstack).
- Marketing Automation (Salesforce Marketing Cloud).
- Order Management (Manhattan Omni OMS).
- Retail Merchandise Management (Oracle RMS).
- Retail Sales Audit (Oracle ReSA).
- Coupon Validation (Koupon Media).
- Enterprise Integration (TIBCO).
- Retail Point of Sale (Traditional POS).
- Self-Checkout (SCO).
- Transactional Email (SendGrid).
- Transactional SMS (Twilio).
- Marketing SMS (Attentive).
- Customer Experience Analytics (Quantum Metric).
- Business Intelligence (Power BI).
- Operational Monitoring (Grafana).

Application references demonstrate relevant domain familiarity and product integration understanding. They do not imply direct implementation ownership of every listed platform.

## 32. Future Independent Working Prototype

An independently developed Platinum Loyalty Management prototype could demonstrate:

- Customer membership dashboard.
- Gold and Platinum tier configuration.
- Customer eligibility evaluation.
- Batch customer migration simulation.
- Loyalty points preservation.
- Reward balance reconciliation.
- Membership tier upgrade.
- Platinum welcome campaign.
- Synthetic promotional code generation.
- Tote Bag redemption.
- Store purchase simulation.
- Average Order Value calculation.
- Campaign ROI dashboard.
- Migration exception reporting.

The prototype would use synthetic customer information and independently developed code.

## Confidentiality & Disclaimer

This independently prepared professional case study is based on experience in enterprise retail loyalty transformation, customer data migration, product management and customer engagement.

Client identity has been excluded.

Application names are included as technology references. Architecture diagrams, sample APIs, migration controls, customer data, financial projections, product requirements and UAT scenarios are independently reconstructed and illustrative.

No proprietary source code, confidential production architecture, customer records or internal enterprise documents are reproduced.

Hypothetical financial projections are not represented as actual business achievements.

---

Author: Pranab Sarkar

Senior Product Manager | Product Engineering Leader | Digital Transformation

[LinkedIn](https://www.linkedin.com/in/pranab-sarkar-0b588446/) | [GitHub](https://github.com/pranabsarkar2008-boop)
