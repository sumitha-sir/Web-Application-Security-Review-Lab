# OWASP Juice Shop – Final Security Report

## 1. Project Information

- Project: Web Application Security Review Lab
- Organization: ABC Technologies (Simulated Organization)
- Application: OWASP Juice Shop
- Environment: Local Docker Lab
- URL: http://localhost:3000
- Assessment Type: Web Application Security Review

## 2. Project Objective

The objective of this project was to perform
an initial security review of the OWASP Juice Shop
application in an authorized local lab environment.

The assessment included basic application
functionality, registration, login and logout
observations.

## 3. Scope of Assessment

The following areas were reviewed:

- Application accessibility
- Product search functionality
- Product details page
- User registration
- Email validation
- Password length validation
- Password matching
- Login functionality
- Logout functionality
- Score Board page

## 4. Key Observations

### Application Functionality

- Juice Shop application opened successfully.
- Product search returned product results.
- Product details page opened successfully.

### Registration

- Registration form contained Email, Password,
  Repeat Password, Security Question and Answer fields.
- Invalid email input displayed a validation message.
- Password length validation was observed.
- Different passwords displayed a mismatch warning.
- Successful registration displayed:
  User registered successfully.

### Login and Logout

- Login using the test account was successful.
- Logout was successful.
- Login option appeared again after logout.

### Score Board

- Score Board page was accessible.
- Miscellaneous category and Code Analysis
  information were observed.

## 5. Potential Security Improvement Areas

### 5.1 Password Policy

Observation:
The application displayed a password length
requirement of 5–40 characters.

Recommendation:
Review password policy against current
security best practices.

### 5.2 Security Questions

Observation:
Questions included family-related information,
favorite books and favorite movies.

Recommendation:
Use secure account recovery methods and
avoid relying only on easily guessed answers.

## 6. Testing Results

| Test Area | Result |
|---|---|
| Application Access | Successful |
| Product Search | Successful |
| Product Details | Successful |
| Email Validation | Observed |
| Password Validation | Observed |
| Password Matching | Successful |
| Registration | Successful |
| Login | Successful |
| Logout | Successful |
| Score Board Access | Successful |

## 7. Remediation Status

Recommended improvements were documented.

Application changes and remediation validation
have not yet been performed.

Further security assessment is required
before confirming vulnerabilities.

## 8. Conclusion

The initial review of OWASP Juice Shop was
completed successfully in a local lab environment.

Basic application functionality and account
management features were observed.

Potential security improvement areas were
identified for further assessment.

This report represents an initial assessment
and does not claim that a complete security
audit has been performed.

## 9. Safety Statement

All testing was performed in an authorized
local OWASP Juice Shop learning environment.

No public websites or third-party systems
were tested.
