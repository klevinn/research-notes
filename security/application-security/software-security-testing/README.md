# Topic 05 - Software Security Testing

## Overview

Software security testing is the process of assessing and testing a system to discover security risks and vulnerabilities affecting the system and its data.

The lecture introduces security testing techniques and the use of testing tools during application development.

## Security Testing Techniques

The lecture and accompanying practical materials discuss three code-analysis approaches.

### Static Application Security Testing (SAST)

SAST analyses application source code or other program representations without executing the application.

It can help identify potentially insecure coding practices during development.

### Dynamic Application Security Testing (DAST)

DAST tests an application while it is running.

A DAST tool communicates with the application through its front end to identify potential vulnerabilities and architectural weaknesses.

OWASP ZAP is provided as an example of a DAST tool.

### Interactive Application Security Testing (IAST)

IAST is another application-security testing approach identified in the practical material.

The supplied practical introduces the distinction between these techniques but does not provide a full technical treatment of every IAST implementation.

## Manual and Automated Testing

The lecture references material covering the difference between manual and automated testing.

Both approaches can contribute to security testing, depending on the application and the testing objective.

## Tools Referenced

The lecture references demonstrations of:

- OWASP ZAP
- Codacy
- SonarQube

The materials associate Codacy and SonarQube with static code analysis demonstrations.

## Testing Throughout Development

Security testing should be incorporated into different phases of the software development life cycle.

The module project also requires teams to demonstrate the tools they use and the results of their scanning during the technical review.

## Key Takeaways

- Security testing helps identify application vulnerabilities.
- SAST examines code without running the application.
- DAST tests a running application through its exposed interfaces.
- OWASP ZAP is used as an example of a DAST tool.
- Security testing should be integrated into the software development process.

