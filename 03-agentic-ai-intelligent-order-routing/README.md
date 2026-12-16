# Agentic AI-Based Intelligent Order Routing & Fulfillment Optimization

![Domain](https://img.shields.io/badge/Domain-Omnichannel%20Retail-blue)
![Technology](https://img.shields.io/badge/Technology-Agentic%20AI-purple)
![OMS](https://img.shields.io/badge/OMS-Manhattan-orange)
![Architecture](https://img.shields.io/badge/Architecture-API%20Driven-blue)
![Status](https://img.shields.io/badge/Status-Conceptual%20Solution-green)

## 1. Project Overview

| Parameter | Details |
|---|---|
| Author | Pranab Sarkar |
| Professional Background | Senior Product Manager, Techblocks |
| Industry Context | North American Retail Client |
| Geography | USA & Canada |
| Project Type | Independent Conceptual Product Solution |
| Domain | Agentic AI, Omnichannel Retail, OMS & Supply Chain |
| Order Management | Manhattan Omni OMS |
| Inventory Management Reference | Oracle RMS 12 |
| Product Information | Riversand PIM |
| Enterprise Integration | TIBCO ActiveSpaces |
| Last-Mile Delivery | Delivery Solutions |
| Proposed AI Platform | Google Cloud Vertex AI |
| Architecture | API-Driven, Event-Driven & Multi-Agent |
| Objective | Optimize order routing, fulfillment costs, inventory utilization and delivery SLA |

## 2. Executive Summary

Enterprise retailers operating across digital commerce platforms, physical retail stores, distribution centers and dropship vendors face complex order fulfillment challenges.

Traditional order routing primarily relies on predefined business rules. However, inventory availability, store proximity, logistics charges, operational capacity and delivery commitments can change dynamically.

This conceptual product introduces an Agentic AI-based intelligent order routing capability that works alongside the Order Management System (Manhattan Omni OMS) to evaluate multiple fulfillment options and recommend an eligible, cost-efficient fulfillment location.

The proposed solution is informed by my professional experience in:

- Enterprise Order Management (Manhattan Omni OMS).
- Retail merchandise and inventory management (Oracle RMS 12).
- Product Information Management (Riversand PIM).
- Enterprise application integration (TIBCO).
- Ship-from-Store fulfillment.
- Same-day delivery orchestration (Delivery Solutions).
- Digital commerce and omnichannel retail.
- Intelligent automation and product engineering.

The AI layer provides decision intelligence, while Manhattan Omni OMS remains responsible for order validation, inventory reservation and fulfillment execution.

This is an independent conceptual design, not a claim of a completed client production implementation.

## 3. Business Problem

Enterprise retailers must determine the most appropriate fulfillment location after a customer places an online order.

Potential fulfillment options include:

- Ship-from-Store.
- Ship-from-Distribution Center.
- Dropship Vendor Fulfillment.
- Same-Day Delivery.
- Buy Online, Pick Up in Store (BOPIS).

Key business challenges include:

- High shipping and handling costs.
- Inefficient utilization of available store inventory.
- Excessive dependency on distribution centers.
- Order cancellations due to inventory discrepancies.
- Delivery SLA breaches.
- Manual order routing exceptions.
- Split shipment costs.
- Limited store fulfillment capacity.
- Inconsistent inventory availability.
- Complex coordination between enterprise applications.
- Limited visibility into routing decision logic.

## 4. Product Vision

Develop an intelligent order routing product that evaluates available inventory, customer location, logistics costs, delivery SLA, operational capacity and fulfillment eligibility to recommend the most suitable fulfillment option.

The product should optimize:

- Fulfillment cost.
- Delivery speed.
- Inventory utilization.
- Order profitability.
- Customer experience.
- Store operational efficiency.
- Order cancellation rates.
- Fulfillment reliability.

The objective is not simply to select the nearest store or cheapest delivery partner, but to identify the best eligible fulfillment option within approved business constraints.

## 5. My Professional Experience & Product Management Approach

My professional background includes working with enterprise retail applications, Manhattan OMS stakeholders, ship-from-store initiatives, same-day delivery enhancements and cross-functional product delivery teams.

For this independent Agentic AI solution, my proposed product management responsibilities include:

- Define the product vision and fulfillment optimization strategy.
- Conduct discovery with Manhattan OMS, supply chain and store operations teams.
- Identify business and technology dependencies across enterprise applications.
- Define product requirements for inventory availability and order routing.
- Collaborate with Oracle RMS and inventory stakeholders on inventory data requirements.
- Coordinate with Google Maps and location intelligence specialists on proximity requirements.
- Align logistics stakeholders on delivery costs and serviceability.
- Define API integration requirements with architecture and engineering teams.
- Define Agentic AI decision-making objectives and guardrails.
- Establish deterministic business rules for fulfillment eligibility.
- Prioritize the product backlog and MVP scope.
- Define UAT scenarios, acceptance criteria and performance KPIs.
- Develop a financial business case.
- Establish pilot rollout and operational monitoring frameworks.

These responsibilities describe my proposed approach to delivering the solution, informed by my professional domain experience.

## 6. Application Landscape & Integration Responsibilities

### 6.1 Enterprise Retail Applications

| Business Function | Application Name | What the Application Does | Integration Purpose |
|---|---|---|---|
| Order Management | Manhattan Omni OMS | Enterprise order lifecycle management and fulfillment orchestration | Provides order context, fulfillment candidates and validates routing decisions |
| Retail Inventory Management | Oracle RMS 12 | Merchandise, item and retail inventory management | Provides relevant inventory and merchandise reference information |
| Product Information Management | Riversand PIM | Manages product attributes and catalog information | Provides SKU characteristics and applicable fulfillment restrictions |
| Store Fulfillment | Manhattan Store App / Store Fulfillment Platform | Supports store-level fulfillment activities | Provides picking, packing and fulfillment status |
| Warehouse Management | Manhattan WMOS | Supports warehouse inventory and fulfillment operations | Provides distribution center fulfillment capabilities |
| Warehouse Management | JDA WMS | Supports warehouse operations and inventory execution | Alternative warehouse fulfillment reference |
| Dropship Management | CommerceHub | Connects retailers with dropship vendors | Provides eligible vendor fulfillment workflows |
| Last-Mile Delivery | Delivery Solutions | Coordinates delivery service providers | Supports delivery serviceability, availability and applicable delivery estimates |
| Location Intelligence | Google Maps Platform | Provides location and route intelligence | Estimates distance and travel time between fulfillment locations and customers |
| Enterprise Middleware | TIBCO ActiveSpaces / TIBCO Integration Layer | Supports enterprise data access and application integration, depending on the deployed components | Facilitates authorized enterprise application data exchange |
| Transactional Email | SendGrid | Sends transactional customer communications | Supports order and shipment notifications |
| Transactional SMS | Twilio | Sends transactional SMS notifications | Supports order status notifications |
| Customer Data Platform | Amperity | Unifies customer data for customer analytics and engagement | Optional reference for customer experience analysis |
| Performance Monitoring | Grafana | Provides monitoring and visualization capabilities | Supports application and integration observability |
| Business Intelligence | Power BI | Business reporting and data visualization | Supports fulfillment performance and cost reporting |

### 6.2 Proposed AI & Cloud Technology Stack

| Business Function | Proposed Application | Purpose |
|---|---|---|
| Cloud Infrastructure | Google Cloud Platform | Hosting reference for proposed orchestration services |
| AI Model & Agent Development | Google Cloud Vertex AI | AI model deployment and agent-based workflows |
| Data Analytics | Google BigQuery | Historical order and fulfillment analysis |
| Event-Based Communication | Google Cloud Pub/Sub | Distribution of order and inventory events |
| Microservices Hosting | Google Cloud Run | Hosting proposed routing APIs and orchestration components |
| API Management | Google Apigee | API security, governance and management |
| Secrets Management | Google Secret Manager | Secure credential and secret management |
| AI Monitoring | Google Cloud Monitoring / Grafana | Operational monitoring of proposed services |

The proposed AI technology stack is an architectural recommendation and does not represent a claim of prior hands-on production experience.

Application names are included as technology references, not as disclosure of any client's confidential production integration architecture.

## 7. High-Level System Architecture

```mermaid
flowchart TD

    A["Digital Commerce Platform"] --> B["Order Management System (Manhattan Omni OMS)"]

    B --> C["AI Orchestration Layer (Google Vertex AI - Proposed)"]

    C --> D["Inventory Intelligence Agent"]
    C --> E["Location Intelligence Agent"]
    C --> F["Logistics Cost Optimization Agent"]
    C --> G["Delivery SLA Agent"]
    C --> H["Capacity and Risk Agent"]

    D --> I["Inventory Reference and Availability (Oracle RMS / Manhattan OMS)"]

    E --> J["Location Intelligence Service (Google Maps Platform)"]

    F --> K["Logistics Cost Service (Delivery Solutions / Carrier Rate APIs)"]

    G --> L["Delivery Serviceability (Delivery Solutions)"]

    H --> M["Fulfillment Capacity (Manhattan Store App / Manhattan WMOS)"]

    D --> N["Decision Engine"]
    E --> N
    F --> N
    G --> N
    H --> N

    N --> O["Product Eligibility (Riversand PIM)"]

    O --> P["Business Rules Validation"]

    P --> Q{"Eligible Recommendation?"}

    Q -->|Yes| R["Order Validation (Manhattan Omni OMS)"]

    Q -->|No| S["Exception Management"]

    R --> T["Inventory Reservation (Manhattan Omni OMS)"]

    T --> U{"Reservation Successful?"}

    U -->|Yes| V["Fulfillment Assignment (Manhattan Omni OMS)"]

    U -->|No| S

    V --> W["Store Fulfillment (Manhattan Store App)"]

    V --> X["Warehouse Fulfillment (Manhattan WMOS / JDA WMS)"]

    V --> Y["Dropship Fulfillment (CommerceHub)"]

    W --> Z["Delivery Orchestration (Delivery Solutions / Carrier APIs)"]

    X --> Z
    Y --> Z

    Z --> AA["Customer Delivery"]

    AA --> AB["Customer Notifications (SendGrid / Twilio)"]

    AA --> AC["Analytics and Reporting (BigQuery / Power BI)"]

    AC --> AD["Operational Monitoring (Grafana)"]
```

The architecture is an independently reconstructed reference design.

The actual availability of vendor APIs, inventory data, carrier rates and integration capabilities must be validated during technical discovery.

## 8. Agentic AI Architecture & Agent Responsibilities

### 8.1 Inventory Intelligence Agent

#### Integrated Applications

- Inventory Reference Management (Oracle RMS 12).
- Available-to-Promise Inventory (Manhattan Omni OMS).
- Warehouse Inventory (Manhattan WMOS / JDA WMS).
- Product Information (Riversand PIM).

#### Business Purpose

Identify eligible stores, distribution centers and fulfillment locations with sufficient available-to-promise inventory.

#### Agent Responsibilities

- Retrieve available inventory.
- Validate inventory freshness.
- Evaluate available-to-promise quantities.
- Exclude reserved and unavailable stock.
- Consider safety-stock requirements.
- Identify alternative fulfillment locations.
- Evaluate product-specific fulfillment restrictions.
- Flag inconsistent inventory records.

#### Product Management Approach

I would collaborate with Oracle RMS, Manhattan OMS, supply chain and inventory stakeholders to define:

- Inventory data ownership.
- Inventory availability requirements.
- Synchronization expectations.
- Inventory freshness thresholds.
- Reservation failure scenarios.
- Business rules for safety-stock protection.

Oracle RMS provides inventory reference information, while the authoritative available-to-promise quantity must come from the designated inventory availability system.

### 8.2 Location Intelligence Agent

#### Integrated Applications

- Location Intelligence Service (Google Maps Platform).
- Customer Address Validation (Loqate / Addressy).
- Fulfillment Location Data (Manhattan Omni OMS).

#### Business Purpose

Identify eligible fulfillment locations based on customer destination, distance and estimated travel time.

#### Agent Responsibilities

- Validate the delivery location.
- Identify nearby eligible stores.
- Calculate estimated fulfillment distance.
- Estimate travel duration.
- Identify geographical restrictions.
- Compare alternative fulfillment locations.

#### Product Management Approach

I would collaborate with UX, logistics, enterprise architecture and engineering teams to define:

- Address validation requirements.
- Location-based fulfillment rules.
- Distance calculation requirements.
- Customer delivery region eligibility.
- API error and timeout handling.

The closest store is not necessarily the most cost-efficient fulfillment option.

### 8.3 Logistics Cost Optimization Agent

#### Integrated Applications

- Logistics Cost Service (Delivery Solutions / Carrier Rate APIs).
- Warehouse Fulfillment (Manhattan WMOS).
- Store Fulfillment (Manhattan Store App).
- Order Management (Manhattan Omni OMS).
- Financial Cost Reference (Oracle Finance).

#### Business Purpose

Evaluate the total estimated cost associated with each eligible fulfillment option.

#### Agent Responsibilities

- Estimate shipping charges.
- Evaluate packaging and handling costs.
- Compare store and warehouse fulfillment costs.
- Evaluate applicable carrier rates.
- Consider split shipment expenses.
- Identify low-cost eligible fulfillment alternatives.

#### Total Fulfillment Cost

Total Fulfillment Cost =
Shipping Cost +
Handling Cost +
Packaging Cost +
Applicable Fulfillment Expenses +
Split Shipment Cost

#### Product Management Approach

I would work with logistics, finance, supply chain and engineering teams to establish:

- Standard cost calculation methodology.
- Applicable carrier rate inputs.
- Store handling cost assumptions.
- Warehouse processing costs.
- Cost data accuracy requirements.
- Cost reconciliation methodology.

Delivery Solutions would be evaluated for last-mile delivery estimates where supported. Parcel shipping rates may require separate carrier APIs or approved rate-card integrations.

### 8.4 Delivery SLA Agent

#### Integrated Applications

- Last-Mile Delivery Service (Delivery Solutions).
- Order Management (Manhattan Omni OMS).
- Location Intelligence (Google Maps Platform).
- Store Fulfillment (Manhattan Store App).
- Warehouse Management (Manhattan WMOS).

#### Business Purpose

Identify fulfillment options that can meet the promised customer delivery commitment.

#### Agent Responsibilities

- Validate delivery service availability.
- Estimate fulfillment preparation time.
- Consider store operating hours.
- Evaluate warehouse processing time.
- Consider carrier pickup schedules.
- Calculate estimated delivery dates.
- Exclude locations that cannot meet mandatory delivery commitments.

#### Product Management Approach

I would collaborate with logistics partners, OMS teams and store operations to define:

- Same-day delivery eligibility.
- Customer delivery promise requirements.
- Order preparation time.
- Carrier pickup cut-off rules.
- SLA breach handling.
- Customer notification requirements.

### 8.5 Capacity & Risk Agent

#### Integrated Applications

- Store Fulfillment (Manhattan Store App).
- Warehouse Management (Manhattan WMOS / JDA WMS).
- Order Management (Manhattan Omni OMS).
- Historical Analytics (Google BigQuery - Proposed).
- Operational Monitoring (Grafana).

#### Business Purpose

Ensure that an eligible fulfillment location has sufficient operational capacity to process the order.

#### Agent Responsibilities

- Evaluate current fulfillment workload.
- Consider store operational capacity.
- Identify locations with high cancellation risk.
- Detect stale or incomplete inventory information.
- Identify operational disruptions.
- Recommend alternative fulfillment locations.
- Flag exceptions requiring human intervention.

### 8.6 AI Orchestration Agent

#### Proposed Applications

- AI Orchestration (Google Vertex AI).
- Microservices Hosting (Google Cloud Run).
- Event Communication (Google Cloud Pub/Sub).
- API Management (Google Apigee).
- Enterprise Integration (TIBCO Integration Layer).

#### Business Purpose

Coordinate the individual agents, consolidate their findings and generate an explainable fulfillment recommendation.

#### Agent Responsibilities

- Retrieve structured outputs from individual agents.
- Identify incomplete or conflicting data.
- Apply approved business rules.
- Rank eligible fulfillment candidates.
- Generate decision explanations.
- Trigger exception handling.
- Submit recommendations to Manhattan Omni OMS.

The AI orchestration layer cannot independently override inventory restrictions, modify business policies or release customer orders.

## 9. Application Integration Matrix

| Source Application | Target Application | Proposed Data Exchange | Integration Approach |
|---|---|---|---|
| Digital Commerce Platform | Manhattan Omni OMS | Order ID, SKU, quantity, fulfillment preference | Order APIs / Events |
| Manhattan Omni OMS | AI Orchestration (Vertex AI) | Order context and eligible fulfillment candidates | REST API |
| Oracle RMS 12 | Inventory Intelligence Layer | Merchandise and inventory reference data | Authorized feeds / APIs |
| Manhattan Omni OMS | Inventory Intelligence Layer | Available-to-promise inventory | Authorized inventory API |
| Riversand PIM | Product Eligibility Layer | Product attributes and fulfillment restrictions | Product API / Feed |
| Google Maps Platform | Location Intelligence Agent | Distance and estimated duration | REST API |
| Delivery Solutions / Carrier APIs | Logistics Cost Agent | Available delivery options and estimated charges | Authorized APIs |
| Delivery Solutions | Delivery SLA Agent | Delivery availability and estimates | Authorized APIs |
| Manhattan Store App | Capacity & Risk Agent | Store fulfillment workload and operational status where available | Integration API / Events |
| Manhattan WMOS | Capacity & Risk Agent | Warehouse capacity and fulfillment information | Integration API / Events |
| AI Orchestration (Vertex AI) | Manhattan Omni OMS | Recommended location, estimated cost and reason codes | REST API |
| Manhattan Omni OMS | Manhattan Store App | Validated store fulfillment assignment | OMS integration |
| Manhattan Omni OMS | Manhattan WMOS | Validated warehouse fulfillment assignment | OMS integration |
| Manhattan Omni OMS | CommerceHub | Eligible vendor fulfillment request | Vendor integration |
| Fulfillment Event Layer | Google BigQuery | Order outcome and routing decision information | Pub/Sub / Data pipeline |
| Google BigQuery | Power BI | Fulfillment performance metrics | Analytics connector |
| Order Event Layer | SendGrid / Twilio | Customer notification events | Notification APIs |
| Proposed Microservices | Grafana | Latency, failure and operational metrics | Monitoring integration |

All interfaces are illustrative. Exact API specifications and connectivity would require validation with application owners and vendors.

## 10. End-to-End Business Workflow

```mermaid
sequenceDiagram

    participant C as Digital Commerce
    participant O as Manhattan Omni OMS
    participant A as Vertex AI Orchestrator
    participant I as Oracle RMS / Inventory API
    participant G as Google Maps
    participant D as Delivery Solutions / Carrier APIs
    participant F as Manhattan Store App / WMOS

    C->>O: Submit customer order
    O->>A: Request routing recommendation
    A->>I: Request inventory reference and availability
    I-->>A: Return inventory information
    A->>G: Request location and route estimates
    G-->>A: Return distance and duration
    A->>D: Request delivery options and costs
    D-->>A: Return available delivery estimates
    A->>F: Request available fulfillment capacity
    F-->>A: Return capacity information
    A->>A: Validate constraints and rank candidates
    A-->>O: Return recommendation and explanation
    O->>O: Validate and reserve inventory
    alt Reservation successful
        O->>F: Release fulfillment order
        F-->>O: Confirm fulfillment status
    else Reservation unsuccessful
        O->>A: Request controlled reevaluation
    end
    O-->>C: Update order status
```

## 11. Intelligent Order Routing Business Rules

### Mandatory Eligibility Conditions

Before any fulfillment location can be considered, the system must validate:

- Sufficient available-to-promise inventory.
- Product fulfillment eligibility.
- Customer delivery serviceability.
- Store or warehouse operational capacity.
- Applicable shipping restrictions.
- Mandatory delivery SLA.
- Successful inventory reservation before order release.

### Decision Scoring Model

Eligible locations are evaluated using a weighted scoring model.

| Decision Factor | Illustrative Weight |
|---|---:|
| Total Fulfillment Cost | 35% |
| Delivery SLA Performance | 30% |
| Inventory Reliability | 20% |
| Operational Capacity | 10% |
| Split Shipment Avoidance | 5% |
| Total | 100% |

Routing Score =
(Cost Score x 0.35) +
(SLA Score x 0.30) +
(Inventory Reliability Score x 0.20) +
(Capacity Score x 0.10) +
(Shipment Consolidation Score x 0.05)

Each individual score is normalized to a 0–100 scale.

Mandatory business constraints take priority over weighted scores.

The scoring weights are independently proposed and would require calibration through historical order analysis and pilot testing.

## 12. Practical Order Routing Example

A customer orders two units of a product online with a maximum delivery commitment of two days.

All example data is synthetic.

| Fulfillment Location | Available Units | Distance | Total Cost | Delivery ETA | Eligibility |
|---|---:|---:|---:|---|---|
| Store A | 12 | 5 Miles | $5.00 | 1 Day | Eligible |
| Store B | 20 | 8 Miles | $3.50 | 1 Day | Eligible |
| Store C | 1 | 2 Miles | $2.50 | 1 Day | Insufficient Inventory |
| Warehouse A | 150 | 80 Miles | $8.00 | 3 Days | SLA Not Met |

### Recommended Location: Store B

Assuming comparable inventory reliability and operational capacity, Store B is recommended because:

- Sufficient inventory is available.
- Delivery SLA can be achieved.
- Total fulfillment cost is lower than Store A.
- No split shipment is required.

### Business Value

Estimated savings per order:

$5.00 - $3.50 = $1.50

Illustrative cost reduction: 30%.

If 100,000 comparable eligible orders achieved the same savings:

Potential gross savings = $150,000.

These are hypothetical calculations and not actual client financial results.

## 13. Representative API Integration

### Intelligent Routing Recommendation API

Proposed components:

- Order Management (Manhattan Omni OMS).
- API Management (Google Apigee).
- AI Orchestration (Google Vertex AI).
- Microservices Hosting (Google Cloud Run).

The following API is independently created for demonstration purposes.

### Request

```http
POST /api/v1/fulfillment/recommendations
Content-Type: application/json
```

```json
{
  "orderId": "DEMO-ORD-10001",
  "sourceApplication": "MANHATTAN_OMS",
  "items": [
    {
      "sku": "DEMO-SKU-001",
      "quantity": 2
    }
  ],
  "deliveryRegion": "DEMO-REGION-01",
  "maxDeliveryDays": 2,
  "currency": "USD",
  "fulfillmentType": "SHIP_TO_HOME",
  "allowSplitShipment": false
}
```

### Response

```json
{
  "orderId": "DEMO-ORD-10001",
  "recommendationId": "DEMO-REC-001",
  "recommendedLocation": "DEMO-STORE-B",
  "fulfillmentType": "SHIP_FROM_STORE",
  "availableQuantity": 20,
  "estimatedFulfillmentCost": 3.50,
  "estimatedDeliveryDays": 1,
  "decisionFactors": {
    "inventoryAvailability": "ELIGIBLE",
    "deliveryServiceability": "ELIGIBLE",
    "operationalCapacity": "ELIGIBLE",
    "deliverySla": "ELIGIBLE"
  },
  "decisionReasons": [
    "Sufficient inventory",
    "Delivery commitment satisfied",
    "Lowest cost among comparable eligible candidates",
    "No split shipment required"
  ],
  "reservationStatus": "PENDING",
  "requiresOmsValidation": true
}
```

### API & Integration Requirements

- Secure authentication and authorization.
- Request and response schema validation.
- API versioning.
- Correlation identifiers.
- Idempotency controls.
- Controlled retries.
- Timeout management.
- Error response handling.
- Data freshness validation.
- Audit logging.
- Restricted AI agent permissions.
- Transaction reconciliation.

These are synthetic APIs and not actual Manhattan, Google or client API specifications.

## 14. Event-Driven Integration

Proposed Event Communication Platform: Google Cloud Pub/Sub.

| Event | Source Application Reference | Business Purpose |
|---|---|---|
| OrderCreated | Manhattan Omni OMS | Initiate routing evaluation |
| InventoryUpdated | Oracle RMS / Inventory Availability Platform | Refresh inventory information |
| CapacityUpdated | Manhattan Store App / WMOS | Refresh fulfillment capacity |
| RoutingRecommendationCreated | Proposed AI Orchestration Layer | Record the recommendation |
| InventoryReservationConfirmed | Manhattan Omni OMS | Confirm inventory reservation |
| InventoryReservationFailed | Manhattan Omni OMS | Trigger reevaluation |
| OrderAssigned | Manhattan Omni OMS | Record confirmed fulfillment location |
| OrderShipped | Store / Warehouse Fulfillment | Update shipment status |
| DeliveryCompleted | Delivery Solutions / Carrier | Capture delivery outcome |
| OrderCancelled | Manhattan Omni OMS | Update order status and release eligible inventory |

The integration design must support duplicate event handling, retries, monitoring and reconciliation.

## 15. Cross-Functional Collaboration & My Product Management Approach

| Cross-Functional Team | Application / Responsibility | My Proposed Contribution |
|---|---|---|
| OMS Product Team | Manhattan Omni OMS | Define order routing requirements and execution ownership |
| Inventory Team | Oracle RMS 12 | Establish inventory data ownership and reference requirements |
| Product Catalog Team | Riversand PIM | Identify SKU attributes and fulfillment restrictions |
| Store Operations | Manhattan Store App | Define store capacity and operational requirements |
| Warehouse Operations | Manhattan WMOS / JDA WMS | Define warehouse eligibility and fulfillment constraints |
| Vendor Operations | CommerceHub | Define vendor fulfillment eligibility |
| Logistics Team | Delivery Solutions / Carrier APIs | Define cost, serviceability and SLA requirements |
| Location Intelligence Team | Google Maps Platform | Establish proximity and distance calculation requirements |
| Enterprise Architecture | TIBCO / API Ecosystem | Align application integration architecture |
| AI Engineering | Google Vertex AI | Define agent objectives, tool access and output validation |
| Cloud Engineering | Google Cloud Run / Apigee | Define scalability and API management requirements |
| Data Engineering | Google BigQuery / Pub/Sub | Establish event pipelines and data quality requirements |
| Finance Team | Oracle Finance | Establish cost calculation and financial business case |
| Analytics Team | Power BI | Define fulfillment performance KPIs |
| Information Security | Enterprise Security Controls | Define permissions and customer data protection requirements |
| QA and UAT | End-to-End Application Testing | Define acceptance criteria and exception scenarios |
| SRE / DevOps | Grafana / Cloud Monitoring | Define performance monitoring and operational readiness |
| Business Leadership | Product Investment and Strategy | Present roadmap, business case and expected outcomes |

As a Technical Product Manager, my role is to connect business requirements, application capabilities, architecture dependencies and cross-functional engineering execution to deliver measurable product value.

## 16. Representative Product Requirements

| ID | Functional Requirement | Application Reference | Priority |
|---|---|---|---|
| FR-001 | Retrieve order details | Manhattan Omni OMS | P0 |
| FR-002 | Validate available-to-promise inventory | Manhattan OMS / Inventory Platform | P0 |
| FR-003 | Retrieve product fulfillment attributes | Riversand PIM | P0 |
| FR-004 | Calculate location proximity | Google Maps Platform | P0 |
| FR-005 | Evaluate logistics costs | Delivery Solutions / Carrier APIs | P0 |
| FR-006 | Validate delivery SLA | Delivery Solutions / Carrier APIs | P0 |
| FR-007 | Evaluate fulfillment capacity | Manhattan Store App / WMOS | P0 |
| FR-008 | Generate routing recommendations | Google Vertex AI / Decision Engine | P0 |
| FR-009 | Explain recommendation decisions | AI Orchestration Layer | P0 |
| FR-010 | Validate inventory reservation | Manhattan Omni OMS | P0 |
| FR-011 | Release eligible fulfillment orders | Manhattan Omni OMS | P0 |
| FR-012 | Support routing reevaluation | Manhattan OMS / AI Orchestration | P0 |
| FR-013 | Support approved fallback routing | Manhattan Omni OMS | P0 |
| FR-014 | Capture decision history | BigQuery | P0 |
| FR-015 | Optimize split shipments | Manhattan OMS / Decision Engine | P1 |
| FR-016 | Provide fulfillment analytics | Power BI | P1 |
| FR-017 | Monitor integration failures | Grafana | P0 |
| FR-018 | Support customer notifications | SendGrid / Twilio | P1 |

## 17. Non-Functional Requirements

- Scalable and modular architecture.
- Secure application connectivity.
- High availability of critical routing functions.
- Configurable routing response-time budgets.
- Reliable inventory synchronization.
- Data freshness monitoring.
- API request validation.
- Event idempotency.
- Controlled retry mechanisms.
- Explainable AI decisions.
- Traceable audit records.
- Role-based access controls.
- Customer data minimization.
- Graceful degradation.
- Predictable AI operating costs.

Actual performance targets would be established during discovery and validated through load testing.

## 18. User Stories & Acceptance Criteria

### User Story 1: Inventory Availability

As an OMS Product Owner, I want to evaluate available-to-promise inventory so that orders are not assigned to locations with insufficient stock.

Application references:

- Manhattan Omni OMS.
- Oracle RMS 12.
- Manhattan WMOS.

Acceptance Criteria:

- Candidate locations have sufficient available inventory.
- Stale inventory information is identified.
- Unavailable inventory is excluded.
- Inventory reservation is confirmed before fulfillment release.

### User Story 2: Logistics Cost Optimization

As a Supply Chain Manager, I want to compare estimated fulfillment costs so that eligible orders can be routed cost-efficiently.

Application references:

- Delivery Solutions.
- Carrier Rate APIs.
- Manhattan Omni OMS.
- Oracle Finance.

Acceptance Criteria:

- Eligible delivery options are evaluated.
- Applicable shipping and handling costs are considered.
- Options that violate mandatory SLA are excluded.
- The recommended cost is recorded for subsequent reconciliation.

### User Story 3: Location-Based Fulfillment

As a Fulfillment Manager, I want to evaluate nearby fulfillment locations so that delivery speed and operational efficiency can be improved.

Application references:

- Google Maps Platform.
- Loqate / Addressy.
- Manhattan Omni OMS.

Acceptance Criteria:

- Delivery location is validated.
- Eligible fulfillment locations are identified.
- Estimated distances are calculated.
- The nearest location is not selected when mandatory business constraints are violated.

### User Story 4: Explainable AI Recommendation

As an Operations Manager, I want to understand why an order was routed to a specific location so that the decision can be reviewed.

Application references:

- Google Vertex AI.
- Manhattan Omni OMS.
- BigQuery.
- Power BI.

Acceptance Criteria:

- Decision reasons are recorded.
- Eligibility exclusions are explainable.
- Recommendation timestamps are available.
- Routing decisions are auditable.

### User Story 5: AI Service Failure

As an OMS Product Owner, I want the existing order routing process to remain operational when the proposed AI service is unavailable.

Application references:

- Google Vertex AI.
- Manhattan Omni OMS.
- Grafana.

Acceptance Criteria:

- AI service failures are detected.
- Approved OMS fallback rules are available.
- Failed recommendations are recorded.
- Appropriate monitoring alerts are generated.

## 19. AI Governance & Responsible AI

- Manhattan Omni OMS remains the authoritative order execution system.
- Google Vertex AI provides decision support rather than unrestricted execution.
- Deterministic validation is mandatory before fulfillment assignment.
- AI agents cannot override inventory constraints.
- AI agents cannot override mandatory delivery SLA.
- AI-generated information must be validated against trusted application data.
- Agents receive restricted application permissions.
- Customer data is minimized.
- External text and API responses are treated as untrusted inputs.
- AI decision history is recorded.
- Business rules and scoring weights are version-controlled.
- Critical exceptions require approved human intervention.
- Approved fallback mechanisms remain available.
- AI cost and performance are monitored.
- Model changes require evaluation before deployment.

## 20. Why Agentic AI Instead of Traditional Order Routing?

| Capability | Traditional Rule-Based Routing | Proposed Agentic AI Solution |
|---|---|---|
| Order Execution | Manhattan OMS | Manhattan OMS |
| Decision Support | Predefined rules | Coordinated multi-source evaluation |
| Inventory Evaluation | Configured inventory logic | Inventory intelligence with validated data |
| Logistics Cost | Configured cost rules | Evaluation of available cost information |
| Exception Handling | Rules and manual intervention | AI-assisted exception analysis |
| Decision Explanation | Rule execution details | Structured recommendation explanations |
| Business Constraints | Deterministic rules | Deterministic rules retained |
| Operational Complexity | Generally lower | Higher governance and integration complexity |
| AI Governance | Limited requirement | Mandatory |

Agentic AI should not be implemented merely because AI is an emerging technology.

The deterministic optimization engine remains the baseline.

The AI layer must demonstrate incremental value through improved orchestration, exception management or decision support before broader rollout.

## 21. Representative UAT Scenarios

| Test Scenario | Application Reference | Expected Result |
|---|---|---|
| Multiple eligible stores | Manhattan OMS | Ranked fulfillment options |
| Insufficient inventory | Oracle RMS / Inventory API | Ineligible location excluded |
| Nearest store unavailable | Google Maps / Manhattan OMS | Alternative candidate evaluated |
| Cheapest carrier misses SLA | Delivery Solutions / Carrier API | Delivery option excluded |
| Store capacity exceeded | Manhattan Store App | Alternative location evaluated |
| Warehouse unavailable | Manhattan WMOS | Warehouse option excluded |
| Invalid product attributes | Riversand PIM | Controlled eligibility exception |
| Inventory reservation failure | Manhattan OMS | Controlled routing reevaluation |
| AI service unavailable | Vertex AI | Approved OMS fallback initiated |
| API timeout | Apigee / Integration Layer | Controlled retry or fallback |
| Duplicate order request | Manhattan OMS | Duplicate processing prevented |
| Duplicate event | Pub/Sub | Idempotent event handling |
| Invalid AI output | Decision Engine | Recommendation rejected |
| Delivery completed | Delivery Solutions / Carrier API | Fulfillment outcome recorded |
| Notification event | SendGrid / Twilio | Eligible customer notification triggered |
| Monitoring threshold breached | Grafana | Operational alert generated |

## 22. Product Roadmap

```mermaid
flowchart TD

    A["Phase 1: Discovery and Business Case"]

    A --> B["Phase 2: OMS and Inventory Integration"]

    B --> C["Phase 3: Location and Logistics Integration"]

    C --> D["Phase 4: Deterministic Routing MVP"]

    D --> E["Phase 5: Agentic AI Orchestration"]

    E --> F["Phase 6: AI Governance and Integration Testing"]

    F --> G["Phase 7: Shadow Mode"]

    G --> H["Phase 8: Controlled Pilot"]

    H --> I["Phase 9: Progressive Rollout"]

    I --> J["Phase 10: KPI Monitoring and Optimization"]
```

### Phase 1: Discovery

- Understand existing Manhattan OMS routing capabilities.
- Assess business problems and operational dependencies.
- Identify baseline fulfillment KPIs.
- Validate the business case.

### Phase 2: Enterprise Integration

- Evaluate Oracle RMS inventory reference requirements.
- Evaluate Manhattan OMS inventory availability interfaces.
- Assess Riversand product attributes.
- Identify application integration dependencies.

### Phase 3: Location & Logistics

- Evaluate Google Maps location intelligence.
- Evaluate Delivery Solutions capabilities.
- Assess carrier cost integrations.
- Define delivery serviceability requirements.

### Phase 4: Deterministic Routing MVP

- Implement mandatory eligibility constraints.
- Evaluate eligible fulfillment locations.
- Rank candidates.
- Generate explainable recommendations.

### Phase 5: Agentic AI Orchestration

- Introduce proposed Vertex AI agents.
- Implement controlled tool access.
- Establish agent evaluation and validation.
- Measure incremental value against the baseline.

### Phase 6: Shadow Mode & Pilot

- Generate recommendations without changing live orders.
- Compare proposed decisions against existing OMS routing.
- Validate cost, SLA and operational outcomes.
- Introduce controlled execution after approval.

### Phase 7: Progressive Rollout

- Expand approved scenarios.
- Monitor application performance.
- Evaluate realized business value.
- Maintain fallback and rollback capabilities.

## 23. Business KPIs & Proposed Success Targets

| Business KPI | Illustrative Target | Measurement Application |
|---|---|---|
| Average Fulfillment Cost | 10–15% Reduction | Power BI / Finance Reporting |
| Order Cancellation Rate | 10% Relative Reduction | Manhattan OMS / Power BI |
| Manual Routing Exceptions | 20–30% Reduction | Manhattan OMS |
| Delivery SLA Compliance | Maintain or Improve Baseline | Delivery Solutions / Carrier Reports |
| Split Shipment Rate | 10% Relative Reduction | Manhattan OMS |
| Inventory Reservation Reliability | Improve Against Baseline | Manhattan OMS |
| Routing Decision Latency | Within Approved OMS Budget | Grafana |
| Recommendation Auditability | 100% Decision Logging | BigQuery |
| Mandatory Rule Violations | Zero Accepted Violations | Decision Engine |
| AI Operating Cost | Within Approved Budget | Google Cloud Monitoring / Billing |
| Net Business Value | Positive After Operating Costs | Finance / Power BI |

All targets are proposed success criteria, not achieved production results.

## 24. Illustrative Financial Business Case

### Business Assumptions

| Parameter | Assumed Value |
|---|---:|
| Monthly Eligible Orders | 100,000 |
| Baseline Fulfillment Cost per Order | $6.00 |
| Optimized Fulfillment Cost per Order | $5.40 |
| AI and Integration Operating Cost per Month | $10,000 |
| One-Time Implementation Cost | $300,000 |

### Financial Outcomes

| Financial Metric | Illustrative Value |
|---|---:|
| Baseline Monthly Fulfillment Cost | $600,000 |
| Optimized Monthly Fulfillment Cost | $540,000 |
| Monthly Gross Savings | $60,000 |
| Monthly Operating Cost | $10,000 |
| Monthly Net Savings | $50,000 |
| Annualized Net Savings | $600,000 |
| First-Year Net Benefit After Implementation | $300,000 |
| Simple Payback Period | 6 Months |
| Simplified First-Year ROI | 100% |

These calculations assume steady-state performance throughout the year.

Actual ROI would depend on implementation timelines, eligible order volume, pilot performance, infrastructure expenses, licensing costs and operational adoption.

No actual client financial data is included.

## 25. Risks & Mitigation

| Risk | Application Reference | Proposed Mitigation |
|---|---|---|
| Inventory inconsistency | Oracle RMS / Manhattan OMS | Freshness checks and reservation validation |
| Incorrect product eligibility | Riversand PIM | Attribute validation |
| Incorrect distance estimation | Google Maps Platform | Route and serviceability validation |
| Unavailable carrier costs | Delivery Solutions / Carrier APIs | Approved rate-card fallback or exception handling |
| AI-generated incorrect recommendation | Google Vertex AI | Deterministic validation |
| AI service downtime | Vertex AI / Manhattan OMS | Existing OMS fallback rules |
| Store capacity overload | Manhattan Store App | Capacity constraints |
| Warehouse fulfillment failure | Manhattan WMOS | Alternative location evaluation |
| Duplicate order processing | Manhattan OMS | Idempotency controls |
| Duplicate events | Google Pub/Sub | Event deduplication |
| Customer data exposure | Apigee / Cloud Security | Data minimization and secure access |
| Excessive cloud expenses | Google Cloud Platform | Cost monitoring and budgets |
| Delayed order processing | Grafana / OMS | Latency monitoring and fallback |
| Inconsistent financial reporting | Oracle Finance / Power BI | Cost reconciliation |

## 26. Expected Business Outcomes

The proposed Agentic AI solution aims to deliver:

- Reduced logistics and fulfillment costs.
- Improved store inventory utilization.
- Better distribution of fulfillment workload.
- Reduced avoidable order cancellations.
- Improved customer delivery experience.
- Reduced manual routing exceptions.
- More explainable fulfillment decisions.
- Improved coordination between enterprise applications.
- Improved order routing visibility.
- Governed adoption of AI in retail operations.
- Scalable omnichannel fulfillment capabilities.
- Positive incremental business value.

These are proposed outcomes and require implementation, pilot testing and production measurement.

## 27. Technical Skills & Application Familiarity Demonstrated

### Product Management & Leadership

- Technical Product Management.
- AI Product Strategy.
- Product Discovery.
- Product Roadmap.
- Product Requirements.
- Cross-Functional Collaboration.
- Enterprise Integration Planning.
- UAT and Acceptance Criteria.
- Financial Business Case Development.
- Product Analytics and KPI Measurement.

### Enterprise Retail Application References

- Order Management (Manhattan Omni OMS).
- Merchandise and Inventory Management (Oracle RMS 12).
- Product Information Management (Riversand PIM).
- Store Fulfillment (Manhattan Store App).
- Warehouse Management (Manhattan WMOS / JDA WMS).
- Dropship Management (CommerceHub).
- Enterprise Integration (TIBCO).
- Last-Mile Delivery (Delivery Solutions).
- Financial Accounting (Oracle Finance).
- Location Intelligence (Google Maps Platform).
- Transactional Communication (SendGrid / Twilio).
- Performance Monitoring (Grafana).
- Business Intelligence (Power BI).

### Proposed AI & Cloud Architecture

- Agentic AI Orchestration (Google Vertex AI).
- Cloud Infrastructure (Google Cloud Platform).
- Analytics Platform (BigQuery).
- Event-Driven Integration (Pub/Sub).
- Microservices Hosting (Cloud Run).
- API Management (Apigee).
- REST API Architecture.
- Responsible AI and AI Governance.
- Deterministic Optimization.
- Explainable AI Decision-Making.

Application references demonstrate domain familiarity and architectural understanding. Proposed technologies are not represented as completed hands-on implementations.

## 28. Future Working Prototype

A future independent working prototype could include:

- Order Management Dashboard.
- Synthetic SKU and inventory dataset.
- Store and warehouse selection.
- Location-based fulfillment simulation.
- Configurable logistics costs.
- Delivery SLA evaluation.
- Inventory availability checks.
- AI agent decision explanations.
- Intelligent fulfillment recommendation.
- Manual versus optimized routing comparison.
- Cost savings calculator.
- Exception management dashboard.
- Fulfillment performance analytics.

The prototype would use synthetic data and independent code without connecting to proprietary client systems.

## Confidentiality & Disclaimer

This is an independently designed conceptual product case study informed by my professional experience in enterprise retail technology, product management, order management, fulfillment and application integration.

Client identity and confidential enterprise information have been excluded.

Application names are used for technology reference purposes. Architecture diagrams, application mappings, API specifications, integration workflows, product requirements, financial projections and business targets are independently created and illustrative.

No proprietary source code, confidential production architecture, customer information or internal enterprise documentation is disclosed.

No completed production deployment or actual financial outcome is claimed for the proposed Agentic AI solution.

---

Author: Pranab Sarkar

Senior Product Manager | Product Engineering Leader | AI & Digital Transformation

[LinkedIn](https://www.linkedin.com/in/pranab-sarkar-0b588446/) | [GitHub](https://github.com/pranabsarkar2008-boop)
