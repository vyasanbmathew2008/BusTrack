COLLEGE BUS ROUTE MANAGEMENT SYSTEM

<p align="center">DATABASE MANAGEMENT SYSTEM (DBMS) PROJECT

Entity Relationship (ER) Diagram Documentation

<img src="https://img.shields.io/badge/Project-College%20Bus%20Management-blue?style=for-the-badge" alt="Project">
<img src="https://img.shields.io/badge/Database-ER%20Model-green?style=for-the-badge" alt="Database">
<img src="https://img.shields.io/badge/Entities-08-orange?style=for-the-badge" alt="Entities">
<img src="https://img.shields.io/badge/Relationships-06-purple?style=for-the-badge" alt="Relationships"></p>---

ER Diagram Notation

The following symbols are used in the Entity Relationship Diagram:

Symbol| Name| Represents
▭| Rectangle| Entity
◇| Diamond| Relationship between entities
⬭| Oval| Attribute of an entity
PK| Primary Key| Uniquely identifies each record
FK| Foreign Key| References another table's primary key
1| One| Single record
M| Many| Multiple records
1 : 1| One-to-One| One record is associated with one other record
1 : M| One-to-Many| One record can be associated with multiple records
M : N| Many-to-Many| Multiple records can be associated with multiple records

1. Introduction

The College Bus Route Management System is designed to simplify the management of college transportation facilities.

It helps students view available bus routes, stops, timings, and assigned buses. Students can also search for routes, suggest new buses, and request modifications to existing bus information.

The Administrator manages the transportation details and reviews student submissions by approving or rejecting requests.

This document explains the database structure through its entities, attributes, primary keys, relationships, and cardinalities.

---

2. Overview of the ER Diagram

The database consists of 8 main entities, connected through 6 relationships.

Sl. No.| Entity| Purpose
1| STUDENT| Stores student information
2| ADMIN| Stores administrator information
3| BUS| Stores college bus details
4| ROUTE| Stores available bus routes
5| STOP| Stores bus stop information
6| SCHEDULE| Stores bus departure schedules
7| SUBMISSION| Stores student suggestions and edit requests
8| ROUTE_STOP| Connects routes with their stops

---

3. Entities and Attributes

An Entity represents a real-world object or concept about which information is stored in the database.

3.1 STUDENT

Stores basic information about students who use the system.

Attribute| Key| Description
student_id| PK| Unique identification number of the student
name| —| Full name of the student

3.2 ADMIN

Stores administrator identification and login information.

Attribute| Key| Description
admin_id| PK| Unique identification number of the administrator
username| —| Administrator's username

3.3 BUS

Stores information about college buses.

Attribute| Key| Description
bus_id| PK| Unique identification number of the bus
bus_number| —| Bus registration or identification number

3.4 ROUTE

Stores details about the available college bus routes.

Attribute| Key| Description
route_id| PK| Unique identification number of the route
route_name| —| Name of the bus route

3.5 STOP

Stores information about bus stops.

Attribute| Key| Description
stop_id| PK| Unique identification number of the stop
stop_name| —| Name of the bus stop

3.6 SCHEDULE

Stores bus departure schedule information.

Attribute| Key| Description
schedule_id| PK| Unique identification number of the schedule
departure_time| —| Scheduled departure time of the bus

3.7 SUBMISSION

Stores suggestions and modification requests submitted by students.

Attribute| Key| Description
submission_id| PK| Unique identification number of the submission
submission_type| —| Type of suggestion or modification request
status| —| Current status of the submission

3.8 ROUTE_STOP

Acts as an associative entity connecting routes and stops.

Attribute| Key| Description
route_stop_id| PK| Unique identification number of the route-stop association

---

4. Primary Keys (PK)

A Primary Key (PK) is an attribute that uniquely identifies each record in a database table.

The following primary keys are used in the system:

Entity| Primary Key
STUDENT| student_id
ADMIN| admin_id
BUS| bus_id
ROUTE| route_id
STOP| stop_id
SCHEDULE| schedule_id
SUBMISSION| submission_id
ROUTE_STOP| route_stop_id

Note: Each entity has its own primary key to ensure that every record can be uniquely identified.

---

5. Relationships and Cardinalities

A Relationship represents an association between two entities.

The ER diagram contains 6 relationships, and all six use One-to-Many (1:M) cardinality.

5.1 Relationship Summary

Sl. No.| Entity 1| Relationship| Entity 2| Cardinality
1| STUDENT| Submits| SUBMISSION| 1:M
2| ADMIN| Reviews| SUBMISSION| 1:M
3| ROUTE| Contains| ROUTE_STOP| 1:M
4| STOP| Included In| ROUTE_STOP| 1:M
5| ROUTE| Has| SCHEDULE| 1:M
6| BUS| Assigned To| SCHEDULE| 1:M

5.2 Detailed Relationship Explanation

1. STUDENT — Submits — SUBMISSION

- One student can submit multiple suggestions or modification requests.
- Each submission is associated with one student.
- Cardinality: One-to-Many (1:M).

2. ADMIN — Reviews — SUBMISSION

- One administrator can review multiple student submissions.
- Each reviewed submission is associated with an administrator.
- A submission may remain pending until it is reviewed.
- Cardinality: One-to-Many (1:M).

3. ROUTE — Contains — ROUTE_STOP

- One route can contain multiple stops.
- Each route-stop record belongs to one route.
- Cardinality: One-to-Many (1:M).

4. STOP — Included In — ROUTE_STOP

- One stop can be included in multiple routes.
- Each route-stop record refers to one stop.
- Cardinality: One-to-Many (1:M).

5. ROUTE — Has — SCHEDULE

- One route can have multiple schedules.
- Each schedule belongs to one route.
- Cardinality: One-to-Many (1:M).

6. BUS — Assigned To — SCHEDULE

- One bus can be assigned to multiple schedules.
- Each schedule is associated with one bus.
- Cardinality: One-to-Many (1:M).

---

6. Understanding Cardinality Symbols

Cardinality specifies the number of records that can participate in a relationship.

Symbol| Relationship| Meaning
1| One| A single record
M| Many| Multiple records
1:1| One-to-One| One record is associated with one other record
1:M| One-to-Many| One record can be associated with multiple records
M:N| Many-to-Many| Multiple records can be associated with multiple records

Example: Student and Submission

STUDENT (1) ───────── (M) SUBMISSION

This means:

- One student can submit many requests.
- Each request belongs to one student.

---

7. Role of the ROUTE_STOP Entity

The ROUTE_STOP entity connects the ROUTE and STOP entities.

A single route may contain several stops, and a single stop may be part of multiple routes.

Therefore, the relationship between ROUTE and STOP is conceptually Many-to-Many (M:N).

The ROUTE_STOP entity converts this relationship into two One-to-Many (1:M) relationships.

ROUTE| ROUTE_STOP| STOP
One route| Multiple route-stop records| One stop
Multiple routes| Multiple route-stop records| One stop may be reused

Purpose: This structure avoids storing multiple stop values in a single route record and makes route-stop associations easier to manage.

---

8. Working of the System

The system operates through the following steps:

Step| User| Operation
1| Student| Views available bus routes and stops
2| Student| Searches for routes and departure timings
3| Student| Suggests a new bus or requests an edit
4| System| Stores the submission
5| Admin| Reviews student submissions
6| Admin| Approves or rejects requests
7| Admin| Manages buses, routes, stops, and schedules

Main Functionalities

- Route Management: View and manage college bus routes.
- Stop Management: Maintain information about bus stops.
- Schedule Management: Maintain bus departure schedules.
- Bus Management: Store and manage bus information.
- Student Submissions: Allow students to suggest new buses and request modifications.
- Admin Review: Allow administrators to approve or reject submissions.

---

9. ER Diagram Statistics

Component| Total
Entities| 8
Attributes| 16
Relationships| 6
Primary Keys| 8
One-to-Many Relationships| 6

---

10. Important Database Design Notes

The current ER diagram is a simplified conceptual design. Before implementing it as relational database tables, the following foreign keys should be included:

Table| Foreign Key| References
SCHEDULE| route_id| ROUTE(route_id)
SCHEDULE| bus_id| BUS(bus_id)
ROUTE_STOP| route_id| ROUTE(route_id)
ROUTE_STOP| stop_id| STOP(stop_id)
SUBMISSION| student_id| STUDENT(student_id)
SUBMISSION| admin_id| ADMIN(admin_id)
SUBMISSION| bus_id| BUS(bus_id)

The admin_id can be NULL while a submission is pending. The bus_id can be NULL for a suggestion to add a new bus.

Additional Note: The relationship between BUS and SUBMISSION should also be represented in the ER diagram if submissions include requests to edit existing buses.

---

11. Conclusion

The College Bus Route Management System provides an organized database structure for managing college transportation information.

The ER diagram identifies the major entities, their attributes, primary keys, and relationships. It also uses an associative entity, ROUTE_STOP, to manage the connection between routes and stops.

This database design provides a foundation for implementing the system using a Relational Database Management System (RDBMS).

---

<p align="center">Project: College Bus Route Management System

Subject: Database Management Systems (DBMS)

Documentation: Entity Relationship Diagram (ERD)

</p>
