The Quality Assurance & Test team uses an assurance checklist to help us work consistently across digital services and follow our [quality assurance and test standards](https://github.com/DEFRA/software-development-standards).

If asked to complete a checklist, the test engineer should self-certify by giving a Red/Amber/Green status to each item in the checklist, with comments and links as needed.

## Project information

Provide the following information and web addresses back to the QA & Test team when self-certifying:

* Service or project name
* Self assured by (test engineer's name)
* Self assurance date
* Link to project level test strategy (sometimes referred to as a 'test plan' or 'test approach', this is the high level document relating to testing activities on a whole within a digital project)
* Folder for additional test documentation
* Link to Jira or Azure DevOps board
* Links to test repositories
* Links to any handover or how to documents

## Agile documentation

1. Services must have a clearly defined project level test strategy (a high level overview not related to other projects or single stories)
1. Project level test strategy is accessible by all members of core project team
1. Services must have review their project level test strategy every 6 months or commencing work on new major functionality
1. Services must complete a Test Completion Report before entering Beta Public
1. Service must complete a Test Completion Report when a major change is undertaken
1. Defect management and triage process must be in place and visible and should be determined by the project team
1. Test team and project team must have a clear line of sight to quality assurance risks
1. Project risk register visible to test team
1. Documentation states in scope & out of scope test activities
1. Documentation includes dependencies such as data, environment, change freeze
1. Documentation evidences test levels and responsibility for each level
1. Documentation defines activities and responsibility for each activity?
1. Documentation evidences non-functional requirements (NFRs)
1. Define accessibility criteria and justification if there any exceptions from Government Digital Service (GDS) guidance or legislation
1. Test plans and outcomes are visible to all team members
1. User stories and related documents (for example, for the User Interface) should be stored centrally and accessible from a story management tool (e.g. Jira, Azure DevOps).
1. There is a documented audit trail of regression testing on live releases (pipeline or document)
1. Test handover documents exist for each service including as a minimum readme.md for each repository that covers: installation, pre-requisites and running of tests

## Working practices

1. The tester attends and contributes to sprint ceremonies where appropriate 
1. Dev to test ratio is 2:1
1. Tests show traceability back to user stories / requirements and acceptance criteria (a suitable example would be tagging test names with story numbers)
1. Testers review acceptance criteria on any story before it is developed
1. The team has default acceptance criteria for each new story. For example: accessible, consistent with GOV.UK, works across targeted browsers (GDS guidance or internal), no visible performance issues. Document this in test approach or ways of working
1. Project level test strategy evidences work flow (for example, clear story board management rules, definition of ready for dev, ready for test, definition of done)
1. Project team has an agreed and documented story review process

## Coverage

1. Operational acceptance testing has been considered on a risk based basis
1. Security testing has been considered and it is clear who is taking responsibility for that process
1. Accessibility testing should be carried out throughout a project and all services must be able to provide auditable proof of accessibility testing for major releases
1. Smoke tests in place
1. Testing should evidence coverage of happy and sad paths

## Automation

1. 80% of functionality should be covered by automated tests
1. Suitable environments for test scripting and execution with appropriate access are in place
1. Testers should consider suitability of coverage by test levels (the test pyramid)
1. Functional tests executable from pipeline
1. Functional tests results visible in pipeline
1. Any API tests executable from pipeline
1. Any API test results visible in pipeline
1. Any integration tests executable from pipeline
1. Performance tests executable from pipeline (This is desirable but the whole process - can be labour intensive, for example collating results)
1. Test code should readable and maintainable
1. Test repository should be peer reviewed
1. All tests must be published in version controlled repositories

## Manual testing

1. Manual testing should be considered where automation testing is not feasible
1. Manual test cases should be documented alongside the user story - consider using a test management tool where appropriate
1. Test cases should clearly be marked as executed prior to release
1. Projects using Azure DevOps for story management should use Azure test case management

## Performance testing

1. Performance testing should be risk based (risks identified by discussion with developers and architects)
1. Performance Non Functional Requirements should be in place
1. Non functional testing strategy should based upon NFRs, use cases and environmental factors
1. load, stress, soak test to be considered and implemented where applicable (risk level, terms of service, environments)
1. A performance risk review should be considered where load testing is desirable but not possible due to commercial, environmental or terms of service
1. Consider page weight tests to ensure services work well over radio networks
1. Performance testing must be done in a like for like environment
1. Performance testing should consider proving expected scaling results
1. Performance testing should be managed with operations and development and monitor the impact of other infrastructure components (memory, hard drive, error logs)