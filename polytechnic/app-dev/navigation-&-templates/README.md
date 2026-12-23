# Week 2 – Navigation and Templates

## 1. Project Guidebook

The lesson continues with the project guidebook, specifically referencing:

- Introduction
- Project Scenario
- Project Assessment

The source document does not reproduce the full guidebook requirements.

## 2. Creating a Navigation Bar

The lesson introduces creating a reusable navigation bar for the Flask application.

The navigation bar is placed in a separate template:

`templates/includes/_navbar.html`

This allows it to be reused across multiple pages.

## 3. Bootstrap Navigation

The source instructions use Bootstrap navigation components.

The navigation bar includes links to application pages and dropdown menus.

The lesson demonstrates adding suitable links for the application, including the home page and Contact Us page.

## 4. Including the Navigation Bar

The navigation template is included inside the application's base template using Jinja2:

```jinja2
{% include 'includes/_navbar.html' %}
```

This allows the navigation bar to appear consistently across pages that extend the base template.

## 5. Creating a Contact Us Page

The lesson introduces a new HTML template:

`contactUs.html`

The page uses Bootstrap tabs to organise contact information.

The lesson also demonstrates adding a Flask route for `/contactUs`.

The navigation bar is then updated to link to this route.

## 6. Flask Routes and Templates

The overall process connects three components:

1. A navigation link provides access to a URL.
2. A Flask route handles the URL.
3. The route renders the appropriate HTML template.

This establishes the relationship between the front end and the Flask application.

## Key Takeaways

Week 2 focuses on reusable templates, Bootstrap navigation, Jinja2 includes, and connecting HTML pages to Flask routes.