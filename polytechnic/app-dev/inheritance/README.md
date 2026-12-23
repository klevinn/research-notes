# Week 5 – Inheritance and Customer Management

## 1. Inheritance

Inheritance allows a class to reuse and extend the attributes and methods of another class.

The lesson introduces inheritance as part of the object-oriented programming activities.

## 2. Polymorphism

Polymorphism allows different objects to provide different implementations of a shared interface or behaviour.

The lesson includes a separate activity on polymorphism, although the available document does not provide a detailed explanation of its examples.

## 3. Creating a Customer Class

The lesson introduces a new Python file:

`Customer.py`

The Customer class inherits from the User class.

It introduces the following private attributes:

- `__email`
- `__date_joined`
- `__address`

The Customer initializer accepts the attributes required by the User class as well as the additional Customer attributes.

The lesson specifically demonstrates using `super()` to initialise the inherited User attributes.

## 4. Customer Identifiers

The Customer class uses a class attribute named `count_id` to generate customer identifiers.

The counter is incremented when a new Customer object is created.

The generated value is assigned to the Customer ID.

## 5. Customer Forms

The lesson extends `Forms.py` with a `CreateCustomerForm` class.

It introduces the `email_validator` dependency:

```bash
pip install email_validator
```

This supports email validation in the customer creation form.

## 6. Customer Creation Workflow

The application is extended with:

- `createCustomer.html`
- A `/createCustomer` Flask route
- A Create Customer form
- Customer object creation
- Persistent storage using `shelve`

The navigation bar is updated with a Manage Customers dropdown.

## Key Takeaways

Week 5 applies inheritance by extending the User class into a Customer class. It also demonstrates form validation and persistent customer records.