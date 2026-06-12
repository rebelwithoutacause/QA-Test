# General QA Questions
**Question 1:** What are the key responsibilities of a QA Engineer in the software development lifecycle?
**Answer 1:** A QA Engineer is responsible for ensuring software quality throughout the development lifecycle. This includes reviewing requirements, creating test plans and test cases, executing manual and automated tests, reporting and tracking defects, performing regression testing, verifying bug fixes, collaborating with developers and stakeholders, and ensuring that the final product meets business and user requirement

**Question 2:** What do you think is more important for QA: finding bugs or preventing bugs? Why?
**Answer 2:** Both things are important cuz if we tast properly we can prevent (in this case critical bugs) and save money to the company

**Question 3:** You find a critical bug on the day of a release. What steps would you take?
**Answer 3:** I will tell to the manager immediately to wait till the bug is fixed.

**Question 4:** What would you do if you found a requirement that was unclear or incomplete during testing?
**Answer 4:** I will ask for clarification

**Question 5:** How would you manage testing if the development team delivers a feature at the last minute?
**Answer 5:** I would prioritize testing based on risk and business impact. First, I would verify the core functionality and critical user flows, then perform targeted regression testing on related areas. If time is limited, I would communicate any testing limitations and associated risks to stakeholders.

**Question 6:** What is exploratory testing, and when is it most useful?
**Answer 6:** Exploratory testing is an approach where testing, learning, and test design occur simultaneously without relying solely on predefined test cases. It is most useful when testing new features, investigating complex functionality, validating user experience, or when requirements are incomplete or changing rapidly.

**Question 7:** What is regression testing, and how do you decide what areas to cover during regression testing?
**Answer 7:** The regression testing is specific type of testing when we test if the new implemented functionality breaks currently working functionality, all dependencies and potencial risks.

**Question 8:** What is a test case, and what details should a good test case include?
**Answer 8:** A test case is a documented set of actions used to verify specific functionality. A good test case should include:
Test Case ID, Title/Description, Preconditions, Test Data, Test Steps, Expected Result ,Actual Result, Status (Pass/Fail)
Priority or Severity if applicable

**Question 9:** Have you ever worked with tools for managing test documentation? Which ones, and how did you use them?
**Answer 9:** Yes. I have worked with Jira and ClickUp for defect tracking and task management. I also use Excel/Google Sheets for organizing test cases, test scenarios, and test execution results. For project planning and workflow management, I have experience with Trello. I document test cases, track defects, monitor testing progress, and communicate testing results using these tools.

**Question 10:** What should be included in a QA test report?
**Answer 10:** A QA test report should summarize the testing scope, executed test cases, test results, identified defects, risks, and the overall quality status of the software.

**Question 11:** How do you handle situations where a developer disagrees with a defect you've reported?
**Answer 11:** I remain professional and focus on evidence. I provide clear reproduction steps, screenshots, logs, requirements, and business impact. If there is still disagreement, I involve the Product Owner or relevant stakeholder to clarify expected behavior and reach a decision based on requirements.

**Question 12:** How do you ensure that stakeholders understand the risk of releasing software with open defects?
**Answer 12:** I clearly communicate defect severity, business impact, affected functionality, and potential consequences for users. I provide testing metrics and explain the risks associated with unresolved defects so stakeholders can make informed release decisions.

**Question 13:** How do you decide the severity and priority of a defect?
**Answer 13:** Severity is based on the technical impact of the defect on the system, while priority is based on how urgently it needs to be fixed from a business perspective. A critical system crash would have high severity, while a minor UI issue might have low severity. Priority depends on factors such as release timelines, business impact, and user visibility.

**Question 14:** You are tasked with providing a report of testing progress for a release. What would your report include?
**Answer 14:** My report would include: Current testing status, number of planned and executed test cases, Pass/fail rates, open defects by severity, defect trends, risks and blockers, regression testing status, overall release readiness assessment

# API Testing Questions

**Question 15:** What is the difference between REST APIs and SOAP APIs?
**Answer 15:** REST APIs are lightweight and commonly use JSON, while SOAP APIs use XML and follow stricter communication standards.

**Question 16:** What is the significance of HTTP methods like GET, POST, PUT, and DELETE in REST APIs?
**Answer 16:** GET – Retrieves data, POST – Creates new resources, PUT – Updates existing resources, DELETE – Removes resources.

**Question 17:** What tools have you used for API testing (e.g., Postman, Swagger, JMeter)? Which one do you prefer, and why?
**Answer 17:** I have used JMeter for API testing, and I prefer it because it allows me to test API functionality, measure performance, and simulate multiple users through an easy-to-use interface.

**Question 18:** What's your experience with manual testing?
**Answer 18:** I have experience performing functional testing, UI/UX testing, regression testing, exploratory testing, and cross-browser testing. I create test cases and test scenarios, execute tests on web applications, report defects in Jira, verify bug fixes, and document testing results. I also test functionality across different devices and screen sizes.

**Question 19:** How do you test the integration of an SDK with an application?
**Answer 19:** I would review the SDK documentation, verify correct installation and configuration, test all supported functionality, validate data exchange between the SDK and the application, check error handling, monitor logs, test edge cases, and verify compatibility across supported platforms and environments.

**Question 20:** Imagine you receive a 401 Unauthorized response during testing. What steps would you take to troubleshoot?
**Answer 20:** Btw this is one of most important tests. If the app requires authentication - my first test is this: I check if the user can log in the app without auth. I will read documentation clearly to see what type of token is required.

**Question 21:** What are status codes (e.g., 200, 400, 500) in an API response?
**Answer 21:** 200 - OK, 400 - Bad request/Invalid request, 500 - Server error

# Technical Experience

**Question 22:** What is your experience in mobile / web app testing?
**Answer 22:** My primary experience is in web application testing. I perform functional, UI/UX, regression, and exploratory testing across different browsers and devices. I verify responsiveness, navigation, forms, validation, and user workflows. I also have experience testing applications on different screen sizes and mobile devices to ensure consistent behavior and usability.

**Question 23:** Which programming languages have you worked with?
**Answer 23:** C# and JS