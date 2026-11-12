<h1><span>Property &amp; Address Plate Lifecycle</span></h1><h2><span>1. Overview</span></h2><p><span>Nestify's property and address-plate lifecycle connects a registered property to a physical address plate and its supporting digital records.</span></p><p><span>The backend is designed to preserve the sequence of operational events and the evidence required before a property can become active.</span></p><p><span>The lifecycle involves several related processes:</span></p><ol start="1"><li><p><span>Property registration and verification.</span></p></li><li><p><span>Property address creation.</span></p></li><li><p><span>Property location submission and verification.</span></p></li><li><p><span>Address-plate manufacturing and inventory.</span></p></li><li><p><span>Plate allocation and dispatch.</span></p></li><li><p><span>Physical installation.</span></p></li><li><p><span>Installation verification.</span></p></li><li><p><span>Property and plate activation.</span></p></li></ol><p><span>These processes are related, but they are not interchangeable. A plate being manufactured or installed does not, by itself, mean the property is active.</span></p><h2><span>2. Domain entities</span></h2><p><span>The principal records involved include:</span></p>
Entity | Responsibility
-- | --
Property | Represents the property being registered and managed
PropertyAddress | Stores the property's address information
PropertyLocation | Stores versioned geographic location information
PropertyLocationVerification | Records approval or rejection of a location version
AddressPlate | Represents a uniquely identified physical address plate
AddressPlateLifecycleEvent | Records the plate's lifecycle history
PropertyInstallation | Represents the installation associated with a plate and property
PropertyInstallationVerification | Records installation verification evidence

<h2><span>12. Testing expectations</span></h2><p><span>Changes to lifecycle or activation logic should include tests covering:</span></p><ul><li><p><span>Valid lifecycle transitions.</span></p></li><li><p><span>Invalid and out-of-order transitions.</span></p></li><li><p><span>Concurrent lifecycle operations.</span></p></li><li><p><span>Activation before plate verification.</span></p></li><li><p><span>Activation of an already active plate.</span></p></li><li><p><span>Missing property address.</span></p></li><li><p><span>Missing current approved location.</span></p></li><li><p><span>Missing or unverified installation.</span></p></li><li><p><span>Plate-to-property association mismatch.</span></p></li><li><p><span>Successful property and plate activation.</span></p></li><li><p><span>Transaction rollback when activation fails.</span></p></li><li><p><span>Unauthorized operational users.</span></p></li></ul><p><span>Database-backed tests should use the isolated test runner described in </span><a href="Getting-Started"><span>Getting Started</span></a><span> and </span><a href="Database-&amp;-Migrations"><span>Database &amp; Migrations</span></a><span>.</span></p><div><hr></div><p><em><span>This page describes the current backend implementation. Manufacturing logistics, physical installation procedures, evidence capture standards, and database-level event immutability should be documented separately as they are implemented and operationally validated.</span></em></p># Property & Address Plate Lifecycle

## 1. Overview

Nestify's property and address-plate lifecycle connects a registered property to a physical address plate and its supporting digital records.

The backend is designed to preserve the sequence of operational events and the evidence required before a property can become active.

The lifecycle involves several related processes:

1. Property registration and verification.
2. Property address creation.
3. Property location submission and verification.
4. Address-plate manufacturing and inventory.
5. Plate allocation and dispatch.
6. Physical installation.
7. Installation verification.
8. Property and plate activation.

These processes are related, but they are not interchangeable. A plate being manufactured or installed does not, by itself, mean the property is active.

## 2. Domain entities

The principal records involved include:

| Entity | Responsibility |
|---|---|
| `Property` | Represents the property being registered and managed |
| `PropertyAddress` | Stores the property's address information |
| `PropertyLocation` | Stores versioned geographic location information |
| `PropertyLocationVerification` | Records approval or rejection of a location version |
| `AddressPlate` | Represents a uniquely identified physical address plate |
| `AddressPlateLifecycleEvent` | Records the plate's lifecycle history |
| `PropertyInstallation` | Represents the installation associated with a plate and property |
| `PropertyInstallationVerification` | Records installation verification evidence |

The backend maintains relationships between these records so that operational decisions can be checked against the relevant property, plate, and verification records.

## 3. Property registration and verification

A property must pass through the relevant registration and verification workflows before activation.

The activation service requires the property to have:

- An existing property record.
- A property status of `verified`.
- An associated property address.
- A current approved property location.
- A verified installation associated with the correct property and plate.

The activation service locks the property record while evaluating the activation conditions.

This prevents activation from being treated as a simple status update without checking its supporting records.

## 4. Property location and verification

### Location records

Property locations are stored in `property_locations`.

Each location record includes:

- Property association.
- Version number.
- Latitude and longitude.
- PostGIS geometry.
- Location source.
- Capture method.
- Accuracy in meters, when available.
- Capture timestamp.
- Submission information.
- Verification status.
- Current-location indicator.

Geographic points use PostGIS `POINT` geometry with SRID 4326.

A GiST spatial index supports spatial queries.

### Versioning

Location records are versioned rather than simply overwritten.

The database enforces:

- A positive version number.
- Unique property and version combinations.
- Valid latitude and longitude ranges.
- Finite, non-negative accuracy values when supplied.
- A single pending location per property.
- A single current location per property.
- A current location must have approved status.

This preserves historical location submissions while controlling which location is considered current.

### Verification evidence

`property_location_verifications` records the final decision for a location version.

A verification record contains:

- The location version being reviewed.
- The verifying user.
- The decision.
- Verification method.
- Verification timestamp.
- Optional notes.

The supported decisions are `approved` and `rejected`.

A location version receives one final verification decision. A later location submission should create a new version rather than rewriting the previous verification evidence.

The activation workflow requires a current approved location.

## 5. Address-plate lifecycle

The backend implements an ordered address-plate lifecycle through `AddressPlateLifecycleService`.

The lifecycle event sequence is:

```text
manufactured
      |
      v
  allocated
      |
      v
  dispatched
      |
      v
   installed
      |
      v
   verified
      |
      v
   activated
```

Each transition must follow the expected sequence.

The service rejects:

- Invalid lifecycle event types.
- Events that do not follow the expected transition.
- Attempts to record activation through the ordinary event method.
- Activation before the latest event is `verified`.
- Attempts to activate an already active plate.

Activation must use the dedicated `activate_plate()` operation.

### Lifecycle event records

The `address_plate_lifecycle_events` table records:

| Field | Purpose |
|---|---|
| `plate_id` | Identifies the address plate |
| `event_type` | Describes the lifecycle event |
| `performed_by` | Identifies the user who performed the action |
| `occurred_at` | Records when the event occurred |
| `notes` | Optional event notes |
| `created_at` | Records when the event record was created |

The lifecycle service locks the plate row before checking and recording the next event. This serializes concurrent lifecycle operations on the same plate.

The service also provides methods to retrieve a plate's history and latest lifecycle event.

**Implementation boundary:** The service follows an append-oriented event model, but application-level sequencing should not be confused with database-enforced immutability. Database-level append-only enforcement is a separate hardening concern.

## 6. Plate identity and property association

The `address_plates` table stores the physical plate identity.

Important fields include:

- `plate_code` — unique plate identifier.
- `manufacturing_order_id` — optional association with a manufacturing order.
- `property_id` — optional association with a property.
- `status` — plate status.
- `activated_at` — activation timestamp.

The plate code is unique.

The property association is also unique when present, preventing multiple plate records from being assigned to the same property through this field.

A plate must be allocated to the property being activated. The activation service checks that the plate's `property_id` matches the requested property.

## 7. Installation and verification

Installation is a distinct operational stage.

The property activation service requires:

1. An installation record associated with the selected plate.
2. The installation to belong to the property being activated.
3. The installation status to be `verified`.
4. A successful installation verification record.
5. The verification record's status to be `verified`.

The activation service checks installation evidence before activating the plate.

This ensures that an installation record alone is not treated as proof of successful installation.

## 8. Property activation

Property activation is handled by `PropertyActivationService`.

The operation accepts:

- `property_id`
- `plate_code`
- `activated_by`

Before activation, the service checks:

1. The property exists.
2. The property is not already active.
3. The property status is `verified`.
4. The property has an address.
5. The property has a current approved location.
6. The plate exists.
7. A verified installation exists for the correct property and plate.
8. A successful installation verification record exists.
9. The plate is allocated to the property.

After these checks:

- The plate is activated through `AddressPlateLifecycleService`.
- The plate status becomes `active`.
- The plate receives an `activated_at` timestamp.
- An `activated` lifecycle event is recorded.
- The property status becomes `active`.

The service flushes the changes within the database transaction. The API's database session management is responsible for committing or rolling back the transaction.

Activation should therefore be treated as a coordinated domain operation, not as an independent update to either the property or plate status.

## 9. Transaction and concurrency considerations

Lifecycle and activation operations must preserve consistency across related records.

Important implementation safeguards include:

- Locking the property during property activation.
- Locking the installation before checking installation evidence.
- Locking the plate before changing its lifecycle state.
- Checking the latest lifecycle event before recording a transition.
- Validating property-to-plate associations.
- Performing the activation changes within the same database transaction.

The installation verification and activation workflows use a consistent installation-to-plate lock order to reduce deadlock risk.

If an operation fails, the transaction should roll back rather than leave only part of the activation changes committed.

## 10. Operational principles

The lifecycle is built around several principles:

### Evidence before activation

A property should not become active simply because someone changes its status. Required address, location, installation, and verification records must exist.

### Traceable events

Lifecycle events identify who performed an operation and when it occurred.

### Versioned location history

Location changes should preserve previous versions and their verification outcomes.

### Property-scoped authorization

Operational users must have the required employee clearance and property access. See [[Authentication & Authorization](https://github.com/moseslenkai803-source/Nestify-Backend/wiki/Authentication-&-Authorization)](Authentication-&-Authorization).

### Explicit state transitions

Lifecycle transitions must follow the defined order. Skipping stages should not be treated as a normal workflow.

## 11. Relevant implementation files

| File | Responsibility |
|---|---|
| `app/services/address_plate_lifecycle_service.py` | Plate lifecycle transitions and activation |
| `app/models/address_plate.py` | Plate identity and status |
| `app/models/address_plate_lifecycle_event.py` | Lifecycle event records |
| `app/services/property_activation_service.py` | Property activation checks and coordinated activation |
| `app/models/property_location.py` | Versioned geographic location records |
| `app/models/property_location_verification.py` | Location verification evidence |
| `app/services/property_authorization_service.py` | Property-level authorization |
| `app/services/plate_operations_authorization_service.py` | Plate operations authorization |

## 12. Testing expectations

Changes to lifecycle or activation logic should include tests covering:

- Valid lifecycle transitions.
- Invalid and out-of-order transitions.
- Concurrent lifecycle operations.
- Activation before plate verification.
- Activation of an already active plate.
- Missing property address.
- Missing current approved location.
- Missing or unverified installation.
- Plate-to-property association mismatch.
- Successful property and plate activation.
- Transaction rollback when activation fails.
- Unauthorized operational users.

Database-backed tests should use the isolated test runner described in [[Getting Started](https://github.com/moseslenkai803-source/Nestify-Backend/wiki/Getting-Started)](Getting-Started) and [[Database & Migrations](https://github.com/moseslenkai803-source/Nestify-Backend/wiki/Database-&-Migrations)](Database-&-Migrations).

---

*This page describes the current backend implementation. Manufacturing logistics, physical installation procedures, evidence capture standards, and database-level event immutability should be documented separately as they are implemented and operationally validated.*