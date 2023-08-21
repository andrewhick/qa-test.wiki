This page covers the following:

* How we do test automation in Defra
* An overview of test automation in general

## Test automation in Defra

On digital services, our default is to create all new test suites using [Webdriver.io](https://webdriver.io/), which is based on Node.JS.

There are some exceptions to this:

* Where a service is developed in another language
* Where a test suite already exists in another language or framework, and it would be a disproportionate burden to port it

For internal services, we use other tools such as HP UFT.

Contact the Quality Assurance leadership team if you feel you need to use an alternative framework.

### Frameworks

If you are creating a new test suite:

We have an in-house [Cucumber/webdriver.io template](https://github.com/DEFRA/defra-wdio-core) which contains the relevant packages to get you started on GOV.UK services.

If you are not using this:

* Use the language that the code is being developed in, so that developers can support testing.
* For Ruby on Rails tests, use [Quke](https://github.com/DEFRA/quke), which is an in-house framework based on Capybara.
* For Node.JS, use [Webdriver.io](https://webdriver.io/) for Node.JS tests.
* Keep step definitions and page objects separate, to increase maintainability.
* Never save passwords or user data to the test suite.

Other recommendations:

* Use Cucumber and Gherkin syntax. However, if it's possible to write the tests in a maintainable and intuitive way without it, this is not mandatory.
* Use feature files to call the step definitions.

### Maintainable tests

Whenever you write tests, make it as easy as possible to hand them over to a colleague in future:

* Use a README file to explain how to install the test pack any dependencies.
* Selectively use comments to make your tests easy to understand out of context.
* Make sure any other details on how to test are documented, so you can hand them over. For example, how to refresh data on the test environment, update environment variables or simulate emails.
* Use a linting tool (such as Rubocop) regularly to check code syntax.
* Ensure that the `main` or `master` branch is always shippable: all tests and linting pass.
* Get all complex changes reviewed under a pull request.
* Remove redundant code, comments and debugging statements.
* Developer advice is to use small, repeatable helper functions to help you reuse parts of your step definitions. [Example helper functions](https://github.com/DEFRA/waste-exemptions-acceptance-tests/blob/main/features/support/validation_helpers.rb)

## Automation setup

The frameworks we use rely on Selenium to trigger actions in a browser. The scope of this page currently covers browser automation,​ but other things can be automated using tools such as UFT.

Most frameworks use Cucumber, using feature files in plain English, which call step definitions to be carried out on page objects.

### Getting started

You will need the following, as a minimum, to get started:

* An off-network Mac or PC with the ability to access your test environment - you will most likely need access to our Virtual Private Network. Speak to a colleague on a similar project to find out how to access this.
* A [[Github]]​ account, and access to https://github.com/defra .
* Basic familiarity with the Shell (Terminal) or Command Line Interface. [List of Mac Terminal commands​](https://gist.github.com/poopsplat/7195274)
* A script editor, such as [Atom](https://atom.io/), Sublime Text, IntelliJ or Visual Studio.

### Next steps

* Do some basic [[GitHub]] training and set up your machine to use it.
* On a Mac, install Homebrew to make installation of each component much easier.
* Install any dependencies. These depend on the framework you're using - check the Readme in a similar repository to the one you're working from.
* Clone an existing repository and try and get the tests to run, using the instructions in the Readme file.
* Adapt the repository's structure and create your own.
* Get a colleague to review your tests as you make changes. You do this by creating pull requests in GitHub.
* Set up [Browserstack](https://www.browserstack.com/), if carrying out cross-browser testing.
 
### Cucumber test structure

If you are using Cucumber our repositories should all follow a similar structure:

#### Features

Features are the top-level statements that drive your tests.  These are written in plain English,​​ in Gherkin format (Given/When/Then).

There are frameworks, such as [Cypress](https://www.cypress.io/) and [Protractor](https://www.protractortest.org/), which can work without Cucumber and Gherkin, and don't need feature files. We have not yet adopted these in Defra but may look to trial them in future.

**Given** reflects the start state of the test, **When** reflects the thing the user does, and **Then** shows the end state.

Best practice is to only have one Given, When and Then per scenario, so you’re only testing one thing at a time.

Each Given/When/Then line finds the exact text within the Step Definitions, and runs that code.

Depending on the framework, it's usually possible to parameterise the steps. For example, the steps in `Given I sign in as an "admin_user"` can be reused for a different user type.

#### Step definitions

The step definition carries out the actions for each feature step. It carries them out on the unique page objects defined in separate files.

Step definitions also include assertions - for example, expecting that a header contains certain text:
  `expect(@my_app.welcome_page.heading).to have_text("Welcome, user@example.com")`

The text in each step definition's title must exactly match the step in the feature, unless you're using parameters.

#### Page objects

Page objects are specific items on each page that you need to refer back to, to make the tests more easily maintainable. Page object files normally contain the following:

* Objects: These are anything that can be viewed or interacted with on screen, for example, headings, links, buttons and form fields.  Example:
element(:search_button, "#searchButton")​
* Functions: These perform simple, repeatable tasks such as submitting information, so that the code doesn't need to be repeated across multiple step definitions.

You'll need to identify each object uniquely as “the only element, or elements, on screen, which contain given CSS (Cascading Style Sheet) code”. Inspect the page source or use a Chrome extension such as Selector Gadget to uniquely identify each element on page. For example, you could define an element called "heading" as the only element on screen containing the CSS “.heading-large”.
 
[Good practice for page objects](https://martinfowler.com/bliki/PageObject.html)
 
#### Config files

The config file (named something like .config.yml) contains automation config and environment URLs. It may also contain usernames and passwords, and test data. As such data must not be made public on Github, make sure that this file is included in your .gitignore list. If sharing it with a colleague then share it securely.

Alternatively, you can keep config files public and pass through passwords as environment variables instead.

### Cross-browser testing

Some test suites are built to run with Browserstack to run in multiple browsers.

How you do this depends on your framework:

* ​In Ruby, you add a "Rakefile" which ​you can instruct to run tests using separate config files in each browser, sequentially.
* In Node.JS, you set a single Browserstack config file containing the configuration for all browsers.  It can run these tests in parallel.

Be prepared for your test suite behaving differently in each browser.  Initially, you may face more issues with the test suite (false positives), than real defects with the service.  However, by updating your tests, you'll create more resilient code that works on multiple browsers.

## Test repositories

* [Customer](https://github.com/DEFRA/defra-customer-test) (Node.JS)
* [Data returns](https://github.com/DEFRA/data-returns-acceptance-tests) (Node.JS)
* [Flood map for planning](https://github.com/DEFRA/fmp-tests) (Node.JS)
* [Flood Information Service](https://github.com/DEFRA/flood-service-tests) (Node.JS)
* [Check Flood Risk](https://github.com/DEFRA/flood-service-tests-v2) (Node.JS)
* [Flood risk activity exemptions](https://github.com/DEFRA/flood-risk-acceptance-tests)​ (Ruby)
* [Long term flood risk](https://github.com/DEFRA/ltfri-tests)
* [Rod catch returns](https://github.com/DEFRA/rod-catch-returns-frontend-tests) (Node.JS)
* [Project application and funding service](https://github.com/DEFRA/pafs-acceptance-tests) (Ruby)
* [Waste carriers](https://github.com/DEFRA/waste-carriers-acceptance-tests)​ (Ruby)
* [Waste exemptions](https://github.com/DEFRA/waste-exemptions-acceptance-tests)​ (Ruby)
* [Waste permits acceptance](https://github.com/DEFRA/waste-permits-acceptance-tests) (Node.JS)
* [Waste permits integration](https://github.com/DEFRA/waste-permits-integration-tests) (Node.JS)
* [Water abstraction](https://github.com/DEFRA/water-abstraction-acceptance-tests)​ (Ruby)​

The Ruby-based tests use an in-house framework called [Quke](https://github.com/DEFRA/quke), which helps to manage dependencies so that testers can focus on the tests themselves.