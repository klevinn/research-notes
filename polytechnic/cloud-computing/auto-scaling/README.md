# 07 - Auto Scaling

**Original material:** `07_81005_AutoScaling.pdf`

## Overview

Auto Scaling is a management service that automatically adjusts computing resources according to demand. The lecture focuses on scaling ECS instances and managing scaling activities.

## Key Areas

### 1. Introduction to Auto Scaling

The slides introduce business scenarios in which computing demand changes over time, such as video streaming and gaming.

Auto Scaling helps adjust resources to match demand.

### 2. Auto Scaling Concepts

The lecture introduces the main concepts:

- Scaling groups.
- Scaling configurations.
- Scaling rules.
- Scaling activities.

It also explains how these components relate to one another.

### 3. Scaling Groups

A scaling group manages the ECS instances involved in an Auto Scaling configuration.

The slides cover creating, querying, modifying, enabling, disabling and deleting scaling groups.

They also introduce event notifications and lifecycle hooks.

### 4. Scaling Configurations

Scaling configurations define the configuration of ECS instances that may be added to a scaling group.

The lecture discusses querying, creating and deleting scaling configurations.

### 5. Scaling Rules

Scaling rules define the actions to perform when adjusting the number of ECS instances.

The slides cover creating, modifying, querying and deleting scaling rules.

### 6. Triggering Scaling Events

The lecture introduces two approaches:

- Executing scaling rules manually.
- Creating scheduled and event-triggered tasks.

It also discusses adding and removing ECS instances through scaling activities.

### 7. Billing and Considerations

The slides explain that Auto Scaling itself is presented as a free service in the course material, while the ECS instances created or managed through it incur charges.

They also discuss constraints and considerations when executing scaling activities.