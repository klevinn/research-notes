# Web Security

## HTTP and web forms

HTTP is a stateless request-response protocol. A GET request is commonly used to retrieve a resource, while POST is commonly used to submit data for processing. The method alone does not guarantee that an operation is safe or secure; the server must enforce appropriate authorisation and validation.

HTML forms collect user input and submit it to a server. All client-provided input should be treated as untrusted.

## Cookies and sessions

Because HTTP is stateless, web applications commonly use session identifiers to associate requests with a user's authenticated session.

Cookie security attributes include:
- **Secure:** sends the cookie only over secure transport.
- **HttpOnly:** prevents ordinary JavaScript access to the cookie.
- **SameSite:** controls whether cookies are sent with cross-site requests.
- **Domain and Path:** constrain the requests to which a cookie is sent.

Session identifiers should be unpredictable, protected in transit, rotated appropriately, and invalidated when a session ends or authentication state changes.

## Same-Origin Policy

The Same-Origin Policy (SOP) is a browser security mechanism that restricts how scripts from one origin can access resources from another origin. An origin is defined by scheme, host, and port.

SOP does not prevent every cross-origin request. It primarily controls access to cross-origin responses and resources, subject to browser rules and mechanisms such as CORS.

SameSite cookie behaviour and the Same-Origin Policy are related but distinct concepts.

## Cross-Site Request Forgery (CSRF)

CSRF tricks a browser that is already authenticated to send an unwanted request to a site. The browser may automatically attach session cookies to the request.

Defences include:
- Anti-CSRF tokens bound to the user's session.
- Appropriate SameSite cookie settings.
- Checking request origin information as an additional defence.
- Avoiding state-changing operations through GET requests.

## Cross-Site Scripting (XSS)

XSS occurs when untrusted content is treated as executable script in a user's browser. The injected script executes in the context of the vulnerable site.

Defences include context-aware output encoding, safe templating, careful sanitisation of intentionally permitted HTML, and Content Security Policy as defence in depth. HttpOnly cookies can reduce cookie theft but do not stop injected scripts from acting as the user.

## SQL injection

SQL injection occurs when untrusted input is interpreted as part of a SQL command. The main defence is to use parameterised queries or prepared statements so that query structure and data are handled separately.

Input validation is useful, but it is not a substitute for parameterisation.
