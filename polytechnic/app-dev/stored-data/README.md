# Week 7 Lesson 1 - Retrieving Stored Data

## 1. Retrieving User Records

The lesson introduces retrieving stored objects from the shelve database.

The Flask application adds a route for:

`/retrieveUsers`

The route retrieves the stored `users_dict` object using the `Users` key.

## 2. Preparing Data for the Template

The application retrieves the User objects from the dictionary and places them into a list named `users_list`.

The route also calculates the number of stored users.

These values are passed to the HTML template for display.

## 3. Retrieve Users Template

A new template is created:

`retrieveUsers.html`

The template uses Jinja2 to display the stored records.

The lesson introduces:

- Conditional statements using `if`, `elif`, and `else`
- Iteration using `for` loops
- Displaying the total number of users
- Rendering user details inside an HTML table

## 4. Navigation

The navigation bar is updated so that users can access the Retrieve Users page.

## 5. Redirecting After User Creation

The lesson modifies the Create User function to redirect users to `/retrieveUsers` after a successful submission.

This makes it possible to confirm that the newly created record appears in the retrieved list.

## 6. Retrieving Customer Records

The lesson extends the same process to Customer objects.

A new route and template are introduced:

- `/retrieveCustomers`
- `retrieveCustomers.html`

The Customer records are retrieved and displayed using a similar approach.

## Key Takeaways

Week 7 Lesson 1 demonstrates how to retrieve persistent objects from shelve, pass them to templates, and display collections of records using Jinja2.

## Week 7 Lesson 2 - Updating Stored Data

## 1. Updating User Records

The lesson introduces an Update User function.

A new template is created:

`updateUser.html`

It uses the existing Create User form as a starting point, with modifications for updating an existing record.

## 2. Flask Route

The application adds a route for:

`/updateUser`

The route receives a user ID through the URL.

The user ID identifies the record that should be updated.

## 3. Form Handling

The lesson creates an `update_user_form` object using the existing `CreateUserForm` class.

The route handles two situations:

- Initial page request: retrieves the existing record and populates the form.
- Validated submission: updates the stored User object using the submitted values.

## 4. Updating From the Retrieve Users Page

The Retrieve Users template is modified to include an Update link for each user.

The link passes the corresponding user ID to the Update User route.

## 5. Testing the Update Function

The lesson demonstrates changing a user's membership and remarks.

The updated information is then checked on the Retrieve Users page.

## 6. Updating Customer Records

The same approach is applied to Customer records.

The application adds an Update Customer function and the corresponding template and route.

## Key Takeaways

Week 7 Lesson 2 demonstrates how to retrieve an existing record, populate a form, validate updated information, and save the changes back into persistent storage.

## Week 8 - Deleting Stored Data

## 1. Deleting User Records

The lesson introduces a Delete User function.

The Retrieve Users page is modified so that each record has a Delete action.

The form action passes the corresponding user ID to the delete route.

The Flask application adds a route for:

`/deleteUser`

## 2. Confirmation Dialog

The lesson first demonstrates using JavaScript's built-in confirmation dialog.

The confirmation message includes the name of the user being deleted.

This gives the user an opportunity to cancel the action before deletion proceeds.

## 3. Bootstrap Modal Dialog

The lesson then introduces a custom Bootstrap modal dialog.

The modal provides a more integrated confirmation interface than the browser's default confirmation dialog.

The Delete action is placed inside the modal.

## 4. Customer Deletion

The same deletion process is applied to Customer records.

The application is extended with the corresponding Delete Customer function.

## 5. CRUD Operations

The activities across Weeks 4, 5, 7, and 8 collectively demonstrate the core CRUD operations:

| Operation | Function |
|---|---|
| Create | Add new User or Customer records |
| Read | Retrieve and display stored records |
| Update | Modify existing records |
| Delete | Remove stored records |

## Key Takeaways

Week 8 completes the basic CRUD workflow by introducing record deletion, confirmation dialogs, and the corresponding Customer functionality.