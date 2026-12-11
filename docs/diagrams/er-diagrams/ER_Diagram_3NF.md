# College Bus Route Management System

<p align="center">

**DATABASE MANAGEMENT SYSTEM (DBMS) PROJECT**

*Normalized Entity Relationship Diagram Documentation*

![Project](https://img.shields.io/badge/Project-College%20Bus%20Management-blue?style=for-the-badge)
![Database](https://img.shields.io/badge/Database-3NF%20Design-green?style=for-the-badge)
![Entities](https://img.shields.io/badge/Entities-08-orange?style=for-the-badge)
![Relationships](https://img.shields.io/badge/Relationships-07-purple?style=for-the-badge)

</p>

---

## 1. Introduction

The **College Bus Route Management System** is designed to help students access college transportation information, including bus routes, stops, departure timings, and assigned buses.

Students can search for routes, suggest new buses, and request modifications to existing bus information. Administrators review these submissions and approve or reject the requests.

The database design consists of **8 entities connected through 7 relationships**. It includes primary keys, foreign keys, and an associative entity to organize the database structure and reduce unnecessary data duplication.

The design follows normalization principles with the goal of achieving **Third Normal Form (3NF)**.

### 1.1 Entity Summary

| No. | Entity | Purpose |
|---:|---|---|
| 1 | `STUDENT` | Stores student information |
| 2 | `ADMIN` | Stores administrator information |
| 3 | `BUS` | Stores college bus details |
| 4 | `ROUTE` | Stores available bus routes |
| 5 | `STOP` | Stores bus stop information |
| 6 | `SCHEDULE` | Stores bus departure schedules and assignments |
| 7 | `SUBMISSION` | Stores student suggestions and modification requests |
| 8 | `ROUTE_STOP` | Connects routes with their stops and maintains stop order |

## 2. Entities and Attributes

An entity represents a real-world object or concept about which information is stored in the database.

### 2.1 `STUDENT`

Stores basic information about students who use the system.

| Attribute | Key | Description |
|---|---|---|
| `student_id` | PK | Unique identification number of the student |
| `name` | — | Full name of the student |

### 2.2 `ADMIN`

Stores administrator identification and login information.

| Attribute | Key | Description |
|---|---|---|
| `admin_id` | PK | Unique identification number of the administrator |
| `username` | — | Administrator's username |

### 2.3 `BUS`

Stores information about college buses.

| Attribute | Key | Description |
|---|---|---|
| `bus_id` | PK | Unique identification number of the bus |
| `bus_name` | UNIQUE | Unique bus registration or identification number |

The `UNIQUE` constraint prevents two bus records from having the same bus number.

### 2.4 `ROUTE`

Stores details about available college bus routes.

| Attribute | Key | Description |
|---|---|---|
| `route_id` | PK | Unique identification number of the route |
| `route_name` | — | Name of the bus route |

### 2.5 `STOP`

Stores information about bus stops.

| Attribute | Key | Description |
|---|---|---|
| `stop_id` | PK | Unique identification number of the stop |
| `stop_name` | — | Name of the bus stop |

### 2.6 `SCHEDULE`

Stores bus departure schedule information and connects buses with routes.

| Attribute | Key | Description |
|---|---|---|
| `schedule_id` | PK | Unique identification number of the schedule |
| `departure_time` | — | Scheduled departure time of the bus |
| `route_id` | FK | References `ROUTE(route_id)` |
| `bus_id` | FK | References `BUS(bus_id)` |

### 2.7 `SUBMISSION`

Stores suggestions and modification requests submitted by students.

| Attribute | Key | Description |
|---|---|---|
| `submission_id` | PK | Unique identification number of the submission |
| `submission_type` | — | Type of suggestion or modification request |
| `status` | — | Current status of the submission |
| `student_id` | FK | References `STUDENT(student_id)` |
| `admin_id` | FK | References `ADMIN(admin_id)`; nullable while pending |
| `bus_id` | FK | References `BUS(bus_id)`; nullable for a new-bus suggestion |

### 2.8 `ROUTE_STOP`

Acts as an associative entity connecting routes and stops. It also maintains the sequence of stops along a route.

| Attribute | Key | Description |
|---|---|---|
| `route_stop_id` | PK | Unique identification number of the route-stop association |
| `route_id` | FK | References `ROUTE(route_id)` |
| `stop_id` | FK | References `STOP(stop_id)` |
| `stop_order` | — | Position of the stop along the route |

The `stop_order` attribute helps identify the correct sequence of stops within a route.

## 3. Primary Keys

A Primary Key (PK) uniquely identifies each record in a database table.

| Entity | Primary Key |
|---|---|
| `STUDENT` | `student_id` |
| `ADMIN` | `admin_id` |
| `BUS` | `bus_id` |
| `ROUTE` | `route_id` |
| `STOP` | `stop_id` |
| `SCHEDULE` | `schedule_id` |
| `SUBMISSION` | `submission_id` |
| `ROUTE_STOP` | `route_stop_id` |

Each entity has its own primary key so that every record can be uniquely identified.

## 4. Foreign Keys

A Foreign Key (FK) connects one table to another by referencing its primary key.

| Table | Foreign Key | References |
|---|---|---|
| `SCHEDULE` | `route_id` | `ROUTE(route_id)` |
| `SCHEDULE` | `bus_id` | `BUS(bus_id)` |
| `SUBMISSION` | `student_id` | `STUDENT(student_id)` |
| `SUBMISSION` | `admin_id` | `ADMIN(admin_id)` |
| `SUBMISSION` | `bus_id` | `BUS(bus_id)` |
| `ROUTE_STOP` | `route_id` | `ROUTE(route_id)` |
| `ROUTE_STOP` | `stop_id` | `STOP(stop_id)` |

These foreign keys maintain referential integrity between related tables.

## 5. Relationships and Cardinalities

A relationship represents an association between two entities. The ER diagram contains **7 relationships**.

### 5.1 Relationship Summary

| No. | Entity 1 | Relationship | Entity 2 | Cardinality |
|---:|---|---|---|---|
| 1 | `STUDENT` | Submits | `SUBMISSION` | 1:M |
| 2 | `ADMIN` | Reviews | `SUBMISSION` | 1:M |
| 3 | `BUS` | Referenced In | `SUBMISSION` | 1:M |
| 4 | `ROUTE` | Contains | `ROUTE_STOP` | 1:M |
| 5 | `STOP` | Included In | `ROUTE_STOP` | 1:M |
| 6 | `ROUTE` | Has | `SCHEDULE` | 1:M |
| 7 | `BUS` | Assigned To | `SCHEDULE` | 1:M |

### 5.2 Detailed Relationship Explanation

1. **`STUDENT` — Submits — `SUBMISSION`**
   - One student can submit multiple suggestions or modification requests.
   - Each submission belongs to one student.
   - Cardinality: One-to-Many (1:M).

2. **`ADMIN` — Reviews — `SUBMISSION`**
   - One administrator can review multiple student submissions.
   - A submission may remain pending until it is reviewed.
   - `admin_id` can be NULL while a submission is pending.
   - Cardinality: One-to-Many (1:M).

3. **`BUS` — Referenced In — `SUBMISSION`**
   - One bus can be referenced in multiple modification requests.
   - A submission can reference zero or one existing bus.
   - `bus_id` can be NULL when suggesting a new bus.
   - Cardinality: One-to-Many (1:M).

4. **`ROUTE` — Contains — `ROUTE_STOP`**
   - One route can contain multiple route-stop records.
   - Each route-stop record belongs to one route.
   - Cardinality: One-to-Many (1:M).

5. **`STOP` — Included In — `ROUTE_STOP`**
   - One stop can be included in multiple routes.
   - Each route-stop record refers to one stop.
   - Cardinality: One-to-Many (1:M).

6. **`ROUTE` — Has — `SCHEDULE`**
   - One route can have multiple schedules.
   - Each schedule belongs to one route.
   - Cardinality: One-to-Many (1:M).

7. **`BUS` — Assigned To — `SCHEDULE`**
   - One bus can be assigned to multiple schedule records.
   - Each schedule is associated with one bus.
   - Cardinality: One-to-Many (1:M).

## 6. Understanding Cardinality Symbols

Cardinality specifies the number of records that can participate in a relationship.

| Symbol | Relationship | Meaning |
|---|---|---|
| `1` | One | A single record |
| `M` | Many | Multiple records |
| `1:1` | One-to-One | One record is associated with one other record |
| `1:M` | One-to-Many | One record can be associated with multiple records |
| `M:N` | Many-to-Many | Multiple records can be associated with multiple records |

### 6.1 Example: Student and Submission

```text
STUDENT (1) ───────── (M) SUBMISSION
```

This means one student can submit multiple requests, while each request belongs to one student.

## 7. Role of the `ROUTE_STOP` Entity

The `ROUTE_STOP` entity connects the `ROUTE` and `STOP` entities.

A single route may contain several stops, and a single stop may be part of multiple routes. Therefore, the relationship between `ROUTE` and `STOP` is conceptually Many-to-Many (M:N).

The `ROUTE_STOP` entity converts this relationship into two One-to-Many (1:M) relationships:

```text
ROUTE (1) ───── (M) ROUTE_STOP (M) ───── (1) STOP
```

The `stop_order` attribute records the sequence of stops along each route.

This structure avoids storing multiple stop values in a single route record and makes route-stop associations easier to manage.

## 8. Normalization

Normalization is the process of organizing database tables to reduce unnecessary data duplication and prevent insertion, update, and deletion anomalies.

The database design follows these normalization principles:

| Normal Form | Rule | Application |
|---|---|---|
| 1NF | Each attribute contains atomic values | Each field stores a single value |
| 2NF | No partial dependency on a candidate key | Tables use single-column primary keys |
| 3NF | No transitive dependency of non-key attributes on a candidate key | Attributes are organized according to their dependencies |

### 8.1 Improvements for Normalization

- Separate student and administrator information into individual entities.
- Store bus and route information separately.
- Use `ROUTE_STOP` to resolve the many-to-many relationship between routes and stops.
- Store bus schedules in `SCHEDULE`.
- Store student suggestions and modification requests in `SUBMISSION`.
- Use foreign keys to connect related entities.
- Use `stop_order` to maintain the sequence of stops within a route.

**Note:** The diagram represents a 3NF-oriented design. Final 3NF compliance must be verified using the actual functional dependencies and relational table definitions.

## 9. System Workflow

| Step | User | Operation |
|---:|---|---|
| 1 | Student | Views available bus routes and stops |
| 2 | Student | Searches for routes and departure timings |
| 3 | Student | Suggests a new bus or requests an edit |
| 4 | System | Stores the submission |
| 5 | Admin | Reviews student submissions |
| 6 | Admin | Approves or rejects requests |
| 7 | Admin | Manages buses, routes, stops, and schedules |

### 9.1 Main Functionalities

- **Route Management:** View and manage college bus routes.
- **Stop Management:** Maintain information about bus stops.
- **Schedule Management:** Maintain bus departure schedules.
- **Bus Management:** Store and manage bus information.
- **Student Submissions:** Allow students to suggest new buses and request modifications.
- **Admin Review:** Allow administrators to approve or reject submissions.

## 10. ER Diagram Statistics

| Component | Total |
|---|---:|
| Entities | 8 |
| Attributes | 24 |
| Relationships | 7 |
| Primary Keys | 8 |
| Foreign Key Attributes | 7 |
| Unique Constraints | 1 |
| One-to-Many Relationships | 7 |

## 11. Database Design Constraints

The following additional constraints are recommended when implementing the relational database:

| Table | Constraint | Purpose |
|---|---|---|
| `BUS` | `UNIQUE(bus_number)` | Prevents duplicate bus numbers |
| `ROUTE_STOP` | `UNIQUE(route_id, stop_id)` | Prevents duplicate stop associations within a route |
| `ROUTE_STOP` | `UNIQUE(route_id, stop_order)` | Prevents duplicate stop positions within a route |

Additional considerations:

- `admin_id` in `SUBMISSION` should be nullable while a submission is pending.
- `bus_id` in `SUBMISSION` should be nullable for new-bus suggestions.
- `student_id` in `SUBMISSION` should be mandatory.
- `route_id` and `stop_id` in `ROUTE_STOP` should be mandatory.
- `route_id` and `bus_id` in `SCHEDULE` should be mandatory if every schedule must have an assigned route and bus.

## 12. Conclusion

The College Bus Route Management System uses an organized database structure consisting of eight entities and seven relationships.

The ER diagram identifies the entities, attributes, primary keys, foreign keys, relationships, and cardinalities required for managing college transportation information.

The use of `ROUTE_STOP` resolves the many-to-many relationship between routes and stops, while `SUBMISSION` supports student suggestions and modification requests.

The design provides a foundation for implementing the database using a Relational Database Management System (RDBMS).

---

<p align="center">

**Project:** College Bus Route Management System

**Subject:** Database Management Systems (DBMS)

**Documentation:** Normalized Entity Relationship Diagram

</p>
