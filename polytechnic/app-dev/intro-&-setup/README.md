# Week 1 - Project Introduction and Flask Setup

## 1. Introduction to Software Projects

A software project covers the complete process of developing a software product.

The lesson describes the process as involving:

- Requirement gathering
- Software development
- Testing
- Maintenance
- Execution methodologies
- A defined project timeline
- Intended product objectives

A software project can contain several features or use cases.

## 2. Example Flask Application

The lesson demonstrates a Flask application with several business functions:

| Feature | Example Functions |
|---|---|
| Account Management | Create accounts, login, view accounts, view statistics |
| Inventory Management | Add and view suppliers, view inventory |
| Products | Add products and view products |
| Rewards | Add rewards, redeem rewards, view redemption history |
| Sales | Shopfront, shopping cart, checkout, sales summaries |

This example demonstrates how a single web application can be divided into different functional areas.

## 3. Project Guidebook

The lesson introduces the project guidebook and team formation.

The recorded requirement specifies a minimum of four members per team.

The guidebook is referenced for project planning and requirements.

## 4. Development Environment

The lesson uses the following tools and versions:

| Tool | Version |
|---|---|
| Python | 3.8.5 |
| PyCharm Edu | 2020.2.1 |
| Flask | 2.0.2 |

These versions reflect the original teaching environment.

## 5. Flask Application Setup

The lesson introduces creating a Python Flask web application.

The initial setup involves:

1. Preparing the development environment.
2. Installing Flask.
3. Creating the application structure.
4. Creating HTML templates.
5. Configuring the Flask application.

## 6. HTML Base Template

A base template provides a common structure for multiple pages.

Rather than repeating the same HTML structure across every page, individual templates can inherit from a shared base template.

This improves consistency and reduces duplicated markup.

## 7. Jinja2 Template Engine

Jinja2 is used by Flask to generate dynamic HTML.

The lesson introduces server-side template tags, including:

- Template inheritance
- Blocks
- Variables
- Template expressions

Jinja2 allows Flask routes to pass information into HTML templates.

## Key Takeaways

Week 1 establishes the project development environment and introduces Flask, HTML templates, and Jinja2. It also demonstrates how a web application can be organised into separate business functions.