# OWASP Juice Shop – Risk Inventory

## 1. Project Information

- Project: Web Application Security Review Lab
- Application: OWASP Juice Shop
- Environment: Local Docker Lab
- URL: http://localhost:3000
- Testing Scope: Authorized Local Lab Only

## 2. Asset Inventory

| No. | Asset | Description |
|---|---|---|
| 1 | User Account | Registered user account |
| 2 | Email Address | User login identification |
| 3 | Password | User authentication |
| 4 | Security Question | Account recovery information |
| 5 | Product Search | Product search functionality |
| 6 | User Session | Login and logout functionality |

## 3. Risk Inventory

### Risk 1 – Weak Password Policy

- Observation: Password length requirement is 5–40 characters.
- Risk: Short passwords may be easier to guess.
- Preliminary Severity: Medium
- Recommendation: Use a stronger minimum password length and appropriate password security controls.

### Risk 2 – Security Question Guessability

- Observation: Security questions include family-related details, favorite book and favorite movie.
- Risk: Answers based on personal information may be guessable.
- Preliminary Severity: Medium
- Recommendation: Use secure account recovery methods.

### Risk 3 – Unauthorized Account Access

- Asset: User Account
- Risk: Weak authentication controls may increase unauthorized access risk.
- Preliminary Severity: Not yet confirmed
- Recommendation: Perform further authorized authentication testing.

## 4. Existing Security Observations

| Security Check | Result |
|---|---|
| Email Validation | Working |
| Password Length Validation | Working |
| Password Matching | Working |
| Registration | Successful |
| Login | Successful |
| Logout | Successful |

## 5. Testing Limitations

- Only the local OWASP Juice Shop lab was tested.
- No third-party websites were tested.
- Further security testing is required.
- Risk severity ratings are preliminary.

## 6. Conclusion

The initial assessment identified potential risks
related to password policy and security questions.

Further testing and validation are required
before confirming security vulnerabilities.

## 7. Safety Statement

All testing was performed in an authorized
local learning environment.
