# User Registration Test Plan

## 1. Introduction
This test plan covers the testing of the User Registration Form of the system.  
Goal: Ensure that the registration functionality works correctly, validates input, and handles errors properly.

## 2. Scope
- Functional testing of registration fields: Name, Email, Password, Age
- Validation of boundary and edge cases
- Negative and positive testing
- SQL/database validation
- API response validation

## 3. Objectives
- Verify that users can successfully register with valid input
- Ensure all validations (boundary, format, length) work as expected
- Identify and document any defects

## 4. Tools
- GitHub (documentation)
- Excel / Markdown (Test Cases)
- Postman (API testing)
- SQL queries (database validation)
- VS Code (optional)

## 5. Test Strategy
- Manual testing for functional, boundary, and negative scenarios
- SQL queries to validate data integrity
- Postman to test API endpoints
- Automation scripts (optional, later phase)

## 6. Risk
- Missed requirement may cause incomplete test coverage
- Incorrect data input may generate false positives/negatives

## 7. Timeline
- Week 1: Test design techniques (BVA, EP, Decision Table, State Transition)
- Week 2: Test Case creation & documentation
- Week 3: Bug reporting practice
- Week 4: SQL & API validation

## 8. Deliverables
- Test Cases document (`User_Registration_Test_Cases.md`)
- RTM (`User_Registration_RTM.md`)
- Bug Reports (`User_Registration_Bug_Reports.md`)
- SQL & API testing scripts (`API_Testing/User_Registration_API.md`)
