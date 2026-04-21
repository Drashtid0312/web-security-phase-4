Phase 4 – Threat Modelling & Security Testing
Project Overview
This phase focuses on evaluating the security of the web application by identifying potential threats, performing vulnerability testing, and analyzing risks.
Part A: Threat Model
Critical Assets
User data (username, email, bio)
Authentication data (JWT tokens, session cookies)
Database (MongoDB storing user records)
Server and application code
Third-party authentication (Google OAuth)
STRIDE Threat Analysis
Spoofing: Unauthorized login attempts using stolen credentials
Tampering: Malicious input submitted through forms (e.g., XSS payloads)
Repudiation: Lack of logging for user activities
Information Disclosure: Exposure of user data or sensitive information
Denial of Service: Repeated login attempts (brute-force attack)
Elevation of Privilege: Attempt to access restricted routes like admin panel
Risk Assessment
Stored XSS: Impact High, Likelihood Medium, Risk Level Medium
SQL Injection: Impact Low, Likelihood Low, Risk Level Low
Brute-force attack: Impact Medium, Likelihood Low, Risk Level Low
Dependency vulnerability: Impact Low, Likelihood Medium, Risk Level Low
Part B: Security Testing
Manual Testing
XSS Test
Payload used: alert("XSS")
Result: User registered successfully
Observation: Payload was stored and displayed on dashboard but not executed
Risk: Medium
SQL Injection Test
Payload used: ' OR 1=1 --
Result: User registered successfully
Observation: Input treated as normal text, no abnormal behavior observed
Risk: Low
Brute-force Login Test
Test: Multiple failed login attempts
Result: After 5 attempts, system blocked further attempts for 15 minutes
Observation: Rate limiting is working correctly
Risk: Low
npm Audit
Result: 2 low severity vulnerabilities found
Cause: csurf dependency using vulnerable cookie package
Fix: Available using npm audit fix --force (may cause breaking changes)
Risk: Low
Vulnerabilities Identified
Stored XSS Risk
Area: Signup and Dashboard
Severity: Medium
Fix: Escape user input before displaying
Dependency Vulnerability
Area: csurf package
Severity: Low
Fix: Update dependency carefully
SQL Injection
Area: Forms
Severity: Low
Fix: Not applicable (safe implementation using MongoDB)
Brute-force Attack
Area: Login
Severity: Low
Fix: Already protected using rate limiting
Reflection
Manual testing helped identify how user inputs are handled in the application, especially for XSS and brute-force scenarios. The use of npm audit helped detect dependency-level vulnerabilities. Automated tools are useful for detecting known issues, while manual testing provides deeper understanding of real-world attack behavior.
Part C: Fixing Vulnerabilities
Vulnerabilities Fixed
Stored XSS Risk
Fix applied: The dashboard uses textContent to display user input instead of innerHTML, ensuring that any malicious scripts are not executed. In addition, the admin route was updated to use a custom escapeHtml() function to safely render user data.
Result: Script payloads such as <script>alert("XSS")</script> are displayed as plain text and do not execute.
CSRF Protection Improvement
Fix applied: CSRF protection middleware was added to sensitive routes including profile update (/api/profile/update), logout (/logout), and contact form submission. The frontend dashboard was updated to request a CSRF token from /csrf-token and include it in protected POST requests.
Result: Sensitive actions are now protected against unauthorized cross-site requests.
Retesting After Fixes
XSS payload tested again
Result: The payload is displayed as text and no JavaScript execution occurs
Profile update test
Result: Profile updates work only when a valid CSRF token is included
Logout test
Result: Logout works correctly with CSRF protection enabled
Reflection
Fixing vulnerabilities significantly improved the security of the application. Implementing safe output rendering prevented XSS attacks, while adding CSRF protection ensured that only legitimate requests are processed. This phase demonstrated the importance of both backend security measures and proper frontend handling of user input.
## Part D: Ethical and Legal Considerations
All security testing conducted in this project was performed on a locally hosted application in a controlled and authorized environment. No external systems or real user data were involved.

Ethical considerations include ensuring that testing does not harm users, systems, or data. The goal of testing was to identify vulnerabilities and improve application security, not to exploit them.

From a legal perspective, performing security testing without permission on real systems is prohibited. This project follows best practices by limiting testing to a personal development environment.

Responsible disclosure is important in real-world scenarios. If vulnerabilities are discovered in production systems, they should be reported to the appropriate stakeholders rather than exploited.
## Part E: Documentation and Reflection
This phase provided practical experience in identifying and mitigating common web security vulnerabilities such as XSS and CSRF.
Manual testing helped simulate real-world attack scenarios, while implementing fixes improved understanding of secure coding practices. The use of `textContent` ensured safe rendering of user input, and CSRF protection strengthened the application against unauthorized requests.
One challenge was integrating CSRF protection with existing frontend requests, which required updating the client-side code to include CSRF tokens.
Overall, this phase highlighted the importance of both backend security mechanisms and frontend validation. It reinforced the need for continuous testing and secure development practices when building web applications.