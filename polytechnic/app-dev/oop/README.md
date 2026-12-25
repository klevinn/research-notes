# Week 3 - Object-Oriented Programming

## 1. Introduction to Objects

The lesson introduces objects and discusses how they can represent entities within an application.

Objects combine data and behaviour into a single structure.

## 2. Project Planning

The lesson includes an activity discussing the group's project idea and identifying the objects required by the application.

This connects object-oriented programming to application design.

## 3. Creating a User Class

The practical activity creates a Python file named:

`User.py`

A `User` class is introduced with the following private attributes:

- `__user_id`
- `__first_name`
- `__last_name`
- `__gender`
- `__membership`
- `__remarks`

The initializer accepts all attributes except `__user_id`.

## 4. Class Attributes and Object Identifiers

The lesson introduces a class attribute named `count_id`.

It acts as a counter used to generate user identifiers.

When a new User object is created:

1. The class counter is incremented.
2. The counter value is assigned to the new object's user ID.

## 5. Accessors and Mutators

The lesson requires accessor and mutator methods for the private attributes.

### Accessors

Accessor methods retrieve the values of an object's attributes.

### Mutators

Mutator methods modify the values of an object's attributes.

These methods provide controlled access to private data.

## Key Takeaways

Week 3 introduces object-oriented programming through a User class. The activity demonstrates private attributes, initialisation, class attributes, generated identifiers, accessors, and mutators.