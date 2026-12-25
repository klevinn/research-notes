# Week 4 - Forms and Data Persistence

## 1. Creating User Records

The lesson extends the Flask application with a Create User function.

It introduces WTForms to handle form definitions and validation.

## 2. WTForms

WTForms is installed as a project dependency:

```bash
pip install wtforms
```

The lesson introduces a Python file named:

`Forms.py`

A `CreateUserForm` class is created to define the fields and validation rules for user creation.

## 3. Form Helper

A reusable template helper is created:

`templates/includes/_formHelper.html`

The helper defines a Jinja2 macro called `render_field()`.

Its purpose is to render form fields consistently, including:

- Field labels
- Input fields
- Validation error messages

## 4. Create User Template

A new template is created:

`createUser.html`

The template renders the form and allows users to submit their information.

The Flask route for `/createUser` handles the page and its form submission.

## 5. Form Validation

The lesson demonstrates testing the form by leaving required fields empty.

If validation fails, the user is prevented from proceeding until the errors are corrected.

The Remarks field is identified as optional in the lesson.

## 6. Data Persistence Using shelve

The lesson introduces Python's `shelve` module to store data between application requests and restarts.

The User object is stored in a persistent database using a dictionary structure.

The source activity uses a key named `Users` to organise stored user records.

## 7. Persistence Workflow

The process is:

1. Receive the submitted form.
2. Validate the form.
3. Create a User object.
4. Open the shelve database.
5. Store the object in the relevant dictionary.
6. Commit and close the database.

The lesson demonstrates checking the generated user ID and the successful storage message.

## Key Takeaways

Week 4 introduces WTForms, server-side validation, reusable form helpers, and persistent storage using `shelve`.