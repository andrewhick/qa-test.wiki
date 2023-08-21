This page covers the following:

* An overview of api testing in general
* Tools available in DEFRA for API testing

## API testing in DEFRA

Currently DEFRA has 1 API test tool in the adopt section of the [tools radar](https://eaflood.atlassian.net/jira/software/projects/TR/boards/630) and a number of tools in other sections.

API stands for Application Programming Interface, which basically means one piece of code talking to another piece of code.

This could be a website talking to a database back end, it could be a mobile application talking to an authentication service, or it could be a service acting as a middle man helping to move data around. 

The way that an API works is through a contract.  A request is made, which includes an endpoint, headers and a body. When the service receives this request, it responds with its own set of headers, body, and also a status code.  API testing is essentially ensuring the contract is fulfilled in the expected manner, for example, if a receiving api expects to see auth credentials but the inbound request doesn't contain any, the response should be a specific authentication fail of x.

The automation test pyramid as mentioned in the DEFRA test strategy, highlights an expectation of more tests at unit level relative to the api layer, and more tests at the api level relative to the presentation layer GUI.  This aims to keep the time it takes to produce the tests low, and keep test execution time to an optimal level, both leading to efficient return on investment.

### Postman
[Postman](https://www.postman.com/) Postman is a collaboration platform for API development.  Tests are automated by creating test suites (collections) that can run again and again. Postman can be used to automate many types of tests including unit tests, functional tests, integration tests, end-to-end tests.  See Postman section on the [Tools Radar](https://eaflood.atlassian.net/browse/TR-33) for more information