COLLEGE BUS ROUTE MANAGEMENT SYSTEM

<p align="center">DATABASE MANAGEMENT SYSTEM (DBMS) PROJECT

Entity Relationship Diagram Documentation

"Project" (https://img.shields.io/badge/Project-College%20Bus%20Management-blue?style=for-the-badge)
"Database" (https://img.shields.io/badge/Database-ER%20Model-green?style=for-the-badge)
"Entities" (https://img.shields.io/badge/Entities-08-orange?style=for-the-badge)
"Relationships" (https://img.shields.io/badge/Relationships-06-purple?style=for-the-badge)

</p>---

ER Diagram Notation

The following symbols are used in the ER diagram:

Symbol| Name| Represents
▭| Rectangle| Entity
◇| Diamond| Relationship between entities
⬭| Oval| Attribute of an entity
PK| Primary Key| Uniquely identifies each record
FK| Foreign Key| References another table's primary key
1| One| Single record
M| Many| Multiple records
1 : M| One-to-Many| One record is associated with multiple records

Relationship Examples

Relationship| Meaning
STUDENT — Submits — SUBMISSION| One student can submit many requests
ADMIN — Reviews — SUBMISSION| One administrator can review many requests
ROUTE — Contains — ROUTE_STOP| One route can contain many stops
STOP — Included In — ROUTE_STOP| One stop can belong to many routes
ROUTE — Has — SCHEDULE| One route can have many schedules
BUS — Assigned To — SCHEDULE| One bus can have many schedule records

---

1. Project Overview

The College Bus Route Management System is designed to help students easily access college transportation information. Students can view bus routes, stops, timings, and assigned buses. They can also search for routes, suggest new buses, and request changes to existing bus information.

The administrator reviews submitted requests and approves or rejects them while managing routes, stops, buses, and schedules.

2. Database Overview

The database consists of 8 entities that store and manage the information required by the system.

No.| Entity| Purpose
1| STUDENT| Stores student information
2| ADMIN| Stores administrator information
3| BUS| Stores bus details
4| ROUTE| Stores route information
5| STOP| Stores bus stop details
6| SCHEDULE| Stores bus timings and assignments
7| SUBMISSION| Stores student suggestions and edit requests
8| ROUTE_STOP| Connects routes with their stops

3. Entities and Attributes

3.1 STUDENT

Attribute| Description
student_id (PK)| Unique student identification
name| Student's name

3.2 ADMIN

Attribute| Description
admin_id (PK)| Unique administrator identification
username| Administrator username

3.3 BUS

Attribute| Description
bus_id (PK)| Unique bus identification
bus_number| Bus registration or number

3.4 ROUTE

Attribute| Description
route_id (PK)| Unique route identification
route_name| Name of the route

3.5 STOP

Attribute| Description
stop_id (PK)| Unique stop identification
stop_name| Name of the bus stop

3.6 SCHEDULE

Attribute| Description
schedule_id (PK)| Unique schedule identification
departure_time| Bus departure time

3.7 SUBMISSION

Attribute| Description
submission_id (PK)| Unique submission identification
submission_type| Type of request
status| Current approval status

3.8 ROUTE_STOP

Attribute| Description
route_stop_id (PK)| Unique route-stop identification

4. Relationships and Cardinality

No.| Entity 1| Relationship| Entity 2| Cardinality
1| STUDENT| Submits| SUBMISSION| 1 : M
2| ADMIN| Reviews| SUBMISSION| 1 : M
3| ROUTE| Contains| ROUTE_STOP| 1 : M
4| STOP| Included In| ROUTE_STOP| 1 : M
5| ROUTE| Has| SCHEDULE| 1 : M
6| BUS| Assigned To| SCHEDULE| 1 : M

5. Explanation of Cardinality

- 1 : 1 (One-to-One): One record is associated with only one other record.
- 1 : M (One-to-Many): One record can be associated with multiple records.
- M : N (Many-to-Many): Multiple records can be associated with multiple records.

Examples from the System

- One student can submit multiple requests.
- One administrator can review multiple submissions.
- One route can contain multiple stops through ROUTE_STOP.
- One stop can be included in multiple routes through ROUTE_STOP.
- One route can have multiple schedules.
- One bus can be assigned to multiple schedules.

6. Purpose of ROUTE_STOP

The ROUTE_STOP entity connects the ROUTE and STOP entities.

A route may contain several stops, and a stop may be shared by multiple routes. This creates a many-to-many relationship between ROUTE and STOP.

The ROUTE_STOP entity resolves this relationship by storing each route-stop association separately.

7. System Workflow

1. Students access the system.
2. Students view available buses, routes, stops, and schedules.
3. Students search for the required bus route.
4. Students can suggest a new bus or request changes to existing bus information.
5. The system stores these requests in the SUBMISSION entity.
6. The administrator reviews the submitted requests.
7. The administrator approves or rejects each request.
8. Approved changes are reflected in the system's transportation information.

8. Database Design Notes

The primary key (PK) uniquely identifies each record in an entity.

For the actual relational database implementation, foreign keys (FK) should connect related tables.

Table| Foreign Key| References
SCHEDULE| route_id| ROUTE(route_id)
SCHEDULE| bus_id| BUS(bus_id)
ROUTE_STOP| route_id| ROUTE(route_id)
ROUTE_STOP| stop_id| STOP(stop_id)
SUBMISSION| student_id| STUDENT(student_id)
SUBMISSION| admin_id| ADMIN(admin_id)

The "admin_id" in SUBMISSION can be nullable until an administrator reviews the request.

9. Conclusion

The College Bus Route Management System provides an organized way to manage college transportation information. The database design uses eight entities and six main relationships to represent students, administrators, buses, routes, stops, schedules, and submissions.

This structure helps maintain organized transportation records and supports student requests and administrator approval processes.
