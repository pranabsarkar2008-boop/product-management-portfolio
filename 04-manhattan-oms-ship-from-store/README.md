# Manhattan Omni OMS & Ship-from-Store Fulfillment Optimization

![Domain](https://img.shields.io/badge/Domain-Omnichannel%20Retail-blue)
![OMS](https://img.shields.io/badge/OMS-Manhattan%20Omni-orange)
![Supply Chain](https://img.shields.io/badge/Supply%20Chain-Fulfillment-green)
![Architecture](https://img.shields.io/badge/Architecture-API%20Driven-purple)
![Role](https://img.shields.io/badge/Role-Senior%20Product%20Manager-blue)

## 1. Project Overview

| Parameter | Details |
|---|---|
| Organization | Techblocks |
| Client | North American Retail Client |
| Geography | USA & Canada |
| Role | Senior Product Manager |
| Project | Ship-from-Store Fulfillment Optimization |
| Primary Application | Manhattan Omni OMS |
| Business Domain | Omnichannel Retail, Supply Chain & Logistics |
| Inventory Management Reference | Oracle RMS 12 |
| Product Information | Riversand PIM |
| Store Fulfillment | Manhattan Store App |
| Warehouse Management | Manhattan WMOS / JDA WMS |
| Enterprise Integration | TIBCO |
| Last-Mile Delivery | Delivery Solutions |
| Architecture | Enterprise Application Integration |
| Objective | Reduce fulfillment costs, improve delivery speed and optimize store inventory utilization |

## 2. Executive Summary

Enterprise retailers operating physical stores, distribution centers and digital commerce platforms face significant challenges in managing inventory utilization, fulfillment costs and customer delivery commitments.

Traditional e-commerce fulfillment models depend heavily on distribution centers for processing and shipping online orders.

Ship-from-Store enables eligible physical retail stores to operate as additional fulfillment locations, allowing online orders to be fulfilled using available store inventory.

As a Senior Product Manager, I partnered with Manhattan OMS stakeholders and cross-functional teams to enable store-direct fulfillment capabilities instead of routing eligible e-commerce orders exclusively through distribution centers.

The initiative focused on:

- Optimizing existing store inventory.
- Reducing dependency on distribution centers.
- Improving delivery speed.
- Reducing shipping and handling costs.
- Supporting scalable omnichannel fulfillment.
- Improving operational coordination across stores and digital commerce platforms.

## 3. Business Problem

The distribution-center-centric fulfillment model presents several operational and customer experience challenges.

### Business Challenges

- Higher shipping costs for orders fulfilled from distant warehouses.
- Longer delivery timelines.
- Underutilization of available store inventory.
- Excessive dependency on distribution centers.
- Potential order cancellations due to inventory discrepancies.
- Limited fulfillment flexibility.
- Uneven inventory utilization across retail locations.
- Complex coordination between store operations and e-commerce teams.
- Increased operational workload during peak shopping periods.

### Business Opportunity

Enable eligible retail stores to fulfill online orders directly when inventory availability, store capacity, shipping costs and delivery commitments support store-based fulfillment.

## 4. Product Vision

Transform physical retail stores into additional omnichannel fulfillment locations by leveraging enterprise Order Management (Manhattan Omni OMS), retail inventory management and store fulfillment applications.

The product vision was to support a flexible fulfillment ecosystem capable of selecting eligible stores or warehouses based on business requirements and operational constraints.

### Product Objectives

- Faster customer delivery.
- Lower fulfillment and logistics costs.
- Better utilization of store inventory.
- Reduced unnecessary warehouse dependency.
- Improved fulfillment flexibility.
- Better order status visibility.
- Improved operational efficiency.
- Consistent customer experience.

## 5. My Role & Responsibilities

As a Senior Product Manager, my responsibility was to connect business requirements, store operations, order management capabilities and enterprise technology integrations.

My documented contribution included partnering with Manhattan OMS stakeholders to enable store-direct fulfillment for eligible e-commerce orders.

The broader product management approach involved:

- Understanding existing distribution-center and store fulfillment workflows.
- Aligning business stakeholders on store-direct fulfillment objectives.
- Identifying application dependencies across OMS, inventory and store operations.
- Translating fulfillment requirements into product requirements.
- Coordinating with cross-functional engineering and business teams.
- Supporting prioritization of fulfillment capabilities.
- Considering store operational readiness.
- Aligning customer delivery requirements with fulfillment capabilities.
- Identifying integration dependencies and business exceptions.
- Connecting fulfillment improvements with customer experience and cost optimization objectives.

Detailed integration designs, requirements and testing scenarios in this portfolio are independently reconstructed examples rather than original internal project documentation.

## 6. Application Landscape & Integration Responsibilities

The following application names demonstrate relevant enterprise technology knowledge.

The integration mappings are illustrative references and do not reproduce a confidential client production architecture.

| Business Function | Application Name | What the Application Does | Integration Purpose |
|---|---|---|---|
| Order Management | Manhattan Omni OMS | Manages enterprise order lifecycle, sourcing and fulfillment orchestration | Evaluates eligible fulfillment locations and manages order assignment |
| Retail Merchandise Management | Oracle RMS 12 | Maintains merchandise, item and retail inventory information | Provides relevant product and inventory reference data |
| Product Information Management | Riversand PIM | Maintains product information and attributes | Provides product characteristics and fulfillment eligibility attributes |
| Store Fulfillment | Manhattan Store App | Supports store-level order fulfillment activities | Enables order visibility, picking, packing and fulfillment confirmation |
| Warehouse Management | Manhattan WMOS | Supports warehouse inventory and fulfillment operations | Provides warehouse fulfillment capabilities |
| Warehouse Management | JDA WMS | Supports distribution center inventory and warehouse execution | Alternative warehouse fulfillment reference |
| Enterprise Integration | TIBCO Integration Layer | Supports enterprise application interoperability and data exchange | Enables authorized communication between enterprise applications |
| Location Intelligence | Google Maps Platform | Provides geographical and route information | Supports proximity and distance evaluation |
| Address Validation | Loqate / Addressy | Supports address verification and enrichment | Validates delivery destination information |
| Last-Mile Delivery | Delivery Solutions | Coordinates delivery service providers | Supports eligible last-mile and same-day delivery workflows |
| Parcel Shipping | UPS / FedEx Carrier APIs | Provides shipping-related capabilities where contracted and supported | Proposed parcel rate, shipping label and tracking integration |
| Dropship Fulfillment | CommerceHub | Connects retailers with dropship vendors | Supports eligible vendor-fulfilled orders |
| Payment Processing | Chase Payment Gateway | Supports payment authorization and processing | Relevant payment lifecycle and reconciliation dependencies |
| Transactional Email | SendGrid | Delivers transactional customer communications | Supports order and shipment notifications |
| Transactional SMS | Twilio | Delivers transactional SMS notifications | Supports customer order status communication |
| Marketing Communication | Salesforce Marketing Cloud | Supports customer engagement and marketing communications | Reference for coordinated customer communication |
| Financial Accounting | Oracle Finance | Supports financial accounting and reconciliation | Supports fulfillment expense analysis |
| Digital Experience Analytics | Quantum Metric | Supports customer journey and digital experience analysis | Helps identify customer experience friction |
| Business Intelligence | Power BI | Provides business reporting and analytics | Supports fulfillment performance reporting |
| Performance Monitoring | Grafana | Provides operational dashboards and observability | Supports application monitoring and integration failure visibility |

UPS and FedEx APIs are illustrative carrier options. Their inclusion does not claim that I implemented these specific carrier integrations in the original project.

## 7. Traditional Fulfillment Model - AS-IS

The following diagram represents a generalized distribution-center-centric fulfillment model.

```mermaid
flowchart TD

    A["Customer Places Online Order"]

    A --> B["Order Management System (Manhattan Omni OMS)"]

    B --> C["Inventory Reference (Oracle RMS)"]

    B --> D["Warehouse Fulfillment (Manhattan WMOS / JDA WMS)"]

    D --> E["Warehouse Picking and Packing"]

    E --> F["Parcel Shipping (Carrier Network)"]

    F --> G["Customer Delivery"]

    G --> H["Order Status Update (Manhattan Omni OMS)"]

    H --> I["Customer Notification (SendGrid / Twilio)"]
```

### Limitations

- Greater dependence on warehouse fulfillment.
- Potentially higher transportation costs.
- Longer delivery distances.
- Limited utilization of available store inventory.
- Reduced flexibility when distribution center capacity is constrained.

## 8. Ship-from-Store Fulfillment Model - TO-BE

```mermaid
flowchart TD

    A["Customer Places Online Order"]

    A --> B["Order Management System (Manhattan Omni OMS)"]

    C["Inventory Reference (Oracle RMS 12)"] --> B

    D["Product Information (Riversand PIM)"] --> B

    E["Location Intelligence (Google Maps Platform)"] --> B

    F["Fulfillment Cost and Serviceability (Delivery Solutions / Carrier APIs)"] --> B

    B --> G["Fulfillment Eligibility and Sourcing Rules (Manhattan Omni OMS)"]

    G --> H{"Eligible Fulfillment Location"}

    H -->|Store| I["Store Fulfillment (Manhattan Store App)"]

    H -->|Warehouse| J["Warehouse Fulfillment (Manhattan WMOS / JDA WMS)"]

    H -->|Eligible Vendor| K["Dropship Fulfillment (CommerceHub)"]

    I --> L["Store Picking and Packing"]

    J --> M["Warehouse Picking and Packing"]

    L --> N["Parcel Shipping or Last-Mile Delivery (Carrier APIs / Delivery Solutions)"]

    M --> N

    K --> O["Vendor Shipping"]

    N --> P["Customer Delivery"]

    O --> P

    P --> Q["Order Status Management (Manhattan Omni OMS)"]

    Q --> R["Customer Notifications (SendGrid / Twilio)"]

    Q --> S["Business Analytics (Power BI)"]
```

This independently designed reference architecture demonstrates the application responsibilities required for a flexible omnichannel fulfillment ecosystem.

## 9. Core Application Integration Strategy

### 9.1 Digital Commerce Integration with Manhattan Omni OMS

**Applications:**

- Digital Commerce Platform.
- Order Management System (Manhattan Omni OMS).
- Payment Processing (Chase Payment Gateway).

**Business Purpose:**

Ensure that customer orders are available for enterprise fulfillment orchestration after applicable checkout and payment validations.

**Illustrative Data Exchange:**

- Order ID.
- SKU.
- Order quantity.
- Customer delivery destination.
- Fulfillment preference.
- Delivery commitment.
- Payment status.
- Order value.

**Product Management Contribution:**

My approach as a Product Manager is to align digital commerce, OMS and engineering stakeholders on order creation requirements, business validations and fulfillment dependencies.

Key requirements include preventing duplicate order creation, maintaining consistent order information and supporting reliable status communication.

### 9.2 Inventory Management Integration

**Applications:**

- Retail Inventory Reference (Oracle RMS 12).
- Inventory Availability and Sourcing (Manhattan Omni OMS).
- Warehouse Inventory (Manhattan WMOS / JDA WMS).
- Enterprise Integration (TIBCO Integration Layer).

**Business Purpose:**

Identify stores and warehouses with sufficient eligible inventory to fulfill customer orders.

**Integration Considerations:**

- SKU-level inventory information.
- Store-level inventory availability.
- Warehouse inventory availability.
- Reserved quantities.
- Available-to-promise inventory.
- Safety-stock thresholds.
- Inventory synchronization.
- Inventory data freshness.

**Product Management Approach:**

Collaborate with OMS, merchandise, supply chain and inventory stakeholders to establish inventory ownership, availability requirements and reservation rules.

Oracle RMS serves as a retail merchandise and inventory reference. The designated available-to-promise inventory platform must provide the authoritative fulfillment availability.

### 9.3 Product Information Management Integration

**Applications:**

- Product Information Management (Riversand PIM).
- Retail Merchandise Management (Oracle RMS 12).
- Order Management System (Manhattan Omni OMS).

**Business Purpose:**

Ensure that products are eligible for store fulfillment based on relevant product attributes and business restrictions.

**Illustrative Product Attributes:**

- SKU identifier.
- Product category.
- Product dimensions.
- Product weight.
- Fragile product indicator.
- Oversized product indicator.
- Hazardous material restrictions.
- Fulfillment eligibility.
- Vendor fulfillment indicator.

**Product Management Approach:**

Align merchandise, catalog, OMS and engineering teams on the product attributes required for fulfillment eligibility.

Not all products should be eligible for ship-from-store.

### 9.4 Location & Proximity Integration

**Applications:**

- Location Intelligence (Google Maps Platform).
- Address Validation (Loqate / Addressy).
- Order Management (Manhattan Omni OMS).

**Business Purpose:**

Identify geographically suitable fulfillment locations that can support the customer's delivery commitment.

**Integration Requirements:**

- Validate delivery address.
- Identify eligible stores and warehouses.
- Evaluate geographical proximity.
- Estimate delivery distance where applicable.
- Validate regional fulfillment restrictions.
- Evaluate delivery serviceability.

**Product Management Approach:**

Align logistics and OMS stakeholders on geographical eligibility rules while ensuring that proximity is evaluated alongside inventory availability, store capacity and shipping cost.

The nearest store is not always the most appropriate fulfillment location.

### 9.5 Manhattan OMS & Store Fulfillment Integration

**Applications:**

- Order Management System (Manhattan Omni OMS).
- Store Fulfillment Application (Manhattan Store App).
- Store Handheld Devices.

**Business Purpose:**

Enable store associates to receive, pick, pack and fulfill eligible online orders.

### Representative Store Associate Journey

1. Store associate receives a new fulfillment task.
2. Associate accesses order and product information.
3. Associate identifies the required product.
4. Associate confirms picked quantity.
5. Associate verifies product condition.
6. Associate packs the order.
7. Shipping label is generated through the approved shipping workflow.
8. Parcel is handed over to the delivery partner.
9. Fulfillment confirmation is sent to Manhattan Omni OMS.
10. Customer receives applicable shipment updates.

**Product Management Approach:**

Partner with Manhattan OMS stakeholders, store operations and engineering teams to align store-direct fulfillment requirements with operational workflows.

Key considerations include task visibility, picking accuracy, inventory discrepancies and fulfillment confirmation.

### 9.6 Warehouse Fulfillment Integration

**Applications:**

- Order Management System (Manhattan Omni OMS).
- Warehouse Management (Manhattan WMOS / JDA WMS).

**Business Purpose:**

Maintain warehouse fulfillment as an eligible fulfillment option and fallback when store-based fulfillment is unavailable or unsuitable.

**Integration Considerations:**

- Warehouse inventory availability.
- Warehouse processing capacity.
- Fulfillment assignment.
- Picking and packing status.
- Shipment confirmation.
- Inventory adjustments.
- Exception handling.

**Product Management Approach:**

Ensure that the introduction of ship-from-store does not disrupt existing warehouse fulfillment operations.

### 9.7 Logistics & Carrier Integration

**Applications:**

- Last-Mile Delivery Orchestration (Delivery Solutions).
- Parcel Shipping (UPS / FedEx Carrier APIs - Illustrative).
- Order Management System (Manhattan Omni OMS).
- Store Fulfillment (Manhattan Store App).

**Business Purpose:**

Support efficient shipment execution and customer delivery.

**Integration Considerations:**

- Delivery serviceability.
- Estimated shipping charges.
- Delivery partner availability.
- Pickup scheduling.
- Shipping label generation.
- Tracking identifiers.
- Delivery status.
- Failed delivery handling.

Delivery Solutions is relevant to last-mile delivery orchestration.

Standard parcel shipping may require separate contracted carrier integrations, shipping platforms or approved rate cards.

**Product Management Approach:**

Collaborate with logistics, store operations, OMS and integration stakeholders to align shipment workflows with delivery commitments and fulfillment cost objectives.

### 9.8 Customer Notification Integration

**Applications:**

- Order Management (Manhattan Omni OMS).
- Transactional Email (SendGrid).
- Transactional SMS (Twilio).
- Customer Communication (Salesforce Marketing Cloud - Reference).

**Business Purpose:**

Provide customers with relevant and timely order status updates.

**Representative Notification Events:**

- Order confirmed.
- Order processing.
- Order shipped.
- Tracking information available.
- Out for delivery.
- Order delivered.
- Order cancelled.
- Refund initiated, where applicable.

**Product Management Approach:**

Align customer experience, marketing, engineering and operations teams on relevant notification triggers, customer communication requirements and exception messaging.

### 9.9 Financial Accounting & Analytics

**Applications:**

- Financial Accounting (Oracle Finance).
- Business Intelligence (Power BI).
- Order Management (Manhattan Omni OMS).
- Operational Monitoring (Grafana).

**Business Purpose:**

Measure the financial and operational performance of store-based fulfillment.

**Representative Reporting Requirements:**

- Average fulfillment cost.
- Shipping expenses.
- Store handling costs.
- Order cancellation rates.
- Delivery SLA compliance.
- Store fulfillment volume.
- Warehouse fulfillment volume.
- Picking and packing efficiency.
- Fulfillment exception rates.

**Product Management Approach:**

Collaborate with finance, supply chain and analytics stakeholders to define how fulfillment performance should be measured and compared against the existing fulfillment model.

## 10. Application Integration Matrix

| Source Application | Target Application | Illustrative Data Exchange | Integration Approach |
|---|---|---|---|
| Digital Commerce Platform | Manhattan Omni OMS | Order details and fulfillment preference | Order API |
| Oracle RMS 12 | Inventory Availability Platform | Merchandise and inventory reference information | Authorized API / Feed |
| Riversand PIM | Manhattan Omni OMS | Product eligibility attributes | Product API / Feed |
| Google Maps Platform | Fulfillment Sourcing Layer | Distance and estimated travel duration | REST API |
| Loqate / Addressy | Digital Commerce Platform | Address validation result | REST API |
| Manhattan Omni OMS | Manhattan Store App | Store fulfillment assignment | Application API / Events |
| Manhattan Store App | Manhattan Omni OMS | Picking, packing and shipment status | Status API / Events |
| Manhattan Omni OMS | Manhattan WMOS / JDA WMS | Warehouse fulfillment assignment | Application integration |
| Manhattan WMOS / JDA WMS | Manhattan Omni OMS | Warehouse shipment confirmation | API / Events |
| Manhattan Omni OMS | CommerceHub | Eligible vendor fulfillment request | Vendor integration |
| Fulfillment Application | Delivery Solutions / Carrier APIs | Shipment request and delivery details | Authorized API |
| Delivery Solutions / Carrier APIs | Manhattan Omni OMS | Tracking and delivery status | API / Webhook |
| Manhattan Omni OMS | SendGrid | Order and shipment notification event | Notification API |
| Manhattan Omni OMS | Twilio | Eligible SMS notification event | Notification API |
| Order and Fulfillment Data | Power BI | Fulfillment performance metrics | Reporting pipeline |
| Integration Components | Grafana | Latency, error and availability metrics | Monitoring integration |

Exact interfaces, API availability, authorization and deployed product versions would require technical discovery with application owners.

## 11. End-to-End Sequence Diagram

```mermaid
sequenceDiagram

    participant C as Digital Commerce
    participant O as Manhattan Omni OMS
    participant I as Oracle RMS / Inventory API
    participant S as Manhattan Store App
    participant W as Manhattan WMOS
    participant D as Delivery Solutions / Carrier APIs
    participant N as SendGrid / Twilio

    C->>O: Submit eligible customer order

    O->>I: Retrieve inventory information

    I-->>O: Return inventory availability reference

    O->>O: Evaluate sourcing and eligibility rules

    alt Store fulfillment eligible

        O->>O: Validate and reserve inventory

        O->>S: Assign store fulfillment order

        S-->>O: Accept fulfillment task

        S->>S: Pick and pack products

        S->>D: Request shipment or pickup

        D-->>S: Return shipment confirmation

        S-->>O: Confirm shipment and tracking details

    else Store fulfillment unavailable

        O->>W: Assign eligible warehouse fulfillment

        W->>W: Pick and pack products

        W->>D: Request shipment

        D-->>W: Return shipment confirmation

        W-->>O: Confirm shipment status

    end

    O->>N: Trigger customer shipment notification

    D-->>O: Update delivery status

    O-->>C: Update customer order status

    O->>N: Trigger eligible delivery notification
```

## 12. Order Lifecycle & Fulfillment Status

| Order Status | Responsible Application | Business Purpose |
|---|---|---|
| Order Created | Digital Commerce / Manhattan OMS | Customer order received |
| Pending Sourcing | Manhattan Omni OMS | Evaluate fulfillment locations |
| Inventory Reserved | Manhattan Omni OMS / Inventory Platform | Reserve eligible inventory |
| Assigned to Store | Manhattan Omni OMS | Release store fulfillment assignment |
| Accepted | Manhattan Store App | Store acknowledges the task |
| Picking | Manhattan Store App | Associate identifies products |
| Picked | Manhattan Store App | Required products confirmed |
| Packed | Manhattan Store App | Order prepared for shipment |
| Ready for Pickup | Store Fulfillment Application | Await carrier collection |
| Shipped | Carrier API / Manhattan OMS | Shipment confirmed |
| In Transit | Carrier API / Delivery Solutions | Delivery in progress |
| Delivered | Carrier API / Manhattan OMS | Customer delivery completed |
| Fulfillment Exception | Manhattan Omni OMS | Controlled investigation or reassignment |
| Cancelled | Manhattan Omni OMS | Order cancellation and applicable inventory release |

These are illustrative business lifecycle states, not official Manhattan OMS status codes.

## 13. Fulfillment Sourcing & Business Rules

Before assigning an order to a physical store, the following conditions should be evaluated.

### Inventory Eligibility

- Sufficient available-to-promise inventory.
- Applicable safety-stock thresholds.
- Product available in acceptable condition.
- Inventory reservation supported.

### Product Eligibility

- Product eligible for store fulfillment.
- Shipping and handling restrictions satisfied.
- Product dimensions and weight supported.
- Applicable hazardous material restrictions satisfied.

### Store Eligibility

- Store enabled for ship-from-store.
- Store operational.
- Fulfillment capacity available.
- Picking and packing capabilities available.
- Carrier pickup supported.

### Delivery Eligibility

- Customer destination serviceable.
- Delivery commitment achievable.
- Applicable shipping options available.
- Estimated fulfillment cost within approved business limits.

### Fallback Rules

If a store cannot fulfill an order:

1. Evaluate another eligible store.
2. Evaluate eligible warehouse fulfillment.
3. Evaluate vendor fulfillment where appropriate.
4. Escalate unresolved exceptions.
5. Initiate cancellation only when approved fulfillment alternatives are unavailable.

## 14. Practical Fulfillment Scenario

A customer places an online order for three units of a product.

Maximum delivery commitment: Two days.

The following example uses synthetic data.

| Fulfillment Location | Available Units | Distance | Estimated Cost | Delivery ETA | Eligibility |
|---|---:|---:|---:|---|---|
| Store A | 10 | 8 Miles | $5.00 | 1 Day | Eligible |
| Store B | 2 | 3 Miles | $4.00 | 1 Day | Insufficient Inventory |
| Store C | 15 | 15 Miles | $6.50 | 2 Days | Eligible |
| Distribution Center | 200 | 180 Miles | $9.00 | 3 Days | SLA Not Met |

### Recommended Fulfillment Location: Store A

The order management platform should recommend Store A because:

- Required inventory is available.
- Customer delivery commitment can be met.
- Estimated fulfillment cost is lower than other eligible options.
- No split shipment is required.

### Illustrative Financial Impact

| Metric | Value |
|---|---:|
| Distribution Center Fulfillment Cost | $9.00 |
| Store Fulfillment Cost | $5.00 |
| Potential Cost Saving per Order | $4.00 |
| Illustrative Cost Reduction | 44.44% |
| Potential Savings on 10,000 Comparable Orders | $40,000 |

The comparison illustrates cost opportunity against a distribution-center baseline.

These are hypothetical calculations and do not represent actual client financial results.

## 15. Sample API Integration

### Store Fulfillment Assignment API

**Source Application:** Order Management (Manhattan Omni OMS).

**Target Application:** Store Fulfillment (Manhattan Store App).

The following endpoint and payload are synthetic examples created independently for portfolio demonstration.

### API Request

```http
POST /api/v1/store-fulfillment/orders
Content-Type: application/json
```

```json
{
  "orderId": "DEMO-ORD-10001",
  "fulfillmentId": "DEMO-FUL-10001",
  "sourceApplication": "MANHATTAN_OMS",
  "targetApplication": "STORE_FULFILLMENT",
  "fulfillmentType": "SHIP_FROM_STORE",
  "storeId": "DEMO-STORE-001",
  "items": [
    {
      "sku": "DEMO-SKU-1001",
      "quantity": 3,
      "inventoryReservationStatus": "CONFIRMED"
    }
  ],
  "deliveryRegion": "DEMO-REGION-01",
  "maxDeliveryDays": 2,
  "estimatedFulfillmentCost": 5.00,
  "currency": "USD"
}
```

### API Response

```json
{
  "orderId": "DEMO-ORD-10001",
  "fulfillmentId": "DEMO-FUL-10001",
  "storeId": "DEMO-STORE-001",
  "fulfillmentStatus": "ACCEPTED",
  "assignedQuantity": 3,
  "inventoryReservationStatus": "CONFIRMED",
  "estimatedDeliveryDays": 1,
  "estimatedFulfillmentCost": 5.00,
  "message": "Store fulfillment assignment accepted"
}
```

### Shipment Status Update API

```http
POST /api/v1/fulfillment/status
Content-Type: application/json
```

```json
{
  "orderId": "DEMO-ORD-10001",
  "fulfillmentId": "DEMO-FUL-10001",
  "sourceApplication": "STORE_FULFILLMENT",
  "fulfillmentStatus": "SHIPPED",
  "shippedQuantity": 3,
  "carrier": "DEMO-CARRIER",
  "trackingNumber": "DEMO-TRACK-10001",
  "shipmentConfirmation": true
}
```

### Integration Requirements

- Secure authentication and authorization.
- Request and response validation.
- API version control.
- Unique order and fulfillment identifiers.
- Idempotency controls.
- Configurable timeout handling.
- Controlled retries.
- Duplicate event prevention.
- Error logging and monitoring.
- Order and inventory reconciliation.
- Restricted access to customer data.

These are independent sample API contracts, not actual Manhattan or client API specifications.

## 16. Cross-Functional Collaboration & My Contribution

| Team | Application / Responsibility | Product Management Contribution |
|---|---|---|
| Manhattan OMS Team | Manhattan Omni OMS | Align order sourcing and store fulfillment requirements |
| Inventory Team | Oracle RMS / Inventory Platform | Establish inventory availability and reservation requirements |
| Product Catalog Team | Riversand PIM | Identify relevant product eligibility attributes |
| Store Operations | Manhattan Store App | Align store associate workflows and operational readiness |
| Warehouse Operations | Manhattan WMOS / JDA WMS | Maintain warehouse fulfillment and fallback requirements |
| Logistics Team | Delivery Solutions / Carrier APIs | Align shipment cost, delivery SLA and serviceability requirements |
| Enterprise Architecture | TIBCO / Enterprise APIs | Identify application integration dependencies |
| Engineering Team | Backend Applications and APIs | Translate business requirements into technical delivery scope |
| UI/UX Team | Store Fulfillment Experience | Define understandable store associate workflows |
| Customer Experience Team | Order Status and Notifications | Align customer communication requirements |
| Marketing Team | Salesforce Marketing Cloud / Communication Platforms | Coordinate applicable customer messaging |
| Finance Team | Oracle Finance | Define fulfillment cost and reconciliation requirements |
| Analytics Team | Power BI | Establish KPI measurement and reporting requirements |
| QA Team | Integration and Functional Testing | Establish acceptance criteria and exception scenarios |
| DevOps / SRE | Grafana / Monitoring | Define operational monitoring and support requirements |
| Business Leadership | Fulfillment Strategy | Align business priorities and expected product value |

My role was to connect business stakeholders, application owners and technical delivery teams rather than independently develop every enterprise integration.

The matrix illustrates a representative cross-functional delivery model. It does not imply direct ownership of every listed application.

## 17. Representative Product Requirements Document

| ID | Functional Requirement | Application Reference | Priority |
|---|---|---|---|
| FR-001 | Retrieve eligible customer orders | Manhattan Omni OMS | P0 |
| FR-002 | Validate product information | Riversand PIM | P0 |
| FR-003 | Evaluate available inventory | Manhattan OMS / Inventory Platform | P0 |
| FR-004 | Validate store fulfillment eligibility | Manhattan Omni OMS | P0 |
| FR-005 | Evaluate store proximity | Google Maps Platform | P1 |
| FR-006 | Evaluate applicable fulfillment costs | Delivery Solutions / Carrier APIs | P0 |
| FR-007 | Reserve eligible inventory | Manhattan Omni OMS | P0 |
| FR-008 | Assign fulfillment order to store | Manhattan Store App | P0 |
| FR-009 | Support order acceptance | Manhattan Store App | P0 |
| FR-010 | Support picking and packing | Manhattan Store App | P0 |
| FR-011 | Support shipping label workflow | Carrier API / Shipping Platform | P0 |
| FR-012 | Capture shipment confirmation | Manhattan Omni OMS | P0 |
| FR-013 | Support alternative fulfillment assignment | Manhattan Omni OMS | P0 |
| FR-014 | Maintain warehouse fallback | Manhattan WMOS / JDA WMS | P0 |
| FR-015 | Prevent duplicate fulfillment processing | Manhattan Omni OMS | P0 |
| FR-016 | Trigger customer notifications | SendGrid / Twilio | P1 |
| FR-017 | Capture fulfillment analytics | Power BI | P1 |
| FR-018 | Monitor integration failures | Grafana | P0 |
| FR-019 | Support controlled order cancellation | Manhattan Omni OMS | P0 |
| FR-020 | Support fulfillment cost reconciliation | Oracle Finance | P1 |

## 18. Non-Functional Requirements

- Reliable order processing.
- Scalable enterprise integrations.
- Secure application connectivity.
- Inventory data freshness.
- Transaction idempotency.
- Configurable API response-time requirements.
- High availability of critical fulfillment capabilities.
- Integration failure detection.
- Controlled retry mechanisms.
- Operational observability.
- Auditability of fulfillment decisions.
- Role-based access controls.
- Customer data minimization.
- Financial and inventory reconciliation.
- Controlled fallback and recovery.

Actual SLA and performance thresholds should be established during discovery and validated through testing.

## 19. Sample User Stories & Acceptance Criteria

### User Story 1: Store Fulfillment Assignment

As an OMS Product Owner, I want eligible online orders to be assigned to physical stores so that existing store inventory can be utilized for customer fulfillment.

**Applications:**

- Order Management (Manhattan Omni OMS).
- Inventory Management (Oracle RMS / Inventory Platform).
- Store Fulfillment (Manhattan Store App).

**Acceptance Criteria:**

- Store is eligible for ship-from-store.
- Sufficient available-to-promise inventory exists.
- Inventory reservation is confirmed.
- Store receives a unique fulfillment assignment.
- Duplicate assignment is prevented.

### User Story 2: Store Order Picking

As a store associate, I want to view assigned online orders so that I can identify and pick the correct products.

**Application:**

Store Fulfillment (Manhattan Store App).

**Acceptance Criteria:**

- Assigned order details are visible.
- Required SKU and quantity are displayed.
- Picked quantity can be confirmed.
- Incorrect or unavailable products can be reported.
- Fulfillment status is updated in Manhattan OMS.

### User Story 3: Inventory Discrepancy

As a fulfillment manager, I want unavailable products to trigger controlled reassignment so that avoidable customer order cancellations can be reduced.

**Applications:**

- Manhattan Omni OMS.
- Manhattan Store App.
- Manhattan WMOS.

**Acceptance Criteria:**

- Store associate can report unavailable inventory.
- Existing reservation is reconciled.
- Alternative eligible locations are evaluated.
- Duplicate shipment is prevented.
- Order status remains accurate.

### User Story 4: Shipping & Tracking

As a customer, I want shipment tracking information so that I can monitor the delivery of my order.

**Applications:**

- Delivery Solutions / Carrier APIs.
- Manhattan Omni OMS.
- SendGrid.
- Twilio.

**Acceptance Criteria:**

- Valid tracking information is captured.
- Shipment status is updated.
- Eligible customer notifications are triggered.
- Duplicate notifications are controlled.

### User Story 5: Warehouse Fallback

As a supply chain manager, I want eligible orders to fall back to warehouse fulfillment when store fulfillment is unavailable.

**Applications:**

- Manhattan Omni OMS.
- Manhattan WMOS / JDA WMS.

**Acceptance Criteria:**

- Store fulfillment failure is identified.
- Warehouse eligibility is validated.
- Inventory reservation is confirmed.
- Order is assigned to an eligible warehouse.
- Existing store assignment is reconciled before release.

## 20. Representative UAT & Edge Cases

| Test Scenario | Application Reference | Expected Result |
|---|---|---|
| Eligible store with sufficient inventory | Manhattan OMS | Store assignment generated |
| Store inventory insufficient | Inventory Platform | Location excluded |
| Store disabled for fulfillment | Manhattan OMS | Store excluded |
| Store fulfillment capacity exceeded | Manhattan Store App | Alternative location evaluated |
| Invalid delivery address | Loqate / Addressy | Controlled validation error |
| Nearest store misses delivery SLA | Manhattan OMS / Carrier API | Store excluded |
| Product not eligible for store shipping | Riversand PIM | Alternative fulfillment evaluated |
| Inventory reservation failure | Manhattan OMS | Controlled sourcing reevaluation |
| Duplicate fulfillment assignment | Manhattan Store App | Duplicate processing prevented |
| Product missing during picking | Manhattan Store App | Fulfillment exception generated |
| Partial inventory available | Manhattan OMS | Approved split or reassignment rules applied |
| Shipping label generation failure | Carrier API | Controlled retry or exception |
| Carrier pickup unavailable | Delivery Solutions / Carrier API | Alternative shipping option evaluated |
| Warehouse fallback required | Manhattan WMOS | Eligible warehouse assignment generated |
| Shipment confirmation received twice | Manhattan OMS | Duplicate event safely handled |
| Customer cancellation before shipment | Manhattan OMS | Fulfillment stopped and reservation reconciled |
| Customer notification failure | SendGrid / Twilio | Controlled retry or logging |
| Integration timeout | TIBCO / API Layer | Approved fallback or exception |
| Monitoring threshold exceeded | Grafana | Operational alert generated |

## 21. Challenges & Resolution Strategy

### Challenge 1: Inventory Accuracy

System inventory may indicate product availability even when the product is unavailable on the store shelf.

**Proposed Resolution:**

- Validate available-to-promise inventory.
- Apply configurable safety-stock thresholds.
- Support store-level picking exceptions.
- Reevaluate alternative fulfillment locations.

Applications:

Oracle RMS, Manhattan Omni OMS and Manhattan Store App.

### Challenge 2: Store Operational Capacity

A store may have available inventory but insufficient associate capacity to process online orders.

**Proposed Resolution:**

- Define store eligibility and capacity rules.
- Introduce configurable fulfillment limits.
- Evaluate workload before assigning additional orders.

Applications:

Manhattan Omni OMS and Manhattan Store App.

### Challenge 3: Shipping Cost Optimization

The geographically closest store may not provide the lowest total fulfillment cost.

**Proposed Resolution:**

- Evaluate applicable shipping rates.
- Consider handling and packaging expenses.
- Compare eligible fulfillment options.
- Validate customer delivery commitments.

Applications:

Manhattan Omni OMS, Google Maps Platform, Delivery Solutions and Carrier Rate APIs.

### Challenge 4: Order Reassignment

An assigned store may fail to locate a product.

**Proposed Resolution:**

- Capture the fulfillment exception.
- Reconcile the existing reservation.
- Evaluate alternative stores or warehouses.
- Prevent duplicate shipments during reassignment.

Applications:

Manhattan Omni OMS, Manhattan Store App and Manhattan WMOS.

### Challenge 5: Customer Communication

Customers require accurate shipment status even when fulfillment locations change.

**Proposed Resolution:**

- Maintain authoritative order status in the OMS.
- Trigger notifications from validated order events.
- Avoid duplicate or contradictory communications.

Applications:

Manhattan Omni OMS, SendGrid and Twilio.

### Challenge 6: Financial Reconciliation

Shipping and fulfillment expenses may differ across stores, warehouses and carriers.

**Proposed Resolution:**

- Establish standard cost definitions.
- Capture estimated and actual fulfillment expenses.
- Compare cost performance across fulfillment channels.

Applications:

Oracle Finance, Manhattan Omni OMS and Power BI.

These challenges and resolutions are representative product design considerations, not claims of specific confidential production incidents.

## 22. Product Delivery & Rollout Roadmap

```mermaid
flowchart TD

    A["Discovery and Business Requirements"]

    A --> B["Application Dependency Mapping"]

    B --> C["OMS Sourcing Requirements (Manhattan Omni OMS)"]

    C --> D["Inventory Readiness (Oracle RMS / Inventory Platform)"]

    D --> E["Store Fulfillment Readiness (Manhattan Store App)"]

    E --> F["Logistics Integration (Delivery Solutions / Carrier APIs)"]

    F --> G["Integration Development and Validation"]

    G --> H["Functional Testing and UAT"]

    H --> I["Controlled Store Pilot"]

    I --> J["Operational Readiness Review"]

    J --> K["Progressive Store Rollout"]

    K --> L["KPI Monitoring (Power BI / Grafana)"]

    L --> M["Continuous Fulfillment Optimization"]
```

### Phase 1: Discovery

- Understand business and operational requirements.
- Identify fulfillment pain points.
- Establish baseline performance metrics.
- Map enterprise application dependencies.

### Phase 2: Product Requirements

- Define store eligibility.
- Define sourcing and inventory requirements.
- Define store fulfillment workflows.
- Define integration and exception handling requirements.

### Phase 3: Development & Integration

- Align OMS and store fulfillment requirements.
- Implement approved application integrations.
- Validate warehouse fallback.
- Validate logistics and notification workflows.

### Phase 4: Testing & Pilot

- Execute functional testing.
- Validate end-to-end order fulfillment.
- Test inventory discrepancies and exception scenarios.
- Assess store operational readiness.
- Evaluate pilot performance.

### Phase 5: Progressive Rollout

- Expand eligible store locations.
- Monitor fulfillment cost and delivery performance.
- Capture operational feedback.
- Prioritize continuous product improvements.

This roadmap represents a recommended delivery framework rather than a confirmed historical rollout timeline.

## 23. Business KPIs & Success Measurement

| KPI | Measurement Objective | Application Reference |
|---|---|---|
| Average Fulfillment Cost | Reduce cost per fulfilled order | Oracle Finance / Power BI |
| Average Shipping Cost | Reduce logistics expenses | Carrier APIs / Power BI |
| Ship-from-Store Adoption | Increase eligible store fulfillment utilization | Manhattan Omni OMS |
| Delivery SLA Compliance | Improve on-time delivery | Delivery Solutions / Carrier Reports |
| Order Cancellation Rate | Reduce avoidable cancellations | Manhattan Omni OMS |
| Inventory Reservation Success | Improve fulfillment reliability | Manhattan Omni OMS |
| Store Picking Accuracy | Improve operational accuracy | Manhattan Store App |
| Average Picking Time | Improve store efficiency | Manhattan Store App |
| Average Fulfillment Time | Reduce order-to-shipment duration | Manhattan Omni OMS |
| Fulfillment Exception Rate | Reduce manual operational exceptions | Manhattan Omni OMS |
| Split Shipment Rate | Reduce unnecessary multiple shipments | Manhattan Omni OMS |
| Integration Failure Rate | Improve application reliability | Grafana |
| Warehouse Dependency | Optimize distribution center utilization | Power BI |
| Customer Experience | Identify order journey friction | Quantum Metric / Customer Feedback |

### Representative KPI Formulas

**Average Fulfillment Cost**

Total Fulfillment Expenses / Total Fulfilled Orders

**On-Time Delivery Rate**

Orders Delivered Within SLA / Delivered Orders x 100

**Ship-from-Store Adoption Rate**

Store-Fulfilled Orders / Eligible Online Orders x 100

**Store Picking Accuracy**

Correctly Picked Order Lines / Total Picked Order Lines x 100

**Fulfillment Exception Rate**

Orders with Fulfillment Exceptions / Total Assigned Orders x 100

**Order Cancellation Rate**

Cancelled Orders / Total Created Orders x 100

## 24. Illustrative Financial Business Case

The following financial assumptions are synthetic and independently prepared.

| Parameter | Assumed Value |
|---|---:|
| Monthly Eligible Online Orders | 100,000 |
| Orders Shifted to Store Fulfillment | 30,000 |
| Average Warehouse Fulfillment Cost | $8.00 |
| Average Store Fulfillment Cost | $5.50 |
| Estimated Saving per Shifted Order | $2.50 |
| Monthly Incremental Operating Cost | $15,000 |
| One-Time Implementation Cost | $250,000 |

### Illustrative Financial Outcome

| Financial Metric | Value |
|---|---:|
| Monthly Gross Savings | $75,000 |
| Monthly Incremental Operating Cost | $15,000 |
| Monthly Net Savings | $60,000 |
| Annualized Net Savings | $720,000 |
| First-Year Net Benefit After Implementation | $470,000 |
| Simple Payback Period | Approximately 4.2 Months |
| Simplified First-Year ROI | 188% |

### Calculation

Monthly Gross Savings:

30,000 x ($8.00 - $5.50) = $75,000

Monthly Net Savings:

$75,000 - $15,000 = $60,000

Annualized Net Savings:

$60,000 x 12 = $720,000

Simple Payback:

$250,000 / $60,000 = 4.17 Months

This illustrative business case assumes steady-state performance for 12 months.

Actual financial impact must account for implementation effort, store labor, packaging, carrier contracts, incremental technology costs, rollout duration and operational adoption.

No actual client financial data is disclosed.

## 25. Risks & Mitigation Strategy

| Risk | Application Reference | Proposed Mitigation |
|---|---|---|
| Inventory discrepancy | Oracle RMS / Manhattan OMS | Availability validation and reservation |
| Store operational overload | Manhattan Store App | Configurable fulfillment capacity |
| Incorrect product eligibility | Riversand PIM | Product attribute validation |
| Duplicate order fulfillment | Manhattan Omni OMS | Idempotency and unique assignments |
| Shipping failure | Delivery Solutions / Carrier APIs | Controlled alternative shipping workflow |
| Delivery SLA breach | Manhattan OMS / Carrier APIs | Mandatory serviceability validation |
| Store application downtime | Manhattan Store App | Controlled fulfillment reassignment |
| Warehouse fallback failure | Manhattan WMOS | Exception management |
| Enterprise integration failure | TIBCO / API Layer | Monitoring, retry and reconciliation |
| Customer notification failure | SendGrid / Twilio | Controlled notification recovery |
| Financial inconsistency | Oracle Finance | Cost and transaction reconciliation |
| Customer data exposure | Enterprise Applications | Restricted access and data minimization |
| Unexpected operational costs | Power BI / Finance | Baseline comparison and cost monitoring |

## 26. Project Contribution & Business Outcome

My documented professional contribution included partnering with Manhattan OMS stakeholders to enable store-direct fulfillment capabilities for eligible e-commerce orders.

This initiative supported the broader omnichannel fulfillment strategy by expanding fulfillment options beyond traditional distribution-center-based processing.

The intended business value included:

- Improved utilization of existing store inventory.
- Reduced unnecessary dependency on distribution centers.
- Potential reduction in shipping and handling costs.
- Faster customer delivery.
- Improved fulfillment flexibility.
- Better alignment between store operations and digital commerce.
- Improved enterprise order management capabilities.
- Scalable omnichannel fulfillment operations.

Specific rollout counts, financial savings and measured delivery performance for this individual initiative are not disclosed.

The illustrative calculations in this case study must not be interpreted as realized project outcomes.

## 27. Skills & Application Familiarity Demonstrated

### Product Management

- Technical Product Management.
- Enterprise Product Strategy.
- Product Discovery.
- Product Requirements Documentation.
- Cross-Functional Leadership.
- Product Roadmap and Prioritization.
- Stakeholder Management.
- Enterprise Integration Planning.
- UAT and Acceptance Criteria.
- Product Analytics.
- Financial Business Case Development.

### Order Management & Supply Chain

- Enterprise Order Management (Manhattan Omni OMS).
- Inventory Management (Oracle RMS 12).
- Product Information Management (Riversand PIM).
- Store Fulfillment (Manhattan Store App).
- Warehouse Management (Manhattan WMOS / JDA WMS).
- Dropship Fulfillment (CommerceHub).
- Last-Mile Delivery (Delivery Solutions).
- Omnichannel Fulfillment.
- Ship-from-Store.
- Inventory Reservation.
- Order Sourcing.
- Fulfillment Exception Management.
- Order Lifecycle Management.

### Enterprise Technology

- Enterprise Integration (TIBCO).
- Location Intelligence (Google Maps Platform).
- Address Validation (Loqate / Addressy).
- Payment Processing (Chase).
- Transactional Email (SendGrid).
- Transactional SMS (Twilio).
- Customer Communication (Salesforce Marketing Cloud).
- Financial Accounting (Oracle Finance).
- Business Intelligence (Power BI).
- Digital Experience Analytics (Quantum Metric).
- Operational Monitoring (Grafana).
- REST APIs.
- Event-Driven Integration.
- Enterprise Application Architecture.

Application references demonstrate relevant domain familiarity and architectural understanding. They do not imply direct hands-on implementation of every listed platform.

## 28. Future Independent Prototype

An independently developed Ship-from-Store simulator could demonstrate:

- Customer order creation.
- Synthetic product catalog.
- Store and warehouse inventory visibility.
- Manhattan OMS-inspired order sourcing.
- Store eligibility evaluation.
- Inventory reservation simulation.
- Shipping cost comparison.
- Store fulfillment assignment.
- Picking and packing workflow.
- Shipment status tracking.
- Warehouse fallback.
- Fulfillment exception management.
- Operational KPI dashboard.
- Cost optimization calculator.

The prototype would use independently developed code and synthetic business data.

## Confidentiality & Disclaimer

This professional portfolio case study is independently prepared based on my experience in enterprise retail technology, product management, order management and omnichannel fulfillment.

Client identity and confidential enterprise information have been excluded.

Application names are included for technology reference purposes. The architecture diagrams, integration mappings, API specifications, product requirements, UAT scenarios, financial calculations and rollout frameworks are independently reconstructed and illustrative.

No proprietary source code, confidential production architecture, customer information or internal enterprise documentation is disclosed.

Hypothetical financial projections are not represented as actual business achievements.

---

Author: Pranab Sarkar

Senior Product Manager | Product Engineering Leader | Digital Transformation

[LinkedIn](https://www.linkedin.com/in/pranab-sarkar-0b588446/) | [GitHub](https://github.com/pranabsarkar2008-boop)
