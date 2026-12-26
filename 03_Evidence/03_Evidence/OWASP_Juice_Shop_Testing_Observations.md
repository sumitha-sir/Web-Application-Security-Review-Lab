# OWASP Juice Shop – Testing Observations

## 1. Project Information
- Project: Web Application Security Review Lab
- Application: OWASP Juice Shop
- Environment: Local Docker Lab
- URL: http://localhost:3000
- Testing Scope: Authorized Local Lab Only

## 2. Application Testing

### Test 1 – Product Search
- Action: Searched for Apple Juice.
- Observation: Pineapple product was displayed.
- Result: Search function responded.

### Test 2 – Product Details
- Action: Opened a product.
- Observation: Product details page opened successfully.
- Result: Product details were accessible.

## 3. Registration Testing

### Test 3 – Registration Form
- Fields observed: Email, Password, Repeat Password, Security Question and Answer.
- Observation: Security questions included family-related information, favorite book and favorite movie.

### Test 4 – Empty Form
- Observation: Register button remained disabled when required fields were empty.

### Test 5 – Invalid Email
- Test input: test
- Error message: email address not valid
- Result: Invalid email format was detected.

### Test 6 – Password Length
- Test input: 123
- Error message: Password must be 5-40 characters long.

### Test 7 – Password Matching
- Observation: Different password values displayed the message:
  Passwords do not match.
- Result: Matching password values removed the warning.

### Test 8 – Successful Registration
- Test account: labuser@example.com
- Success message: User registered successfully.
- Result: Registration completed successfully.

## 4. Login and Logout Testing

### Test 9 – Login
- Action: Logged in using the test account.
- Result: Login successful.

### Test 10 – Logout
- Action: Selected Logout.
- Observation: Login option appeared again.
- Result: Logout completed successfully.

## 5. Score Board

- Page: Score Board
- Category observed: Miscellaneous
- Challenge description: Find the carefully hidden 'Score Board' page.
- Type: Code Analysis

## 6. Testing Summary

The local OWASP Juice Shop application was accessible.
Basic product search, product details, registration,
login and logout functions were tested.

These observations are preliminary findings.
Further security assessment and validation are required.

## 7. Safety Statement

All testing was performed in an authorized local
OWASP Juice Shop lab environment.
No public or third-party websites were tested.
