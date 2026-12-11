<h1 align="center">College Bus Route Management System</h1>

<p align="center">
  <strong>Database Management System (DBMS) Project</strong><br>
  Entity Relationship (ER) Diagram Documentation
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-College%20Bus%20Management-blue?style=for-the-badge" alt="College Bus Management Project">
  <img src="https://img.shields.io/badge/Database-ER%20Model-green?style=for-the-badge" alt="ER Model Database">
</p>

---

## 1. Introduction

The College Bus Route Management System is designed to simplify the management of college transportation facilities.

It helps students view available bus routes, stops, timings, and assigned buses. Students can also search for routes, suggest new buses, and request modifications to existing bus information.

The administrator manages transportation details and reviews student submissions by approving or rejecting requests.

This document explains the database structure through its entities, attributes, primary keys, foreign keys, relationships, and cardinalities.

---
## 01. Entity Relationship Diagrams
| Diagram | Description | Documentation |
|:---|:---|:---:|
| **Initial ER Diagram** | Original database structure with entities, attributes, and relationships. | [![GitHub](https://img.shields.io/badge/GitHub-View%20Documentation-181717?style=for-the-badge&logo=github&logoColor=white)](./Initial_ER_Diagram.md) |
| **3NF ER Diagram** | Normalized database structure designed to satisfy Third Normal Form (3NF). | [![GitHub](https://img.shields.io/badge/GitHub-View%20Documentation-181717?style=for-the-badge&logo=github&logoColor=white)](./ER_Diagram_3NF.md) |

---

## 2. ER Diagram Notation

The following symbols are used in the Entity Relationship Diagram:

| Symbol | Name | Represents |
|---|---|---|
| ▭ | Rectangle | Entity |
| ◇ | Diamond | Relationship between entities |
| ⬭ | Oval | Attribute of an entity |
| PK | Primary Key | Uniquely identifies each record |
| FK | Foreign Key | References another table's primary key |
| 1 | One | A single record |
| M | Many | Multiple records |
| 1:1 | One-to-One | One record is associated with one other record |
| 1:M | One-to-Many | One record can be associated with multiple records |
| M:N | Many-to-Many | Multiple records can be associated with multiple records |

---

<p align="center">
  <strong>Project:</strong> College Bus Route Management System<br>
  <strong>Subject:</strong> Database Management Systems (DBMS)<br>
  <strong>Documentation:</strong> Entity Relationship Diagram (ERD)
</p>
