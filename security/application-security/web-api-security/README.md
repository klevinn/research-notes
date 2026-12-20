# Topic 04b – Web API Security 2

## Overview

This lecture introduces the OWASP API Security Top 10 2019 and discusses security risks specific to APIs.

APIs expose application functionality and data through defined interfaces. Their security therefore depends on appropriate authentication, authorisation, input handling and monitoring.

## OWASP API Security Top 10 – 2019

| Category | Vulnerability |
|---|---|
| API1 | Broken Object Level Authorization |
| API2 | Broken User Authentication |
| API3 | Excessive Data Exposure |
| API4 | Lack of Resources & Rate Limiting |
| API5 | Broken Function Level Authorization |
| API6 | Mass Assignment |
| API7 | Security Misconfiguration |
| API8 | Injection |
| API9 | Improper Assets Management |
| API10 | Insufficient Logging & Monitoring |

## API1 – Broken Object Level Authorization

This vulnerability occurs when an attacker can access another user's resource by manipulating an identifier in an API request.

The lecture relates this to insecure direct object reference (IDOR).

### Prevention

- Implement authorisation checks based on user policies and hierarchy.
- Do not rely solely on IDs supplied by the client.
- Check authorisation whenever a client requests access to database resources.
- Use random, non-guessable identifiers such as UUIDs as an additional protective measure.

Non-guessable IDs do not replace proper authorisation checks.

## API2 – Broken User Authentication

Broken user authentication occurs when API authentication is implemented poorly, allowing attackers to assume another user's identity.

### Prevention

The lecture recommends:

- Checking all authentication paths across APIs.
- Protecting password-reset APIs and one-time authentication links.
- Using standard authentication approaches.
- Applying secure token generation and password storage.
- Using multi-factor authentication.
- Using short-lived access tokens.
- Applying rate limits to authentication.
- Implementing account lockout policies and weak-password checks.

## API3 – Excessive Data Exposure

This occurs when an API exposes more data than the client legitimately needs and relies on the client to filter the response.

The lecture highlights that an attacker may interact directly with the API and obtain the exposed data.

### Prevention Principle

Do not rely on the client to filter sensitive information. The API should return only the data the client is authorised to receive.

## Key Takeaways

- API security requires object-level and function-level authorisation.
- Authentication mechanisms must protect every route through which a user can authenticate.
- APIs should minimise the data they expose.
- Client-side controls cannot replace server-side security enforcement.

