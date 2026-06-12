# Scenario
You are testing the login functionality of a web application. The login page contains:
- Username field
- Password field  
- Login button
- An error message displayed for invalid login attempts
- A "Remember Me" checkbox
- A "Forgot Password" link

# Task
Write 5-10 test cases for the login functionality, covering both positive and negative scenarios.

Use the following template for each test case:

## Test Case Template
- **Test Case ID:** A unique identifier for the test case
- **Title:** A brief description of the test case
- **Pre-conditions:** Any setup required before running the test
- **Test Steps:** Step-by-step instructions to execute the test
- **Expected Result:** The expected outcome for the test
- **Actual Result:** Leave this blank (to be filled during actual execution)
- **Priority:** Assign a priority (High/Medium/Low)
- **Remarks:** Any additional comments

# Solution
TODO: Your solution goes below
<!-- <Write your solution here> -->

<!-- 
### Test Case 1 

- **Test Case ID:** test-case-1
- **Title:** Verify that the login page is displayed correctly
- **Pre-conditions:** The user is on the login page
- **Test Steps:** 
  - 1. Open the login page
  - 2. Verify that the username field is displayed
  - 3. Verify that the password field is displayed
  - 4. Verify that the login button is displayed
  - 5. Verify that the "Remember Me" checkbox is displayed
  - 6. Verify that the "Forgot Password" link is displayed
- **Expected Result:** All elements are displayed correctly
- **Actual Result:** All elements are displayed as expected
- **Priority:** High
- **Remarks:** This is a critical test case that verifies the basic UI functionality of the login page
-->

## Test Case 1

* **Test Case ID:** TC_LOGIN_001
* **Title:** Verify successful login with valid credentials
* **Pre-conditions:** User account exists and is active
* **Test Steps:**
  1. Open the login page
  2. Enter a valid username
  3. Enter a valid password
  4. Click the Login button
* **Expected Result:** User is successfully logged in and redirected to the dashboard/home page
* **Actual Result:**
* **Priority:** High
* **Remarks:** Positive test case

---

## Test Case 2

* **Test Case ID:** TC_LOGIN_002
* **Title:** Verify login with invalid password
* **Pre-conditions:** User account exists
* **Test Steps:**
  1. Open the login page
  2. Enter a valid username
  3. Enter an invalid password
  4. Click the Login button 
* **Expected Result:** Error message is displayed and login is denied
* **Actual Result:**
* **Priority:** High
* **Remarks:** Negative test case

---

## Test Case 3

* **Test Case ID:** TC_LOGIN_003
* **Title:** Verify login with invalid username
* **Pre-conditions:** Login page is accessible
* **Test Steps:**
  1. Open the login page
  2. Enter an invalid username
  3. Enter a valid password
  4. Click the Login button
* **Expected Result:** Error message is displayed and login is denied
* **Actual Result:**
* **Priority:** High
* **Remarks:** Negative test case

---

## Test Case 4

* **Test Case ID:** TC_LOGIN_004
* **Title:** Verify login with empty username and password fields
* **Pre-conditions:** Login page is accessible
* **Test Steps:**
  1. Open the login page
  2. Leave Username empty
  3. Leave Password empty
  4. Click the Login button
* **Expected Result:** Validation message is displayed and login is not allowed
* **Actual Result:**
* **Priority:** High
* **Remarks:** Field validation test

---

## Test Case 5

* **Test Case ID:** TC_LOGIN_005
* **Title:** Verify login with empty password field
* **Pre-conditions:** Login page is accessible
* **Test Steps:**
  1. Open the login page
  2. Enter a valid username
  3. Leave Password empty
  4. Click the Login button
* **Expected Result:** Validation message is displayed for the password field
* **Actual Result:**
* **Priority:** High
* **Remarks:** Field validation test

---

## Test Case 6

* **Test Case ID:** TC_LOGIN_006
* **Title:** Verify Remember Me functionality
* **Pre-conditions:** Valid user account exists
* **Test Steps:**
  1. Open the login page
  2. Enter valid credentials
  3. Select the Remember Me checkbox
  4. Click Login
  5. Close and reopen the browser
* **Expected Result:** User remains logged in or username is remembered according to requirements
* **Actual Result:**
* **Priority:** Medium
* **Remarks:** Functional test

---

## Test Case 7

* **Test Case ID:** TC_LOGIN_007
* **Title:** Verify Forgot Password link functionality
* **Pre-conditions:** Login page is accessible
* **Test Steps:**
  1. Open the login page
  2. Click the Forgot Password link
* **Expected Result:** User is redirected to the password recovery page
* **Actual Result:**
* **Priority:** Medium
* **Remarks:** Navigation test

---

## Test Case 8

* **Test Case ID:** TC_LOGIN_008
* **Title:** Verify error message for invalid login attempts
* **Pre-conditions:** Login page is accessible
* **Test Steps:**
  1. Open the login page
  2. Enter invalid username and password
  3. Click the Login button
* **Expected Result:** Appropriate error message is displayed to the user
* **Actual Result:**
* **Priority:** High
* **Remarks:** Error handling test

## Test Case 9

* Test Case ID: TC_LOGIN_009
* Title: Verify login from a different browser
* Pre-conditions: User account exists and valid credentials are available
* **Test Steps**:
   1. Open Browser A and log in with valid credentials
   2. Open Browser B
   3. Navigate to the login page
   4. Log in using the same credentials
* **Expected Result:** User is able to log in successfully from the second browser according to the application's session management rules
* **Actual Result:** (Depends of the settings)
* **Priority: Medium**
* **Remarks:** Verifies multi-browser session behavior and session management


## Test Case ID: TC_LOGIN_010
* **Title:** Verify protection against SQL Injection in login fields
* **Pre-conditions:** Login page is accessible
* **Test Steps:**
   1. Open the login page
   2. Enter SQL injection payload in Username field (e.g. ' OR '1'='1)
   3. Enter any value in Password field (or similar payload)
   4. Click Login
* **Expected Result:** System should not log in the user and should safely handle input without exposing database errors or unauthorized access
* **Actual Result:** User is logged in successfully using SQL injection input, which indicates a security vulnerability; test failed.
**Priority:** High
**Remarks:** Security test to prevent unauthorized database access and injection attacks


## Test Case ID:** TC_LOGIN_011
**Title:** Verify protection against XSS (Cross-Site Scripting) in login fields
**Pre-conditions:** Login page is accessible
**Test Steps:**
1. Open the login page
2. Enter XSS payload in Username field (e.g. <script>alert('XSS')</script>)
3. Enter any value in Password field
4. Click Login
**Expected Result:**
System should not execute any script and should safely handle the input as plain text, showing an error or invalid login message
**Actual Result:**
User is logged in successfully or script is executed in the browser, indicating a security vulnerability; test failed
**Priority:** High
**Remarks:** Critical security test to prevent XSS attacks and protect users from malicious scripts