# College Bus Route Management System

\<p align="center">   \<strong>DATABASE MANAGEMENT SYSTEM (DBMS) PROJECT\</strong>\<br>   Initial Entity Relationship Diagram Documentation \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Project-College%20Bus%20Management-blue?style=for-the-badge](https://img.shields.io/badge/Project-College%20Bus%20Management-blue?style=for-the-badge)" alt="College Bus Management Project">   \<img src="[https://img.shields.io/badge/Database-Initial%20ER%20Model-green?style=for-the-badge](https://img.shields.io/badge/Database-Initial%20ER%20Model-green?style=for-the-badge)" alt="Initial ER Model">   \<img src="[https://img.shields.io/badge/Entities-08-orange?style=for-the-badge](https://img.shields.io/badge/Entities-08-orange?style=for-the-badge)" alt="8 Entities">   \<img src="[https://img.shields.io/badge/Relationships-07-purple?style=for-the-badge](https://img.shields.io/badge/Relationships-07-purple?style=for-the-badge)" alt="7 Relationships"> \</p>

## 1. Overview

The initial Entity Relationship (ER) diagram represents the database structure of the College Bus Route Management System.

The database consists of **8 main entities** connected through **7 relationships**. It manages student information, administrator details, buses, routes, stops, schedules, and student submissions.

### 1.1 Entity Summary

| No. | Entity       | Purpose                                      |
| --: | ------------ | -------------------------------------------- |
|   1 | `STUDENT`    | Stores student information                   |
|   2 | `ADMIN`      | Stores administrator information             |
|   3 | `BUS`        | Stores college bus details                   |
|   4 | `ROUTE`      | Stores available bus routes                  |
|   5 | `STOP`       | Stores bus stop information                  |
|   6 | `SCHEDULE`   | Stores bus departure schedules               |
|   7 | `SUBMISSION` | Stores student suggestions and edit requests |
|   8 | `ROUTE_STOP` | Connects routes with their stops             |

## 2. Entities and Attributes

An entity represents a real-world object or concept about which information is stored in the database.

### 2.1 `STUDENT`

Stores basic information about students who use the system.

| Attribute    | Key | Description                                 |
| ------------ | --- | ------------------------------------------- |
| `student_id` | PK  | Unique identification number of the student |
| `name`       | —   | Full name of the student                    |

### 2.2 `ADMIN`

Stores administrator identification and login information.

| Attribute  | Key | Description                                       |
| ---------- | --- | ------------------------------------------------- |
| `admin_id` | PK  | Unique identification number of the administrator |
| `username` | —   | Administrator's username                          |

### 2.3 `BUS`

Stores information about college buses.

| Attribute  | Key | Description                             |
| ---------- | --- | --------------------------------------- |
| `bus_id`   | PK  | Unique identification number of the bus |
| `bus_name` | —   | Name assigned to the bus                |

### 2.4 `ROUTE`

Stores details about available college bus routes.

| Attribute    | Key | Description                               |
| ------------ | --- | ----------------------------------------- |
| `route_id`   | PK  | Unique identification number of the route |
| `route_name` | —   | Name of the bus route                     |

### 2.5 `STOP`

Stores information about bus stops.

| Attribute   | Key | Description                              |
| ----------- | --- | ---------------------------------------- |
| `stop_id`   | PK  | Unique identification number of the stop |
| `stop_name` | —   | Name of the bus stop                     |

### 2.6 `SCHEDULE`

Stores bus departure schedule information.

| Attribute        | Key | Description                                  |
| ---------------- | --- | -------------------------------------------- |
| `schedule_id`    | PK  | Unique identification number of the schedule |
| `departure_time` | —   | Scheduled departure time of the bus          |
| `route_id`       | FK  | References `ROUTE(route_id)`                 |
| `bus_id`         | FK  | References `BUS(bus_id)`                     |

### 2.7 `SUBMISSION`

Stores suggestions and modification requests submitted by students.

| Attribute         | Key | Description                                                 |
| ----------------- | --- | ----------------------------------------------------------- |
| `submission_id`   | PK  | Unique identification number of the submission              |
| `submission_type` | —   | Type of suggestion or modification request                  |
| `status`          | —   | Current status of the submission                            |
| `student_id`      | FK  | References `STUDENT(student_id)`                            |
| `admin_id`        | FK  | References `ADMIN(admin_id)`; nullable while pending        |
| `bus_id`          | FK  | References `BUS(bus_id)`; nullable for a new-bus suggestion |

### 2.8 `ROUTE_STOP`

Acts as an associative entity connecting routes and stops.

| Attribute       | Key | Description                                                |
| --------------- | --- | ---------------------------------------------------------- |
| `route_stop_id` | PK  | Unique identification number of the route-stop association |
| `route_id`      | FK  | References `ROUTE(route_id)`                               |
| `stop_id`       | FK  | References `STOP(stop_id)`                                 |

## 3. Primary Keys

A primary key uniquely identifies each record in a database table.

| Entity       | Primary Key     |
| ------------ | --------------- |
| `STUDENT`    | `student_id`    |
| `ADMIN`      | `admin_id`      |
| `BUS`        | `bus_id`        |
| `ROUTE`      | `route_id`      |
| `STOP`       | `stop_id`       |
| `SCHEDULE`   | `schedule_id`   |
| `SUBMISSION` | `submission_id` |
| `ROUTE_STOP` | `route_stop_id` |

Each entity has its own primary key so that every record can be uniquely identified.

## 4. Foreign Keys

A foreign key establishes a connection between two database tables by referencing the primary key of another table.

| Table        | Foreign Key  | References            |
| ------------ | ------------ | --------------------- |
| `SCHEDULE`   | `route_id`   | `ROUTE(route_id)`     |
| `SCHEDULE`   | `bus_id`     | `BUS(bus_id)`         |
| `SUBMISSION` | `student_id` | `STUDENT(student_id)` |
| `SUBMISSION` | `admin_id`   | `ADMIN(admin_id)`     |
| `SUBMISSION` | `bus_id`     | `BUS(bus_id)`         |
| `ROUTE_STOP` | `route_id`   | `ROUTE(route_id)`     |
| `ROUTE_STOP` | `stop_id`    | `STOP(stop_id)`       |

The `admin_id` value can be `NULL` while a submission is pending. The `bus_id` value can be `NULL` when a student suggests adding a new bus.

## 5. Relationships and Cardinalities

A relationship represents an association between two entities. The initial ER diagram contains **7 relationships**.

### 5.1 Relationship Summary

| No. | Entity 1  | Relationship  | Entity 2     | Cardinality |
| --: | --------- | ------------- | ------------ | ----------- |
|   1 | `STUDENT` | Submits       | `SUBMISSION` | 1\:M        |
|   2 | `ADMIN`   | Reviews       | `SUBMISSION` | 1\:M        |
|   3 | `BUS`     | Referenced by | `SUBMISSION` | 1\:M        |
|   4 | `ROUTE`   | Contains      | `ROUTE_STOP` | 1\:M        |
|   5 | `STOP`    | Included in   | `ROUTE_STOP` | 1\:M        |
|   6 | `ROUTE`   | Has           | `SCHEDULE`   | 1\:M        |
|   7 | `BUS`     | Assigned to   | `SCHEDULE`   | 1\:M        |

### 5.2 Detailed Relationship Explanation

1. **`STUDENT` — Submits — `SUBMISSION`**

   - One student can submit multiple suggestions or modification requests.
   - Each submission is associated with one student.
   - Cardinality: One-to-Many (1\:M).

2. **`ADMIN` — Reviews — `SUBMISSION`**

   - One administrator can review multiple student submissions.
   - A submission may remain pending until it is reviewed.
   - `admin_id` may therefore be `NULL` for pending submissions.
   - Cardinality: One-to-Many (1\:M).

3. **`BUS` — Referenced by — `SUBMISSION`**

   - One bus can be referenced by multiple modification requests.
   - A submission can reference zero or one existing bus.
   - `bus_id` may be `NULL` when the submission suggests adding a new bus.
   - Cardinality: One-to-Many (1\:M).

4. **`ROUTE` — Contains — `ROUTE_STOP`**

   - One route can contain multiple route-stop records.
   - Each route-stop record belongs to one route.
   - Cardinality: One-to-Many (1\:M).

5. **`STOP` — Included in — `ROUTE_STOP`**

   - One stop can be included in multiple routes.
   - Each route-stop record refers to one stop.
   - Cardinality: One-to-Many (1\:M).

6. **`ROUTE` — Has — `SCHEDULE`**

   - One route can have multiple schedules.
   - Each schedule belongs to one route.
   - Cardinality: One-to-Many (1\:M).

7. **`BUS` — Assigned to — `SCHEDULE`**

   - One bus can be assigned to multiple schedules.
   - Each schedule is associated with one bus.
   - Cardinality: One-to-Many (1\:M).

## 6. Understanding Cardinality Symbols

Cardinality specifies the number of records that can participate in a relationship.

| Symbol | Relationship | Meaning                                                  |
| ------ | ------------ | -------------------------------------------------------- |
| 1      | One          | A single record                                          |
| M      | Many         | Multiple records                                         |
| 1:1    | One-to-One   | One record is associated with one other record           |
| 1\:M   | One-to-Many  | One record can be associated with multiple records       |
| M\:N   | Many-to-Many | Multiple records can be associated with multiple records |

### 6.1 Example: Student and Submission

```text
STUDENT (1) ───────── (M) SUBMISSION
```

This means that one student can submit many requests, while each request belongs to one student.

## 7. Role of the `ROUTE_STOP` Entity

The `ROUTE_STOP` entity connects the `ROUTE` and `STOP` entities.

A single route may contain several stops, and a single stop may be part of multiple routes. Therefore, the relationship between `ROUTE` and `STOP` is conceptually Many-to-Many (M\:N).

The `ROUTE_STOP` entity converts this relationship into two One-to-Many (1\:M) relationships:

```text
ROUTE (1) ───── (M) ROUTE_STOP (M) ───── (1) STOP
```

This structure avoids storing multiple stop values in a single route record and makes route-stop associations easier to manage.

## 8. Database Design Overview

The initial ER diagram provides the basic structure for organizing college bus transportation data.

It identifies:

- The main entities required by the system.
- The attributes belonging to each entity.
- Primary keys for uniquely identifying records.
- Foreign keys for connecting related entities.
- Relationships and their cardinalities.
- The associative entity required to connect routes and stops.

The initial design can be further refined by introducing additional attributes and constraints when required by the system.

## 9. System Workflow

| Step | User    | Operation                                   |
| ---: | ------- | ------------------------------------------- |
|    1 | Student | Views available bus routes and stops        |
|    2 | Student | Searches for routes and departure timings   |
|    3 | Student | Suggests a new bus or requests an edit      |
|    4 | System  | Stores the submission                       |
|    5 | Admin   | Reviews student submissions                 |
|    6 | Admin   | Approves or rejects requests                |
|    7 | Admin   | Manages buses, routes, stops, and schedules |

### 9.1 Main Functionalities

- **Route Management:** View and manage college bus routes.
- **Stop Management:** Maintain information about bus stops.
- **Schedule Management:** Maintain bus departure schedules.
- **Bus Management:** Store and manage bus information.
- **Student Submissions:** Allow students to suggest new buses and request modifications.
- **Admin Review:** Allow administrators to approve or reject submissions.

## 10. ER Diagram Statistics

| Component                 | Total |
| ------------------------- | ----: |
| Entities                  |     8 |
| Attributes                |    23 |
| Relationships             |     7 |
| Primary Keys              |     8 |
| Foreign Key Attributes    |     7 |
| One-to-Many Relationships |     7 |

## 11. Database Design Notes

The following constraints and conditions should be considered when implementing the initial design as relational database tables:

- Each entity should have a primary key.
- Foreign keys should maintain referential integrity between related tables.
- `SUBMISSION.student_id` should be mandatory because every submission must belong to a student.
- `SUBMISSION.admin_id` can be nullable while a submission is pending.
- `SUBMISSION.bus_id` can be nullable when a submission suggests adding a new bus.
- `SCHEDULE.route_id` and `SCHEDULE.bus_id` should reference existing route and bus records.
- `ROUTE_STOP.route_id` and `ROUTE_STOP.stop_id` should reference existing route and stop records.

## 12. Conclusion

The initial ER diagram provides an organized database structure for the College Bus Route Management System.

It identifies the major entities, their attributes, primary keys, foreign keys, relationships, and cardinalities. It also uses the associative entity `ROUTE_STOP` to manage the many-to-many connection between routes and stops.

This initial database design serves as the foundation for further refinement and implementation using a Relational Database Management System (RDBMS).

---

\<p align="center">
&#x20; \<strong>Project:\</strong> College Bus Route Management System\<br>
&#x20; \<strong>Subject:\</strong> Database Management Systems (DBMS)\<br>
&#x20; \<strong>Documentation:\</strong> Initial Entity Relationship Diagram
\</p>
