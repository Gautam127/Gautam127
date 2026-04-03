# Water Tracking System – Backend Architecture (Laravel)

## 1. Overview
A backend system for managing water tanker operations: vehicles, customers, trips, and fuel logs. The system is designed as an API-first service with a clean separation of concerns and production-ready conventions.

---

## 2. Objectives
- Provide reliable data capture for daily operations
- Ensure data integrity and auditability
- Enable future mobile/web clients via a stable API
- Maintain clean, testable, and scalable code

---

## 3. Architectural Principles
- **Separation of Concerns**: Controllers handle HTTP; Services handle business logic; Models handle persistence.
- **API-First**: All functionality exposed via REST APIs.
- **Consistency over Completeness**: Prefer consistent, simple data capture over complex automation.
- **Extensibility**: Design roles and fields for future features (drivers, GPS, pricing rules).
- **Safety**: Use soft deletes and status fields instead of destructive operations.

### Request Flow
```
HTTP Request → Controller → Service → Model (Eloquent) → Database
```

---

## 4. Technology Stack
- **Framework**: Laravel
- **Language**: PHP
- **Database**: PostgreSQL (or MySQL if required)
- **Auth**: Laravel Sanctum (later phase)

---

## 5. Project Structure
```
app/
 ├── Http/
 │   ├── Controllers/
 │   ├── Requests/          # Form Requests for validation
 │   └── Resources/         # API resources/transformers
 ├── Models/
 ├── Services/              # Business logic
 ├── Repositories/          # Optional abstraction over data access
 ├── Policies/              # Authorization rules
 └── Providers/

routes/
 └── api.php

database/
 ├── migrations/
 └── seeders/
```

---

## 6. Core Domain Modules
1. **Vehicles**
2. **Customers**
3. **Trips** (core)
4. **Fuel Logs**
5. **Users & Roles** (admin, staff, driver-ready)

---

## 7. Data Model (Initial Schema)

### vehicles
- id (PK)
- vehicle_number (string, unique)
- capacity (integer; liters, e.g., 1000, 2000)
- status (enum: active, inactive)
- timestamps

### customers
- id (PK)
- name (string)
- phone (string, indexed)
- location (string)
- timestamps

### trips
- id (PK)
- customer_id (FK)
- vehicle_id (FK)
- actual_volume (integer; liters)
- price (decimal)
- trip_time (datetime)
- created_by (FK → users.id)
- status (enum: active, cancelled, duplicate)
- timestamps (created_at, updated_at)
- deleted_at (soft deletes)

### fuel_logs
- id (PK)
- vehicle_id (FK)
- amount (decimal; currency)
- liters (decimal, nullable)
- odometer_reading (integer)
- date (date)
- timestamps

### users
- id (PK)
- name (string)
- email (string, unique)
- role (enum: admin, staff, driver)
- password (hashed)
- timestamps

---

## 8. API Design (v1)
Base path: `/api`

### Vehicles
- `POST /vehicles`
- `GET /vehicles`
- `GET /vehicles/{id}`
- `PUT /vehicles/{id}`
- `DELETE /vehicles/{id}` (soft)

### Customers
- `POST /customers`
- `GET /customers` (supports search by name/phone)
- `GET /customers/{id}`
- `PUT /customers/{id}`
- `DELETE /customers/{id}` (soft)

### Trips
- `POST /trips`
- `GET /trips` (filters: date range, vehicle, customer)
- `GET /trips/{id}`
- `PUT /trips/{id}`
- `DELETE /trips/{id}` (soft)

### Fuel Logs
- `POST /fuel-logs`
- `GET /fuel-logs`
- `GET /fuel-logs/{id}`
- `PUT /fuel-logs/{id}`
- `DELETE /fuel-logs/{id}` (soft)

---

## 9. Validation & Requests
- Use **Form Request** classes for validation (e.g., `StoreTripRequest`).
- Enforce required fields and types at the boundary.
- Normalize inputs (e.g., default `actual_volume` to vehicle capacity if not provided).

---

## 10. Service Layer (Pattern)
- Controllers must be thin; no business rules inside.
- Services encapsulate use-cases and orchestration.

**Controller**
```php
public function store(StoreTripRequest $request, TripService $service)
{
    $trip = $service->create($request->validated());
    return response()->json($trip, 201);
}
```

**Service**
```php
class TripService
{
    public function create(array $data)
    {
        return Trip::create([
            'customer_id'   => $data['customer_id'],
            'vehicle_id'    => $data['vehicle_id'],
            'actual_volume' => $data['actual_volume'],
            'price'         => $data['price'],
            'trip_time'     => $data['trip_time'],
            'created_by'    => auth()->id(),
            'status'        => 'active',
        ]);
    }
}
```

---

## 11. Authorization
- Implement role-based access using Policies.
- Admin: full access
- Staff: CRUD on operational data
- Driver: future scope (limited create/read)

---

## 12. Data Integrity & Conventions
- Use **foreign keys** and indexes.
- Prefer **soft deletes** over hard deletes.
- Add **status fields** to handle duplicates/cancellations.
- Implement **duplicate warnings** at application level (same customer + vehicle + close time window).

---

## 13. Reporting (v1)
- Total trips (by date range)
- Total volume delivered
- Revenue vs pending
- Fuel spend per vehicle

---

## 14. Non-Goals (v1)
- GPS tracking
- Automated pricing rules
- Driver mobile app
- Real-time tracking

---

## 15. Roadmap
- v1: Core CRUD + reports
- v2: Auth (Sanctum), roles/policies, improved filters
- v3: Public API stabilization, mobile client
- v4: Optional GPS integration and pricing rules

---

## 16. Coding Standards
- PSR-12 compliance
- Type-hinted methods where possible
- Consistent naming (snake_case DB, camelCase PHP)
- Unit tests for services (later phase)

---

## 17. Summary
This architecture prioritizes **clarity, correctness, and extensibility**. Strict adherence to the service layer and validation boundaries is required to maintain long-term code quality.

