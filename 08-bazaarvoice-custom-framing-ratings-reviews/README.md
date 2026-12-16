# Bazaarvoice Integration — Custom Framing Ratings, Reviews & Automated Customer Engagement

![Domain](https://img.shields.io/badge/Domain-Omnichannel%20Retail-blue)
![Integration](https://img.shields.io/badge/Integration-Bazaarvoice-orange)
![Product](https://img.shields.io/badge/Product-Custom%20Framing-green)
![Automation](https://img.shields.io/badge/Process-Backend%20Automation-purple)
![Experience](https://img.shields.io/badge/Experience-UI%20UX-blue)
![Role](https://img.shields.io/badge/Role-Senior%20Product%20Manager-orange)

## 1. Project Overview

| Parameter | Details |
|---|---|
| Organization | Techblocks |
| Client | North American Retail Client |
| Role | Senior Product Manager |
| Product | Custom Framing |
| Project | Bazaarvoice Ratings and Reviews Integration |
| Primary Application | Bazaarvoice (BV) |
| Order Management Reference | Manhattan Omni OMS |
| Digital Commerce | React.js |
| Communication Reference | SendGrid / Bazaarvoice Review Request Email |
| Automation | Scheduled Backend Batch Jobs |
| Initial Review Request | After completion of the 15-day post-pickup cancellation window |
| Follow-up Communication | 7 days after initial review request if no response |
| Content Moderation | Bazaarvoice |
| Review Display | Latest Reviews First |
| Business Objective | Increase authentic customer reviews, customer confidence and product engagement |

## 2. Executive Summary

As part of the Custom Framing digital transformation initiative, I worked on integrating Bazaarvoice Ratings and Reviews into the customer-facing website.

Custom Framing differs from conventional retail products because customers personalize their framing requirements, place orders online and collect completed products from physical retail stores.

Collecting customer feedback immediately after order placement would not necessarily reflect the customer's experience with the completed product.

We therefore introduced an automated post-purchase customer engagement workflow that initiated review requests after the customer had collected the completed Custom Framing order and the applicable 15-day cancellation window had ended.

The solution included:

- Online Custom Framing order placement.
- Physical store pickup confirmation.
- A 15-day post-pickup waiting period.
- Scheduled backend job automation.
- Automatic selection of eligible customer orders.
- Automated review and rating request emails.
- Customer review submission.
- Bazaarvoice authenticity checks and content moderation.
- Publication of approved reviews on the website.
- Follow-up communication after seven days for non-responding customers.
- UI/UX transformation of the Ratings and Reviews section.

The project connected order management, customer communication, third-party SaaS integration, backend automation and digital customer experience.

## 3. Business Problem

### Customer Experience Challenges

- Limited visibility of authentic Custom Framing customer experiences.
- Difficulty evaluating product quality before placing a customized order.
- Insufficient product ratings and customer reviews.
- Limited confidence when purchasing personalized products online.
- Lack of a structured feedback collection journey.

### Operational Challenges

- Manual identification of customers eligible to submit reviews.
- Risk of requesting feedback before customers receive their products.
- Potential review requests for cancelled orders.
- Lack of an automated follow-up mechanism.
- Manual coordination between order management and marketing teams.
- Need for review authenticity checks and content moderation.
- Inconsistent presentation of customer feedback on the website.

### Business Opportunity

Introduce an automated post-pickup review collection solution that gathers genuine customer feedback and displays approved reviews on the Custom Framing website.

## 4. Product Vision

Build a reliable and customer-centric Ratings and Reviews ecosystem that collects feedback after the completed Custom Framing purchase experience.

The product should:

- Identify eligible completed orders automatically.
- Respect the applicable post-pickup cancellation window.
- Send review requests without manual intervention.
- Provide a simple review submission experience.
- Remind customers who have not responded.
- Route submitted reviews through Bazaarvoice moderation.
- Publish approved customer reviews automatically.
- Display recent reviews prominently.
- Improve customer confidence and product transparency.
- Reduce operational dependency on manual review collection.

## 5. My Role & Responsibilities

As a Senior Product Manager, I worked on the end-to-end product requirements for Bazaarvoice integration and automated customer review collection.

My contribution included:

- Understanding the complete Custom Framing customer journey.
- Identifying store pickup as the relevant starting point for review eligibility.
- Defining the 15-day post-pickup waiting period.
- Aligning automated review request requirements with the cancellation policy.
- Defining backend job selection requirements.
- Working with engineering stakeholders on order eligibility and communication triggers.
- Coordinating Bazaarvoice integration requirements.
- Defining customer review submission requirements.
- Aligning review moderation and publication workflows.
- Defining the seven-day follow-up communication requirement.
- Collaborating with UI/UX teams on the Ratings and Reviews section.
- Defining star rating, written review and customer remarks display requirements.
- Establishing newest-first review sorting requirements.
- Aligning product requirements with customer experience and business objectives.
- Supporting cross-functional product delivery.

My role was to connect business requirements, customer experience, third-party application capabilities and engineering execution.

## 6. Application Landscape & Integration Responsibilities

| Business Function | Application Name | What the Application Does | Integration Purpose |
|---|---|---|---|
| Custom Framing Commerce | React.js Website | Supports online Custom Framing customer journeys | Order placement and review display |
| Order Management | Manhattan Omni OMS | Manages enterprise order lifecycle and fulfillment status | Reference for identifying completed and collected orders |
| Custom Framing Design | Design Hub | Supports Custom Framing design-related workflows | Relevant Custom Framing application context |
| Manufacturing Operations | Artistree / Syteline ERP | Supports custom manufacturing and operational processes | Relevant framing production context |
| Store Fulfillment | Manhattan Store App | Supports store fulfillment activities | Reference for store pickup confirmation |
| Customer Ratings and Reviews | Bazaarvoice | Collects, moderates and distributes customer-generated content | Primary review integration platform |
| Review Request Email | Bazaarvoice RRE / SendGrid | Supports automated review invitation communications | Sends initial review request |
| Review Reminder | Bazaarvoice RRR / Email Integration | Supports follow-up review communications | Sends reminder to non-responding customers |
| Review Display | Bazaarvoice Conversations API | Provides access to ratings and review content | Reference for displaying approved reviews |
| Enterprise Integration | TIBCO / REST APIs | Supports enterprise application communication | Reference for authorized order and review data exchange |
| Backend Automation | Scheduled Batch Job | Executes configured business processes | Identifies eligible orders and triggers review requests |
| Headless Content Management | Contentstack | Manages structured digital content | Optional reference for surrounding webpage content |
| Digital Experience Analytics | Quantum Metric | Supports customer journey analysis | Measures review section engagement |
| Business Intelligence | Power BI | Provides reporting and analytics | Measures review collection and operational KPIs |
| Application Monitoring | Grafana | Supports operational monitoring | Monitors backend job and integration failures |
| Product Design | Figma | Supports UI/UX design and prototyping | Reference for review section design |
| Product Delivery | Jira / Confluence | Supports backlog management and documentation | Product requirements and cross-functional delivery |

Bazaarvoice is the central confirmed integration in this project.

Supporting applications are relevant technology references. Exact historical email delivery ownership, backend scheduler technology and vendor API versions are not confirmed or disclosed.

## 7. Traditional Review Collection — AS-IS

```mermaid
flowchart TD

    A["Customer Places Custom Framing Order"]

    A --> B["Custom Framing Production"]

    B --> C["Customer Collects Order from Store"]

    C --> D["No Consistent Automated Feedback Trigger"]

    D --> E["Limited Customer Review Collection"]

    E --> F["Insufficient Product Feedback"]

    F --> G["Limited Customer Confidence"]
```

This illustrates the business opportunity rather than an exact historical production architecture.

## 8. Automated Review Collection Architecture — TO-BE

```mermaid
flowchart TD

    A["Online Custom Framing Order"]

    A --> B["Order Management (Manhattan Omni OMS)"]

    B --> C["Custom Framing Production (Artistree / Design Hub)"]

    C --> D["Order Ready for Store Pickup"]

    D --> E["Customer Collects Completed Order"]

    E --> F["Record Confirmed Pickup Date"]

    F --> G["15-Day Post-Pickup Waiting Period"]

    G --> H["Scheduled Backend Batch Job"]

    H --> I{"Eligible Completed Order?"}

    I -->|No| J["Exclude or Reevaluate Order"]

    I -->|Yes| K["Review Request Email (Bazaarvoice RRE / Email Integration)"]

    K --> L{"Customer Submits Review?"}

    L -->|Yes| M["Ratings and Review Submission (Bazaarvoice)"]

    L -->|No after 7 Days| N["Review Reminder Email (Bazaarvoice RRR)"]

    N --> O{"Customer Responds?"}

    O -->|Yes| M

    O -->|No| P["Complete Reminder Workflow"]

    M --> Q["Authenticity Checks and Content Moderation (Bazaarvoice)"]

    Q --> R{"Review Approved?"}

    R -->|Yes| S["Approved Review Available for Publication"]

    R -->|No| T["Moderation Rejection or Further Review"]

    S --> U["Website Review Integration (Bazaarvoice API / Display Component)"]

    U --> V["Custom Framing Website (React.js)"]

    V --> W["Latest Reviews First"]

    V --> X["Customer Experience Analytics (Quantum Metric / Power BI)"]
```

This independently reconstructed reference architecture illustrates the confirmed business workflow and relevant application responsibilities.

## 9. Phase 1 — Custom Framing Order Placement and Store Pickup

### Applications

- Custom Framing Website (React.js).
- Order Management (Manhattan Omni OMS).
- Custom Framing Design (Design Hub).
- Manufacturing Operations (Artistree).
- Store Fulfillment Application.

### Customer Journey

1. Customer accesses the Custom Framing website.
2. Customer selects and personalizes framing requirements.
3. Customer places the order online.
4. The Custom Framing order is processed.
5. The completed product becomes available for store pickup.
6. Customer visits the selected store.
7. Customer collects the completed product.
8. The applicable order record reflects confirmed pickup completion.
9. The review eligibility waiting period begins.

### Critical Product Decision

The review request must be based on the actual pickup completion date rather than:

- Order creation date.
- Payment date.
- Manufacturing completion date.
- Ready-for-pickup date.
- Initial order confirmation date.

This ensures that customers have experienced the completed product before receiving a review invitation.

## 10. Phase 2 — 15-Day Cancellation Window

### Business Requirement

Customers were allowed to cancel eligible Custom Framing orders within the applicable 15-day post-pickup window.

The automated review collection workflow therefore needed to wait until this period was completed.

### Representative Eligibility Logic

| Condition | Required Outcome |
|---|---|
| Product Type | Custom Framing |
| Order Status | Eligible completed order |
| Pickup Status | Confirmed |
| Actual Pickup Date | Available |
| Post-Pickup Cancellation Window | Completed |
| Cancellation Status | Not cancelled |
| Review Request Status | Not previously sent |
| Customer Contact Information | Valid |
| Communication Eligibility | Satisfied |

### Important Design Consideration

The waiting period determines eligibility for this automated invitation campaign.

It should not be used to prevent customers from voluntarily submitting legitimate negative feedback or reviews through other supported channels.

Review solicitation and moderation should remain sentiment-neutral.

## 11. Phase 3 — Scheduled Backend Job Automation

### Business Purpose

Automatically identify eligible Custom Framing orders without requiring manual customer selection by the merchant or customer engagement teams.

### Application References

- Order History (Manhattan Omni OMS).
- Scheduled Backend Batch Job.
- Enterprise Integration (TIBCO / REST APIs).
- Review Collection (Bazaarvoice).
- Email Communication Integration.

### Backend Job Responsibilities

- Retrieve completed Custom Framing orders.
- Identify confirmed store pickup dates.
- Calculate review eligibility dates.
- Validate that the cancellation window has completed.
- Exclude cancelled or otherwise ineligible orders.
- Verify whether the initial review request has already been sent.
- Select eligible customers.
- Generate review invitation records.
- Trigger the communication integration.
- Record processing results.
- Prevent duplicate communication.
- Identify failed records for controlled recovery.

### Illustrative Backend Selection Logic

```sql
SELECT
    order_id,
    order_item_id,
    customer_id,
    product_id,
    pickup_completed_at,
    review_eligible_at
FROM demo_custom_framing_orders
WHERE product_type = 'CUSTOM_FRAMING'
  AND pickup_status = 'COMPLETED'
  AND review_eligible_at <= CURRENT_TIMESTAMP
  AND cancellation_status = 'NOT_CANCELLED'
  AND initial_review_sent_at IS NULL
  AND review_submitted_at IS NULL
  AND communication_eligible = TRUE;
```

This is synthetic SQL created independently for demonstration.

The eligibility timestamp must be calculated using the approved cancellation-window policy, market timezone and exact boundary conditions.

Before dispatch, the system should revalidate current order eligibility to account for changes occurring after initial batch selection.

The actual database schema, scheduler and production SQL are not disclosed.

## 12. Phase 4 — Automated Review Request Email

### Applications

- Review Request Email (Bazaarvoice RRE).
- Email Delivery Integration (SendGrid — reference).
- Customer Order Management (Manhattan Omni OMS).

### Business Requirement

Send eligible customers a personalized email requesting feedback on their completed Custom Framing purchase.

### Representative Communication Data

| Data Attribute | Purpose |
|---|---|
| Customer Reference | Identifies eligible customer |
| Customer Email | Delivers review invitation |
| Internal Order ID | Links review invitation to purchase |
| Order Item ID | Identifies purchased item |
| Bazaarvoice Product ID | Associates review with correct product |
| Product Name | Provides customer context |
| Pickup Completion Date | Supports eligibility calculation |
| Review Invitation ID | Tracks communication |
| Review Submission URL | Allows customer to submit feedback |
| Market and Locale | Supports appropriate communication |

### Sample Customer Email

Subject: How was your Custom Framing experience?

Thank you for choosing our Custom Framing service.

Now that you have collected your completed frame, we would love to hear about your experience.

Please share your honest feedback and rate your purchase to help other customers make informed decisions.

Rate Your Experience

Thank you for your time and feedback.

This is an independently written communication example, not an original client email template.

## 13. Phase 5 — Customer Review Submission

### Primary Application

Customer Ratings and Reviews (Bazaarvoice).

### Customer Journey

1. Customer receives the review request email.
2. Customer selects the review submission link.
3. The appropriate Custom Framing review form opens.
4. Customer selects an overall star rating.
5. Customer provides written feedback or remarks.
6. Customer completes applicable verification requirements.
7. Customer submits the review.
8. Bazaarvoice receives the submitted content.
9. The review proceeds through the moderation workflow.

### Representative Review Form

| Field | Requirement |
|---|---|
| Product | Relevant Custom Framing product or service |
| Overall Rating | 1 to 5 stars |
| Review Title | According to configured form requirements |
| Review Description | Customer's written experience |
| Customer Remarks | Written feedback |
| Display Name | Customer-selected public name |
| Verification | According to configured Bazaarvoice requirements |
| Submission Date | Recorded automatically |
| Terms Acceptance | According to applicable submission policy |

The review experience should encourage honest feedback regardless of the customer's rating.

## 14. Phase 6 — Bazaarvoice Authenticity and Content Moderation

### What Bazaarvoice Does

Bazaarvoice provides technology for collecting and moderating customer-generated ratings and reviews.

Submitted content is evaluated against applicable authenticity standards and content moderation policies before it becomes available for publication.

### Representative Moderation Considerations

- Authenticity indicators.
- Duplicate or suspicious content.
- Spam.
- Inappropriate language.
- Personal or sensitive information.
- Content relevance.
- Compliance with applicable submission guidelines.
- Configured customer verification requirements.

### Moderation Workflow

```mermaid
flowchart TD

    A["Customer Submits Rating and Review"]

    A --> B["Review Collection (Bazaarvoice)"]

    B --> C["Authenticity Screening"]

    C --> D["Content Moderation"]

    D --> E{"Moderation Outcome"}

    E -->|Approved| F["Approved Review Available for Display"]

    E -->|Rejected| G["Review Excluded Under Moderation Policy"]

    E -->|Further Review Required| H["Additional Moderation"]

    H --> D

    F --> I["Custom Framing Website"]

    I --> J["Update Rating and Review Display"]
```

### Important Product Principles

- Moderation must not reject legitimate reviews solely because they are negative.
- One-star and five-star reviews must follow the same applicable moderation policies.
- Authenticity checks reduce the risk of fraudulent content but do not guarantee that every approved review is factually correct.
- Verified purchase indicators should only appear when supported by the available verification data.

## 15. Phase 7 — Automated Seven-Day Follow-up Email

### Business Requirement

If the customer does not submit a review after receiving the initial invitation, send an automated follow-up email after seven days.

### Application References

- Review Request Reminder (Bazaarvoice RRR).
- Scheduled Backend Automation.
- Review Submission Status (Bazaarvoice).
- Email Communication Integration.

### Reminder Eligibility Conditions

- Initial review request was successfully sent.
- Seven days have elapsed since the initial communication.
- No applicable review has been submitted.
- No reminder has already been sent.
- Customer remains eligible for communication.
- Current order status remains eligible for the campaign.

### Critical Product Decision

A customer who has already submitted a review should not receive a reminder merely because their review is still awaiting moderation.

Review submission status and publication status must be treated as separate business states.

### Illustrative Reminder Selection Logic

```sql
SELECT
    order_id,
    customer_id,
    review_invitation_id,
    initial_review_sent_at
FROM demo_review_invitation_tracker
WHERE initial_review_sent_at <=
      CURRENT_TIMESTAMP - INTERVAL '7 days'
  AND review_submitted_at IS NULL
  AND reminder_sent_at IS NULL
  AND communication_eligible = TRUE
  AND order_eligible = TRUE;
```

The example assumes the internal tracking layer receives the necessary submission information or equivalent reminder eligibility status from the review platform.

This is not original production SQL.

### Sample Reminder Email

Subject: We would love your Custom Framing feedback

We hope you are enjoying your Custom Framing purchase.

If you have not already shared your experience, we would appreciate your honest rating and review.

Your feedback helps other customers and helps us improve our service.

Share Your Feedback

Thank you for choosing us.

## 16. Complete Review Collection Timeline

| Milestone | Business Event |
|---|---|
| Day 0 | Customer collects completed Custom Framing order |
| Day 1–15 | Applicable cancellation window |
| After Day 15 | Order becomes eligible for review invitation |
| Next Eligible Job Run | Initial automated review request email |
| Customer Response | Review submitted to Bazaarvoice |
| No Response After 7 Days | Automated follow-up email |
| Review Submitted | Bazaarvoice moderation begins |
| Review Approved | Review becomes available for website publication |
| Website Refresh | Approved rating and review displayed |

The reminder date is calculated from the actual initial email send time, not from the order date.

Exact dispatch timing depends on batch execution, communication processing and approved business rules.

## 17. End-to-End Sequence Diagram

```mermaid
sequenceDiagram

    participant C as Customer
    participant O as Order Management (Manhattan OMS)
    participant S as Store Pickup
    participant J as Scheduled Backend Job
    participant E as Email Integration
    participant B as Bazaarvoice
    participant W as Custom Framing Website

    C->>W: Place Custom Framing order

    W->>O: Submit order information

    C->>S: Collect completed product

    S->>O: Confirm customer pickup

    Note over O,J: Wait until 15-day cancellation window ends

    J->>O: Retrieve eligible completed orders

    O-->>J: Return eligible order information

    J->>E: Trigger initial review request

    E-->>C: Send review invitation email

    alt Customer submits review

        C->>B: Submit rating and remarks

        B->>B: Authenticity checks and moderation

    else No review submitted after 7 days

        J->>B: Evaluate reminder eligibility

        J->>E: Trigger eligible follow-up email

        E-->>C: Send reminder email

        opt Customer responds to reminder

            C->>B: Submit rating and remarks

            B->>B: Authenticity checks and moderation

        end

    end

    opt Review approved

        W->>B: Retrieve approved reviews

        B-->>W: Return ratings and review content

        W->>W: Sort newest reviews first

        W-->>C: Display updated reviews

    end
```

## 18. Phase 8 — Website Ratings and Reviews UI/UX

### Applications

- Ratings and Reviews Platform (Bazaarvoice).
- Digital Commerce Frontend (React.js).
- Review Display API or Hosted Display Component (Bazaarvoice).
- UI/UX Design Reference (Figma).
- Customer Experience Analytics (Quantum Metric).

### My Product Management Contribution

I worked on defining the customer-facing Ratings and Reviews section for the Custom Framing website.

The objective was to present customer feedback in a structured, accessible and understandable format.

### UI/UX Components

| Component | Product Requirement |
|---|---|
| Overall Rating | Display average customer rating |
| Star Rating | Display rating using a five-star scale |
| Total Reviews | Display applicable review count |
| Rating Distribution | Show breakdown by star rating where supported |
| Review Title | Display customer-provided review title |
| Written Review | Display approved customer feedback |
| Customer Remarks | Present applicable written comments |
| Review Date | Display submission date |
| Reviewer Name | Display approved public name |
| Verified Purchase | Display only when supported by verification data |
| Default Sorting | Most Recent First |
| Additional Sorting | Highest, Lowest or Most Helpful — optional |
| Pagination | Load additional reviews efficiently |
| Responsive Design | Support desktop and mobile experiences |
| Accessibility | Provide screen-reader-friendly rating information |
| Empty State | Display appropriate message when no reviews exist |
| Error State | Handle review service failure gracefully |

### Review Sorting Requirement

The latest approved customer reviews should appear at the top of the Ratings and Reviews section.

Sorting should use the relevant review submission timestamp in descending order.

Illustrative sorting parameter:

```text
Sort=SubmissionTime:desc
```

## 19. Illustrative UI/UX Wireframe

```text
--------------------------------------------------
            CUSTOMER RATINGS & REVIEWS
--------------------------------------------------

                 4.8 out of 5
                 ★ ★ ★ ★ ★

                248 Customer Reviews

5 Stars     ███████████████████   88%
4 Stars     ██                     7%
3 Stars     █                      3%
2 Stars     ▏                      1%
1 Star      ▏                      1%

Sort By: Most Recent ▼

--------------------------------------------------

★★★★★  Beautiful Framing Experience

Verified Purchase
Submitted: December 15

The frame looks excellent, and the store pickup
experience was very convenient.

--------------------------------------------------

★★★★☆  Good Quality, Longer Waiting Time

Verified Purchase
Submitted: December 12

The finished product was good, although the
preparation took longer than expected.

--------------------------------------------------

               Load More Reviews

--------------------------------------------------
```

All ratings, customer remarks, dates and review counts are synthetic examples.

## 20. Application Integration Matrix

| Source Application | Target Application | Representative Data Exchange | Business Purpose |
|---|---|---|---|
| Custom Framing Website | Manhattan Omni OMS | Order details | Online order creation |
| Store Fulfillment Application | Manhattan Omni OMS | Confirmed pickup event | Establish pickup date |
| Manhattan Omni OMS | Backend Batch Job | Completed order and cancellation information | Review eligibility evaluation |
| Backend Batch Job | Bazaarvoice / Email Integration | Eligible customer and product information | Review invitation |
| Email Integration | Customer | Review submission link | Request customer feedback |
| Customer | Bazaarvoice | Star rating and written remarks | Collect review |
| Bazaarvoice | Review Tracking Layer | Submission or reminder eligibility status | Prevent unnecessary reminders |
| Backend Batch Job | Email Integration | Eligible reminder request | Follow-up communication |
| Bazaarvoice | Custom Framing Website | Approved ratings and reviews | Publish customer feedback |
| Bazaarvoice | Custom Framing Website | Review statistics | Display average rating and count |
| Review and Communication Data | Power BI | Engagement and review collection metrics | Business reporting |
| Website Interaction Data | Quantum Metric | Review section interactions | Customer experience analysis |
| Integration Components | Grafana | Job and integration errors | Operational monitoring |

Exact production interfaces and integration methods are not reproduced.

## 21. Sample API — Review Invitation

The following endpoint is an independently created internal integration example, not an actual Bazaarvoice API specification.

```http
POST /api/v1/review-invitations
Content-Type: application/json
```

### Request

```json
{
  "orderId": "DEMO-CF-10001",
  "orderItemId": "DEMO-ITEM-001",
  "customerId": "DEMO-CUSTOMER-001",
  "customerEmail": "customer@example.com",
  "productType": "CUSTOM_FRAMING",
  "bazaarvoiceProductId": "DEMO-CF-PRODUCT-001",
  "pickupCompletedAt": "2026-11-01T14:30:00Z",
  "cancellationWindowCompleted": true,
  "cancellationStatus": "NOT_CANCELLED",
  "communicationType": "INITIAL_REVIEW_REQUEST",
  "targetApplication": "BAZAARVOICE",
  "idempotencyKey": "DEMO-CF-10001-ITEM001-RRE"
}
```

### Response

```json
{
  "orderId": "DEMO-CF-10001",
  "reviewInvitationId": "DEMO-RRE-10001",
  "eligibilityStatus": "ELIGIBLE",
  "integrationStatus": "ACCEPTED",
  "emailDeliveryStatus": "PENDING",
  "reminderIntervalDays": 7
}
```

The integration acceptance status must not be treated as confirmation that the email was successfully delivered.

## 22. Sample API — Approved Review Display

Public Bazaarvoice Conversations API reference:

```http
GET /data/reviews.json
```

Illustrative query parameters:

```text
Filter=ProductId:DEMO-CF-PRODUCT-001
Sort=SubmissionTime:desc
Limit=10
Offset=0
```

The required API version, deployment configuration and authorization parameters must be supplied according to approved Bazaarvoice documentation.

### Normalized Website Response Example

```json
{
  "productId": "DEMO-CF-PRODUCT-001",
  "averageRating": 4.8,
  "totalReviewCount": 248,
  "sortOrder": "MOST_RECENT",
  "reviews": [
    {
      "reviewId": "DEMO-REVIEW-001",
      "rating": 5,
      "title": "Beautiful Framing Experience",
      "reviewText": "Excellent framing quality and easy store pickup.",
      "displayName": "Demo Customer",
      "verifiedPurchase": true,
      "submissionDate": "2026-12-15",
      "moderationStatus": "APPROVED"
    }
  ]
}
```

The normalized response is a synthetic internal example and does not represent Bazaarvoice's exact response schema.

## 23. Cross-Functional Collaboration & My Contribution

| Cross-Functional Team | Application / Responsibility | Product Management Contribution |
|---|---|---|
| Bazaarvoice Integration Team | Ratings and Reviews | Align collection, moderation and display requirements |
| Custom Framing Business Team | Product and Customer Journey | Understand framing purchase and pickup experience |
| OMS Team | Manhattan Omni OMS | Define relevant order and pickup eligibility requirements |
| Store Operations | Store Pickup | Align pickup completion requirements |
| Backend Engineering | Scheduled Batch Jobs | Define 15-day eligibility and seven-day reminder logic |
| Integration Engineering | REST APIs / TIBCO | Align order and review data requirements |
| Marketing Team | Customer Communication | Define initial and follow-up email objectives |
| UI/UX Team | Website Experience / Figma | Define review section layout and interaction requirements |
| Frontend Engineering | React.js / Bazaarvoice Display | Align ratings, remarks and sorting requirements |
| Customer Support | Customer Experience | Identify review-related customer exceptions |
| QA / UAT | Integration Testing | Define eligibility, communication and review display scenarios |
| Analytics Team | Power BI / Quantum Metric | Establish review collection and engagement KPIs |
| DevOps / SRE | Grafana / Job Monitoring | Define operational monitoring and failure visibility |
| Information Security | Customer Data Protection | Align customer information sharing and access controls |

I acted as the bridge between Custom Framing business stakeholders, customer experience teams, Bazaarvoice and engineering teams.

The objective was to deliver a complete customer review ecosystem rather than a standalone third-party widget.

The broader stakeholder matrix represents relevant delivery responsibilities; direct participation of every listed team is not independently confirmed.

## 24. Representative Product Requirements Document

| ID | Functional Requirement | Application Reference | Priority |
|---|---|---|---|
| FR-001 | Identify completed Custom Framing orders | Manhattan OMS | P0 |
| FR-002 | Capture confirmed store pickup date | Store Fulfillment | P0 |
| FR-003 | Enforce 15-day cancellation window | Backend Batch Job | P0 |
| FR-004 | Exclude cancelled orders from automated invitations | Manhattan OMS | P0 |
| FR-005 | Automatically select eligible customers | Backend Batch Job | P0 |
| FR-006 | Send initial review request | Bazaarvoice RRE / Email Integration | P0 |
| FR-007 | Prevent duplicate review requests | Invitation Tracking | P0 |
| FR-008 | Support customer star rating | Bazaarvoice | P0 |
| FR-009 | Support written review and remarks | Bazaarvoice | P0 |
| FR-010 | Route submitted reviews through moderation | Bazaarvoice | P0 |
| FR-011 | Display approved reviews on website | Bazaarvoice / React.js | P0 |
| FR-012 | Display most recent reviews first | Bazaarvoice / React.js | P0 |
| FR-013 | Display average rating and review count | Bazaarvoice | P0 |
| FR-014 | Identify customers who have not responded | Review Tracking | P0 |
| FR-015 | Send follow-up email after seven days | Bazaarvoice RRR / Email Integration | P0 |
| FR-016 | Suppress reminder after review submission | Review Tracking | P0 |
| FR-017 | Prevent duplicate reminders | Communication Tracking | P0 |
| FR-018 | Support responsive review section | React.js | P1 |
| FR-019 | Support review pagination | Bazaarvoice | P1 |
| FR-020 | Monitor failed backend jobs | Grafana | P0 |
| FR-021 | Measure review collection performance | Power BI | P1 |
| FR-022 | Protect customer information | All Applications | P0 |

## 25. User Stories & Acceptance Criteria

### User Story 1 — Automated Review Eligibility

As a Product Manager, I want completed Custom Framing orders to become eligible for review requests after the applicable 15-day cancellation window.

Acceptance Criteria:

- Confirmed customer pickup date is available.
- The cancellation window has ended.
- Cancelled orders are excluded from this campaign.
- Eligible orders are automatically selected.
- Duplicate review invitations are prevented.

### User Story 2 — Customer Review Invitation

As a Custom Framing customer, I want to receive a review invitation after experiencing the completed product.

Acceptance Criteria:

- The invitation references the correct purchase.
- The submission link opens the relevant review form.
- The customer can submit a star rating and written feedback.
- Communication preferences are respected.

### User Story 3 — Follow-up Communication

As a customer who has not responded, I want to receive an appropriate reminder.

Acceptance Criteria:

- Seven days have elapsed since the initial email.
- No review has been submitted.
- No previous reminder has been sent.
- The customer remains eligible for communication.
- A customer awaiting moderation does not receive an unnecessary reminder.

### User Story 4 — Review Moderation

As a prospective customer, I want to read customer feedback that has undergone applicable authenticity and moderation checks.

Acceptance Criteria:

- Submitted reviews are routed to Bazaarvoice.
- Approved reviews become available for publication.
- Reviews failing applicable moderation rules are handled appropriately.
- Negative sentiment alone does not determine rejection.

### User Story 5 — Latest Review Display

As a website customer, I want the most recent reviews displayed first so that I can understand current customer experiences.

Acceptance Criteria:

- Approved reviews are retrieved.
- Submission dates are available.
- Reviews are sorted in descending submission-date order.
- Star ratings and written feedback are displayed.
- The section functions across supported desktop and mobile devices.

## 26. Representative UAT Scenarios

| Test Scenario | Expected Result |
|---|---|
| Order placed but not collected | Review invitation not triggered |
| Order ready for pickup | Waiting period not started prematurely |
| Confirmed customer pickup | Eligibility date calculated |
| Pickup completed 10 days ago | Customer not yet eligible |
| Cancellation window completed | Order eligible for evaluation |
| Order cancelled during waiting period | Automated invitation excluded |
| Cancellation occurs before email dispatch | Current eligibility revalidated |
| Eligible order selected by backend job | Review request initiated |
| Backend job processes same order twice | Duplicate invitation prevented |
| Review request delivery fails | Controlled retry or exception |
| Customer submits five-star review | Review sent for moderation |
| Customer submits one-star review | Same applicable moderation workflow |
| Review approved | Review available for website display |
| Review rejected under moderation policy | Review not published |
| Customer has not responded after seven days | Follow-up email triggered |
| Customer responds before seven days | Reminder suppressed |
| Review submitted but pending moderation | Reminder suppressed |
| Reminder already sent | Duplicate reminder prevented |
| Multiple Custom Framing products | Reviews mapped to correct product references |
| New review published | Most recent approved review appears first |
| No approved reviews | Appropriate empty state |
| Bazaarvoice API unavailable | Page remains usable with controlled review error state |
| Mobile user accesses reviews | Responsive display |
| Unauthorized customer information request | Access rejected |

## 27. Non-Functional Requirements

- Reliable backend job execution.
- Configurable job schedules.
- Scalable order eligibility processing.
- Secure customer information exchange.
- API authentication and authorization.
- Duplicate communication prevention.
- Idempotent invitation processing.
- Controlled retry and recovery.
- Auditability of eligibility decisions.
- Operational monitoring.
- Responsive website experience.
- Accessible review display.
- Efficient review pagination.
- Graceful degradation when Bazaarvoice is unavailable.
- Customer data minimization.

## 28. Challenges & Resolution Strategy

### Challenge 1 — Premature Review Requests

Solution:

Use confirmed store pickup completion rather than order placement as the eligibility starting point.

Applications:

Manhattan Omni OMS and Scheduled Backend Job.

### Challenge 2 — Cancellation Window

Solution:

Automatically evaluate order eligibility after the applicable 15-day window and revalidate order status before communication.

Applications:

Manhattan Omni OMS and Backend Automation.

### Challenge 3 — Low Customer Response

Solution:

Introduce an automated follow-up email seven days after the initial communication for eligible non-responding customers.

Applications:

Bazaarvoice RRR and Email Integration.

### Challenge 4 — Review Authenticity

Solution:

Route submitted reviews through Bazaarvoice authenticity screening and content moderation before publication.

Application:

Bazaarvoice.

### Challenge 5 — Outdated Review Display

Solution:

Configure newest-first sorting using approved review submission timestamps.

Applications:

Bazaarvoice Conversations API and React.js.

### Challenge 6 — Duplicate Customer Communication

Solution:

Maintain invitation identifiers, communication history and submission status.

Applications:

Backend Automation, Bazaarvoice and Email Integration.

### Challenge 7 — Website Performance

Solution:

Evaluate asynchronous review loading, pagination, caching and graceful failure handling where supported.

Applications:

React.js, Bazaarvoice and operational monitoring.

These technical controls are representative design solutions rather than disclosures of original production implementation details.

## 29. Product Delivery Roadmap

```mermaid
flowchart TD

    A["Business Discovery"]

    A --> B["Custom Framing Customer Journey"]

    B --> C["Store Pickup Eligibility Requirements"]

    C --> D["15-Day Cancellation Window Logic"]

    D --> E["Backend Job Automation"]

    E --> F["Bazaarvoice Integration"]

    F --> G["Initial Review Request Email"]

    G --> H["Seven-Day Follow-up Automation"]

    H --> I["Review Moderation Workflow"]

    I --> J["Website UI UX Design"]

    J --> K["Ratings and Reviews Display"]

    K --> L["Most Recent First Sorting"]

    L --> M["Integration Testing and UAT"]

    M --> N["Product Launch"]

    N --> O["Review Collection and Engagement Monitoring"]

    O --> P["Continuous Customer Experience Optimization"]
```

This is a representative delivery framework rather than the original internal project timeline.

## 30. Business KPIs & Success Measurement

| KPI | Business Objective | Measurement Reference |
|---|---|---|
| Review Invitation Automation Rate | Reduce manual review collection | Backend Job / Power BI |
| Email Delivery Rate | Measure successful campaign delivery | Email Platform |
| Email Click-Through Rate | Measure customer interest | Email Platform |
| Review Submission Rate | Increase customer feedback | Bazaarvoice |
| Initial Email Conversion Rate | Measure first invitation effectiveness | Bazaarvoice / Email Platform |
| Reminder Conversion Rate | Measure incremental follow-up effectiveness | Bazaarvoice |
| Review Approval Rate | Monitor moderation outcomes | Bazaarvoice |
| Review Collection Volume | Increase customer-generated content | Bazaarvoice |
| Recent Review Coverage | Improve content freshness | Bazaarvoice |
| Average Rating | Understand customer satisfaction | Bazaarvoice |
| Review Section Engagement | Measure customer interaction | Quantum Metric |
| Website Conversion Rate | Evaluate potential commercial impact | Website Analytics |
| Duplicate Communication Rate | Improve automation quality | Backend Job |
| Integration Failure Rate | Improve application reliability | Grafana |
| Manual Intervention Rate | Reduce operational dependency | Power BI |

### Representative KPI Formulas

Review Submission Rate =

Unique Customers Submitting Reviews / Unique Customers Receiving Review Requests x 100

Reminder Conversion Rate =

Eligible Customers Submitting Reviews After Reminder / Customers Receiving Reminders x 100

Review Approval Rate =

Approved Reviews / Moderated Reviews x 100

Invitation Automation Rate =

Automatically Processed Eligible Invitations / Total Eligible Invitations x 100

Average Rating should be used as a customer experience indicator, not as a target that encourages suppression of negative feedback.

## 31. Illustrative Review Collection Business Case

All figures below are hypothetical.

| Parameter | Assumed Value |
|---|---:|
| Eligible Custom Framing Orders | 10,000 |
| Customers Receiving Initial Email | 10,000 |
| Initial Review Submission Rate | 8% |
| Reviews from Initial Email | 800 |
| Remaining Non-Responding Customers | 9,200 |
| Customers Receiving Reminder | 9,200 |
| Reminder Submission Rate | 5% |
| Additional Reviews | 460 |
| Total Reviews Collected | 1,260 |
| Overall Review Submission Rate | 12.6% |

### Illustrative Incremental Value

Initial review collection:

10,000 x 8% = 800 reviews

Additional reviews after reminder:

9,200 x 5% = 460 reviews

Total reviews:

800 + 460 = 1,260 reviews

Relative review volume increase:

460 / 800 x 100 = 57.5%

This scenario assumes all remaining customers are eligible to receive the reminder.

Actual incremental impact should be established through appropriate campaign experiments or comparable customer groups because some customers may respond without receiving a reminder.

No actual client review volumes or commercial performance figures are disclosed.

## 32. Risks & Mitigation Strategy

| Risk | Proposed Mitigation |
|---|---|
| Premature review request | Pickup-based eligibility calculation |
| Cancelled order receives invitation | Current order status validation |
| Duplicate review invitation | Unique invitation identifier and idempotency |
| Unnecessary reminder | Review submission status validation |
| Invalid product mapping | Approved product ID mapping |
| Fraudulent review | Bazaarvoice authenticity screening |
| Inappropriate customer remarks | Applicable content moderation |
| Suppression of legitimate negative feedback | Sentiment-neutral moderation policies |
| Customer information exposure | Restricted data access and minimization |
| Invalid email address | Communication validation |
| Backend job failure | Monitoring and controlled recovery |
| Bazaarvoice downtime | Graceful website failure handling |
| Stale review information | Appropriate synchronization and caching policies |
| Incorrect newest-first sorting | Timestamp validation |
| Excessive customer communication | Reminder limits and communication preferences |

## 33. Project Contribution & Business Outcomes

This professional initiative introduced an automated customer feedback collection workflow for Custom Framing.

The solution combined:

- Online Custom Framing order placement.
- Physical store pickup confirmation.
- Post-pickup cancellation window validation.
- Automated backend order selection.
- Initial review request communication.
- Seven-day follow-up communication.
- Bazaarvoice rating and review collection.
- Content moderation and authenticity checks.
- Automated availability of approved reviews.
- Customer-facing Ratings and Reviews UI/UX.
- Latest-review-first display.

### Operational Business Value

- Reduced dependency on manual customer selection.
- Automated eligible review request communication.
- Improved consistency of feedback collection.
- Reduced unnecessary or duplicate customer communication through appropriate controls.
- Integrated customer feedback management.

### Customer Experience Value

- Increased opportunities for customers to share honest feedback.
- Better visibility of recent customer experiences.
- Improved transparency around Custom Framing quality and service.
- Stronger customer confidence.
- More informative purchase decisions.

### Strategic Business Objectives

- Increase authentic customer review coverage.
- Improve customer engagement.
- Support customer trust.
- Strengthen product credibility.
- Support website conversion growth.
- Improve customer experience insights.
- Enable continuous Custom Framing service improvement.

Specific measured conversion uplift, customer satisfaction improvement and review volume growth are not disclosed.

## 34. Before vs After Transformation

| Business Process | Traditional Approach | Automated Solution |
|---|---|---|
| Customer Selection | Manual or inconsistent | Scheduled backend eligibility job |
| Review Trigger | General order-based communication | Confirmed store pickup |
| Cancellation Window | Manual consideration | Automated 15-day eligibility |
| Initial Email | Manual or disconnected | Automated review invitation |
| Follow-up Email | Manual follow-up | Seven-day automated reminder |
| Review Collection | Limited structured feedback | Bazaarvoice integration |
| Authenticity Checks | Limited visibility | Bazaarvoice moderation workflow |
| Website Publication | Disconnected process | Approved review integration |
| Review Sorting | Inconsistent | Most recent first |
| Customer Remarks | Limited presentation | Structured review display |
| Operational Workload | Repetitive manual activity | Exception-based monitoring |

## 35. Skills & Application Familiarity Demonstrated

### Product Management and Leadership

- Technical Product Management.
- Third-Party SaaS Integration.
- Customer Experience Management.
- Product Discovery and Strategy.
- Omnichannel Retail.
- Custom Framing Product Management.
- Product Requirements Documentation.
- Cross-Functional Leadership.
- Marketing Automation.
- Customer Engagement Strategy.
- UI/UX Product Requirements.
- Backend Process Automation.
- Business Rule Definition.
- User Acceptance Testing.
- Customer Experience Analytics.
- KPI and Performance Measurement.

### Application and Technology References

- Ratings and Reviews (Bazaarvoice).
- Review Request Emails (Bazaarvoice RRE).
- Review Request Reminders (Bazaarvoice RRR).
- Review Display (Bazaarvoice Conversations API).
- Order Management (Manhattan Omni OMS).
- Custom Framing Design (Design Hub).
- Custom Manufacturing (Artistree / Syteline ERP).
- Store Fulfillment (Manhattan Store App).
- Email Communication (SendGrid).
- Digital Commerce (React.js).
- Enterprise Integration (TIBCO).
- Headless CMS (Contentstack).
- Customer Experience Analytics (Quantum Metric).
- Business Intelligence (Power BI).
- Monitoring (Grafana).
- UI/UX Prototyping (Figma).
- Agile Delivery (Jira / Confluence).
- SQL and Scheduled Backend Jobs.
- REST APIs.
- Customer-Generated Content Management.

## 36. Future Independent Working Prototype

An independently developed customer review automation simulator could demonstrate:

- Synthetic Custom Framing order creation.
- Store pickup confirmation.
- Configurable 15-day eligibility window.
- Automated review request selection.
- Email communication simulation.
- Customer rating and review submission.
- Review moderation dashboard.
- Review approval and rejection workflow.
- Configurable seven-day reminder.
- Duplicate invitation prevention.
- Latest-review-first website display.
- Rating distribution.
- Review submission analytics.
- Customer engagement dashboard.

The prototype would use independently developed code and synthetic customer information.

## Public Technology References

- [Bazaarvoice Review Requests](https://docs.bazaarvoice.com/articles/ratings-reviews/pie/)
- [Bazaarvoice Review Request Workflow and Timings](https://docs.bazaarvoice.com/articles/ratings-reviews/workflow-and-timings-of-review-requests)
- [Bazaarvoice Review Display API](https://developers.bazaarvoice.com/v1.0-ConversationsAPI/docs/review-display)
- [Bazaarvoice Authenticity](https://developers.bazaarvoice.com/v1.0-ConversationsAPI/docs/authenticity)

These references explain publicly documented Bazaarvoice capabilities.

They do not establish the exact historical integration versions, email platform configuration or internal implementation.

## Confidentiality & Disclaimer

This independently prepared professional case study is based on experience in Custom Framing digital transformation, Bazaarvoice integration, customer experience, backend automation and enterprise product management.

Client identity has been excluded.

Architecture diagrams, supporting application mappings, sample APIs, SQL queries, customer information, UI/UX wireframes, product requirements, testing scenarios and financial or performance examples are independently reconstructed and illustrative.

No proprietary source code, confidential production architecture, actual customer reviews or internal enterprise documentation is reproduced.

Hypothetical performance examples are not represented as actual business achievements.

---

Author: Pranab Sarkar

Senior Product Manager | Product Engineering Leader | Digital Transformation

[LinkedIn](https://www.linkedin.com/in/pranab-sarkar-0b588446/) | [GitHub](https://github.com/pranabsarkar2008-boop)
