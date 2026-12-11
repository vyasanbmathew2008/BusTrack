# College Bus Route Management System

<p align="center">
  <strong>DATABASE MANAGEMENT SYSTEM (DBMS) PROJECT</strong><br>
  Third Normal Form (3NF) Entity Relationship Diagram Documentation
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-College%20Bus%20Management-blue?style=for-the-badge" alt="College Bus Management Project">
  <img src="https://img.shields.io/badge/Database-3NF%20Design-green?style=for-the-badge" alt="3NF Database Design">
  <img src="https://img.shields.io/badge/Entities-08-orange?style=for-the-badge" alt="8 Entities">
  <img src="https://img.shields.io/badge/Relationships-07-purple?style=for-the-badge" alt="7 Relationships">
</p>

---

## 1. Introduction

The College Bus Route Management System is designed to help students view bus routes, stops, schedules, and assigned buses. Students can search for routes, suggest new buses, and request changes to existing bus information. The admin reviews and approves or rejects submissions and manages the bus routes, stops, and schedules.

The initial ER diagram has been improved and structured according to **Third Normal Form (3NF)** principles to reduce data redundancy, improve data consistency, and maintain data integrity.

The improved design contains eight entities connected through seven relationships.

### 1.1 Entity Summary

| No. | Entity | Description |
|---|---|---|
| 1 | STUDENT | Stores student information. |
| 2 | ADMIN | Stores administrator information. |
| 3 | BUS | Stores bus details. |
| 4 | ROUTE | Stores route information. |
| 5 | STOP | Stores bus stop information. |
| 6 | SCHEDULE | Stores bus schedule and assignments. |
| 7 | SUBMISSION | Stores student suggestions and edit requests. |
| 8 | ROUTE_STOP | Connects routes with their stops and maintains stop order. |

## 2. Entities and Attributes

The improved ER diagram contains eight entities and twenty-four attributes.

### 2.1 STUDENT

Stores information about students using the system.

| Attribute | Description |
|---|---|
| student_id (PK) | Unique identifier for each student. |
| name | Name of the student. |

### 2.2 ADMIN

Stores administrator information.

| Attribute | Description |
|---|---|
| admin_id (PK) | Unique identifier for each admin. |
| username | Username of the admin. |

### 2.3 BUS

Stores information about college buses.

| Attribute | Description |
|---|---|
| bus_id (PK) | Unique identifier for each bus. |
| bus_name | Name of the bus. |

### 2.4 ROUTE

Stores information about bus routes.

| Attribute | Description |
|---|---|
| route_id (PK) | Unique identifier for each route. |
| route_name | Name of the route. |

### 2.5 STOP

Stores information about bus stops.

| Attribute | Description |
|---|---|
| stop_id (PK) | Unique identifier for each stop. |
| stop_name | Name of the stop. |

### 2.6 SCHEDULE

Stores bus schedules and their assigned routes and buses.

| Attribute | Description |
|---|---|
| schedule_id (PK) | Unique identifier for each schedule. |
| departure_time | Departure time of the bus. |
| route_id (FK) | References the ROUTE entity. |
| bus_id (FK) | References the BUS entity. |

### 2.7 SUBMISSION

Stores student suggestions and requests for changes to bus information.

| Attribute | Description |
|---|---|
| submission_id (PK) | Unique identifier for each submission. |
| submission_type | Type of submission. |
| status | Current status of the submission. |
| student_id (FK) | References the STUDENT entity. |
| admin_id (FK, Nullable) | References the ADMIN entity that reviews the submission. |
| bus_id (FK, Nullable) | References the BUS entity when an existing bus is involved. |

**Note:** `admin_id` can be NULL while a submission is pending. `bus_id` can be NULL when a student suggests a new bus.

### 2.8 ROUTE_STOP

Connects routes with their stops and maintains the order of stops within each route.

| Attribute | Description |
|---|---|
| route_stop_id (PK) | Unique identifier for each route-stop record. |
| route_id (FK) | References the ROUTE entity. |
| stop_id (FK) | References the STOP entity. |
| stop_order | Position of the stop within a route. |

## 3. Primary Keys

A Primary Key (PK) uniquely identifies each record in a table. Each entity has its own primary key.

| Entity | Primary Key |
|---|---|
| STUDENT | student_id |
| ADMIN | admin_id |
| BUS | bus_id |
| ROUTE | route_id |
| STOP | stop_id |
| SCHEDULE | schedule_id |
| SUBMISSION | submission_id |
| ROUTE_STOP | route_stop_id |

**Total Primary Keys: 8**

## 4. Foreign Keys

A Foreign Key (FK) connects one entity to another and maintains referential integrity.

| Entity | Foreign Key | References |
|---|---|---|
| SCHEDULE | route_id | ROUTE(route_id) |
| SCHEDULE | bus_id | BUS(bus_id) |
| SUBMISSION | student_id | STUDENT(student_id) |
| SUBMISSION | admin_id | ADMIN(admin_id) |
| SUBMISSION | bus_id | BUS(bus_id) |
| ROUTE_STOP | route_id | ROUTE(route_id) |
| ROUTE_STOP | stop_id | STOP(stop_id) |

**Total Foreign Key Attributes: 7**

## 5. Relationships and Cardinalities

The improved ER diagram contains seven relationships.

| No. | Entity 1 | Relationship | Entity 2 | Cardinality |
|---|---|---|---|---|
| 1 | STUDENT | Submits | SUBMISSION | 1 : M |
| 2 | ADMIN | Reviews | SUBMISSION | 1 : M |
| 3 | BUS | Referenced In | SUBMISSION | 1 : M |
| 4 | ROUTE | Contains | ROUTE_STOP | 1 : M |
| 5 | STOP | Included In | ROUTE_STOP | 1 : M |
| 6 | ROUTE | Has | SCHEDULE | 1 : M |
| 7 | BUS | Assigned To | SCHEDULE | 1 : M |

### 5.1 Relationship Explanation

**1. STUDENT — SUBMITS — SUBMISSION (1:M)**

- One student can submit multiple suggestions or edit requests.
- Each submission belongs to one student.

**2. ADMIN — REVIEWS — SUBMISSION (1:M)**

- One admin can review multiple submissions.
- A submission can be assigned to one admin for review.
- The admin reference can be NULL until the submission is reviewed or assigned.

**3. BUS — REFERENCED IN — SUBMISSION (1:M)**

- One bus can be referenced in multiple submissions.
- A submission can reference one existing bus.
- The bus reference can be NULL for a new-bus suggestion.

**4. ROUTE — CONTAINS — ROUTE_STOP (1:M)**

- One route can contain multiple route-stop records.
- Each route-stop record belongs to one route.

**5. STOP — INCLUDED IN — ROUTE_STOP (1:M)**

- One stop can appear in multiple route-stop records.
- Each route-stop record refers to one stop.

**6. ROUTE — HAS — SCHEDULE (1:M)**

- One route can have multiple schedules.
- Each schedule belongs to one route.

**7. BUS — ASSIGNED TO — SCHEDULE (1:M)**

- One bus can be assigned to multiple schedules.
- Each schedule is assigned to one bus.

## 6. Understanding Cardinality Symbols

| Symbol | Meaning | Description |
|---|---|---|
| 1 | One | One record in an entity. |
| M | Many | Multiple records in an entity. |
| 1:M | One-to-Many | One record is associated with multiple records in another entity. |

## 7. Role of ROUTE_STOP

The ROUTE_STOP entity is used to resolve the many-to-many relationship between ROUTE and STOP.

A route can contain multiple stops, and a stop can be included in multiple routes.

Instead of directly connecting ROUTE and STOP through a many-to-many relationship, the ROUTE_STOP entity stores the relationship using foreign keys.

The `stop_order` attribute maintains the sequence of stops along a route.

### 7.1 Improvements in ROUTE_STOP

The following additional constraints are recommended:

- `UNIQUE(route_id, stop_id)` ensures that the same stop is not added more than once to a route.
- `UNIQUE(route_id, stop_order)` ensures that each stop position is unique within a route.

These constraints help maintain route consistency and prevent duplicate stop positions.

## 8. Database Normalization

Normalization is the process of organizing database tables to reduce data redundancy and improve data integrity.

The improved database design is structured to satisfy **Third Normal Form (3NF)** under the functional dependencies and business rules described below.

### 8.1 First Normal Form (1NF)

A table satisfies 1NF when:

- Each attribute contains a single atomic value.
- There are no repeating groups.
- Each record can be uniquely identified.

**Improvement:**

- Attributes are stored as individual values.
- Repeating route-stop information is handled through ROUTE_STOP.
- Each entity has a primary key.

Therefore, the design is structured to satisfy 1NF.

### 8.2 Second Normal Form (2NF)

A table satisfies 2NF when:

- It is already in 1NF.
- Every non-key attribute depends on the whole of every candidate key.
- There are no partial dependencies.

**Improvement:**

- Each entity has a primary key.
- ROUTE_STOP uses a separate identifier, `route_stop_id`.
- The additional candidate keys are considered through the recommended uniqueness constraints.

For ROUTE_STOP, the assumed candidate keys are:

- `(route_id, stop_id)`
- `(route_id, stop_order)`

Under the stated business rules, `stop_order` depends on the complete route-stop combination rather than only part of a candidate key.

Therefore, the design is structured to satisfy 2NF under these assumptions.

### 8.3 Third Normal Form (3NF)

A table satisfies 3NF when:

- It is already in 2NF.
- It contains no transitive dependency of non-key attributes on candidate keys.

**Improvement:**

- Student information is stored separately in STUDENT.
- Admin information is stored separately in ADMIN.
- Bus information is stored separately in BUS.
- Route information is stored separately in ROUTE.
- Stop information is stored separately in STOP.
- Schedule details are stored in SCHEDULE.
- Student requests are stored in SUBMISSION.
- Route-stop relationships are stored in ROUTE_STOP.

This separation avoids storing unrelated entity details repeatedly and helps prevent update, insertion, and deletion anomalies.

Therefore, the design is structured to satisfy 3NF under the stated functional dependencies and business rules.

### 8.4 Functional Dependencies

A functional dependency describes how one attribute or a set of attributes determines another attribute or set of attributes.

The assumed functional dependencies are:

| Entity | Functional Dependency |
|---|---|
| STUDENT | student_id → name |
| ADMIN | admin_id → username |
| BUS | bus_id → bus_name |
| ROUTE | route_id → route_name |
| STOP | stop_id → stop_name |
| SCHEDULE | schedule_id → departure_time, route_id, bus_id |
| SUBMISSION | submission_id → submission_type, status, student_id, admin_id, bus_id |
| ROUTE_STOP | route_stop_id → route_id, stop_id, stop_order |

For ROUTE_STOP, the following additional candidate-key assumptions apply:

- `(route_id, stop_id) → stop_order`
- `(route_id, stop_order) → stop_id`

These assumptions require that a stop appears only once in a route and that each stop position is unique within that route.

### 8.5 Improvements from Initial ER Diagram to 3NF

| No. | Improvement | Purpose |
|---|---|---|
| 1 | Added ROUTE_STOP entity | Resolves the many-to-many relationship between ROUTE and STOP. |
| 2 | Added stop_order attribute | Maintains the order of stops in each route. |
| 3 | Added foreign keys to SCHEDULE | Connects schedules with their routes and buses. |
| 4 | Added foreign keys to SUBMISSION | Connects submissions with students, admins, and buses. |
| 5 | Added nullable admin_id | Supports submissions that are awaiting admin review. |
| 6 | Added nullable bus_id | Supports suggestions for new buses. |
| 7 | Added route-stop uniqueness constraints | Prevents duplicate stops and stop positions within a route. |

### 8.6 Normalization Verification

| Normal Form | Design Consideration | Result |
|---|---|---|
| 1NF | Atomic attributes and no repeating groups. | Structured to satisfy |
| 2NF | No partial dependencies under the stated candidate keys. | Structured to satisfy |
| 3NF | No identified transitive dependencies under the stated functional dependencies. | Structured to satisfy |

**Note:** An ER diagram alone does not prove that a database is in 3NF. The normalization assessment depends on the actual table definitions, functional dependencies, candidate keys, and business rules.

## 9. System Workflow

The system follows the workflow below:

1. Students access the system.
2. Students view available buses, routes, stops, and schedules.
3. Students can search for bus routes.
4. Students can suggest a new bus or request changes to existing bus information.
5. The system stores each request in the SUBMISSION entity.
6. Admin reviews the submitted requests.
7. Admin approves or rejects the requests.
8. Approved changes are reflected in the relevant bus and route information.

### 9.1 Main System Functionalities

**Student Functionalities**
- View available bus routes.
- View bus stops and schedules.
- Search for routes.
- Suggest new buses.
- Request changes to existing bus information.

**Admin Functionalities**
- Review student submissions.
- Approve or reject requests.
- Manage bus information.
- Manage routes and stops.
- Manage bus schedules.

## 10. ER Diagram Statistics

The improved 3NF-oriented ER design contains the following:

| Description | Count |
|---|---:|
| Total Entities | 8 |
| Total Attributes | 24 |
| Total Relationships | 7 |
| Primary Keys | 8 |
| Foreign Key Attributes | 7 |
| Additional Unique Constraints | 2 |
| One-to-Many Relationships | 7 |

## 11. Database Design Constraints

The following SQL constraints are recommended for the ROUTE_STOP entity to maintain data integrity.

### 11.1 Prevent Duplicate Stops in a Route

```sql
ALTER TABLE ROUTE_STOP
ADD CONSTRAINT unique_route_stop
UNIQUE (route_id, stop_id);
```

This ensures that the same stop cannot be added more than once to the same route.

### 11.2 Prevent Duplicate Stop Positions

```sql
ALTER TABLE ROUTE_STOP
ADD CONSTRAINT unique_route_stop_order
UNIQUE (route_id, stop_order);
```

This ensures that each stop position is unique within a route.

### 11.3 Nullability Considerations

The following attributes allow NULL values under the described workflow:

- `SUBMISSION.admin_id`: NULL when a submission has not yet been assigned to an admin.
- `SUBMISSION.bus_id`: NULL when a student suggests a new bus.

These nullable foreign keys support the submission process.

**Note:** The two UNIQUE constraints are additional integrity rules. They do not independently establish 3NF. The normalization assessment depends on the functional dependencies and candidate keys.

## 12. Conclusion

The improved College Bus Route Management System ER design is structured according to Third Normal Form (3NF) principles.

The design contains eight entities, twenty-four attributes, and seven relationships. The ROUTE_STOP entity resolves the many-to-many relationship between routes and stops, while the additional foreign keys connect schedules and submissions with their related entities.

The recommended uniqueness constraints help prevent duplicate route-stop records and stop positions. Separating student, admin, bus, route, stop, schedule, and submission information reduces unnecessary data repetition and supports data integrity.

Overall, this design provides a structured foundation for implementing the College Bus Route Management System database.

---

<p align="center">
  <strong>College Bus Route Management System</strong><br>
  Database Management System (DBMS) Project<br>
  Third Normal Form (3NF) ER Diagram Documentation
</p>
