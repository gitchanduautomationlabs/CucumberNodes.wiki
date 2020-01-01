Feature File is high level description of the test scenario in simple language. it is know as Gherkin language 

Note: In feature we are maintaing all test scenario's / test cases which are going to automate the web pages 

In Feature file their are multiple components.

1)Feature
2)Scenario
3)Scenario Outline
4)Background
5)Gherkin Keywords (Given , When , Then , And  & But )
6)Examples

Feature : It would be tell the description of the current test script has to be executed 
Scenario: it tells that which scenario to be perfomed means (Steps and expected outcome)
Given:    It specifies the context of the test to be executed.and can use data tables and parameterized also.
When:     It specifies the Action to be performed.
Then:     Expected outcome of the Test

Ex: 

Feature:Login Scenario for Y application
Scenario:Visit Y Application and test the login functionality
Given:go to / visit to application
When:click and login button
Then:validate the details and should see home page






