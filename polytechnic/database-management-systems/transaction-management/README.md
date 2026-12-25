# 15 - Transaction Management

## Overview

This topic introduces database transactions and the mechanisms used to maintain database consistency when multiple operations or users interact with a database.

It covers transaction properties, concurrency problems and database recovery.

## Key Areas

### 1. Database Transactions

A transaction is a logical unit of work that accesses or changes the contents of a database.

A transaction moves the database from one consistent state to another.

### 2. Transaction Outcomes

The lecture introduces two possible transaction outcomes:
- **Commit:** The transaction is successfully completed.
- **Rollback:** The transaction's changes are undone.

### 3. Transaction Properties

The topic covers the properties associated with reliable database transactions.

### 4. Concurrency Management

When multiple transactions execute at the same time, their operations may interfere with one another.

The lecture examines problems caused by concurrency and approaches used to prevent them.

### 5. Database Recovery

The material introduces database recovery processes used to restore the database following failures.

## Key Takeaway

Transaction management helps preserve database consistency and reliability when operations execute concurrently or when failures occur.