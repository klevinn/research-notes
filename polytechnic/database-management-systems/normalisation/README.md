# 07 - Normalization

## Overview

This topic introduces normalization as a process for improving relational table design by reducing redundant data.

It focuses on functional dependencies, update anomalies and the process of normalizing tables into Third Normal Form (3NF).

## Key Areas

### 1. Purpose of Normalization

Normalization is used to validate and improve table structures.

Its objectives include reducing redundant data, improving data integrity and increasing flexibility in data storage.

### 2. Data Redundancy and Update Anomalies

The lecture explains how redundant data can cause:
- Insertion anomalies.
- Update anomalies.
- Deletion anomalies.

These problems arise when the same information is stored repeatedly or when unrelated facts are combined in a table.

Consider a table that stores `StudentID`, `StudentName`, `CourseCode`, and `CourseTitle`. If a student's name is repeated for every course they take, changing the name requires updating several rows. If course details are stored in a student's row, adding a course before any student enrols may be difficult. Separating student details and course details reduces these repeated facts and allows relationships to be represented by a join table.

### 3. Functional Dependencies

A functional dependency describes a relationship between attributes in a relation.

The topic introduces functional dependencies as a basis for identifying how attributes determine other attributes.

### 4. Normal Forms

The lecture covers the normalization process and the normal forms used to organise relational tables.

### 5. Third Normal Form

The material focuses on decomposing relations to achieve Third Normal Form (3NF).

The three main conditions discussed in this topic are:

1. The relation is in First Normal Form: each attribute contains one value for each row and the table has no repeating groups.
2. It is in Second Normal Form: it is in First Normal Form and every non-key attribute depends on the whole primary key, not only part of a composite key.
3. It is in Third Normal Form: it is in Second Normal Form and no non-key attribute depends on another non-key attribute.

For example, storing `CourseCode`, `LecturerName`, and `LecturerEmail` in a course-enrolment table mixes course facts with lecturer facts. A separate lecturer table can be referenced by lecturer identity. The resulting joins must be designed with the expected query patterns and performance requirements in mind; normalization is a design technique, not a requirement to remove every repeated value.

## Key Takeaway

Normalization helps produce a more consistent relational design by reducing redundancy and avoiding common data modification anomalies.