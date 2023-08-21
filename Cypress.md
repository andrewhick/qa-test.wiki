This page covers using Cypress for automated testing, along with Axe to test for accessibility. Cypress is currently undergoing trials in Defra.

The [Cypress website](https://www.cypress.io/) has the latest detailed documentation.

Cypress is an end-to-end test tool based on JavaScript, which works by injecting test code directly into the browser. By default, it does not require separate feature, step definition and page object files, although it can be used with Cucumber.

* **Advantages:** easy to set up, simple structure, no need to worry about dependency management, tests are less flaky
* **Disadvantages:** minimal support across multiple browsers, domains, tabs; hard to talk to backend

## Training

We recommend the following Pluralsight course:

* [Cypress: end-to-end Javascript testing](https://app.pluralsight.com/library/courses/cypress-end-to-end-javascript-testing/table-of-contents) by Adhithi Ravichandran

This course makes heavy use of a test repository where you will need to update the app you are testing, by adding attributes such as `[data-cy=username]` to page elements. In real life you may not have the power to do this. The course also covers identifying elements by HTML identifiers too. [Mind map from the course](https://www.andrewhick.com/maps/#cypress)

Cypress have also published a [list of suggested courses](https://docs.cypress.io/examples/media/courses-media.html) (including this one).

## Setup

This setup guide assumes that you already have a basic knowledge of:

* Terminal / command prompt
* GitHub
* Node Package Manager (npm)

## Run an existing test suite

Running an existing Cypress test suite usually involves the following steps:

1. Clone the GitHub repository to your local machine and navigate to the folder in terminal
2. `npm install`
3. `npx cypress open` to open the Cypress test window
4. `npx cypress run` to run from command line instead

### Example test suites

* [Cypress example repositories](https://github.com/cypress-io) including [cypress-realworld-app](https://github.com/cypress-io/cypress-realworld-app)
* [andrewhick-test](https://github.com/andrewhick/andrewhick-test) - a simple navigation and accessibility test done in my spare time
* [sroc-acceptance-tests](https://github.com/DEFRA/sroc-acceptance-tests) - a proof of concept on Strategic Review of Charging, using Cypress with Cucumber

If anyone knows any current, real-life examples in Defra or elsewhere then please add them here.

## Set up a new Cypress project

This guide covers how to set up a new project from scratch, including:
* setting up a Git repository
* installing and running Cypress
* adding Axe to test for accessibility 

### Set up Git

Skip this section if you are not interested in publishing your repository to GitHub.

[Karl Broman's tutorial](https://kbroman.org/github_tutorial/pages/init.html)

1. Set up a new folder on your machine and navigate to it. The folder name will become your GitHub repository's name, so choose wisely.
2. Add a README.md file
3. `git init`
4. `git checkout -b main`
5. `git add .`
6. `git commit am "First commit"`
7. `git remote add origin https://github.com/andrewhick/waste-exemptions-cypress.git` (replace this with your GitHub username and test repository name)
5. `git push -u origin main`

### Install Cypress

This is based on [Cypress's installation instructions](https://docs.cypress.io/guides/getting-started/installing-cypress.html#npm-install)

1. `npm install`
2. `npm init`
3. `npm install cypress --save-dev`
4. `npx cypress open` - this creates the folder structure the first time it is run, containing example tests.
5. Write tests in your cypress/integration folder
6. Run tests from command line using `npx cypress run`
7. Update cypress.json to include your base URL, set a default timeout, and prevent tests running every time tests are updated, to prevent unnecessary noise:

```json
    "baseUrl" : "https://www.example.com",
    "defaultCommandTimeout" : 5000,
    "watchForFileChanges": false
```

### Install and set up Axe

Skip this section if you are not planning to incorporate automated accessibility testing into your suite.

Based on [Tim Deschryver's tutorial](https://timdeschryver.dev/blog/setting-up-cypress-with-axe-for-accessibility) plus extra information as needed.

1. `npm i --save-development axe-core cypress-axe` installs the two main components
2. Add `import 'cypress-axe'` to `support/index.js`
3. Add `cy.injectAxe()` to the test after page load
4. Add `cy.checkA11y()` when you want to test the page
5. Add a [violation callback](https://github.com/avanslaars/cypress-axe#using-the-violationcallback-argument) to give meaningful information in terminal
6. Ask Axe to [only flag the rules you want to test against](https://www.npmjs.com/package/cypress-axe#cychecka11y), such as Web Content Accessibility Guidelines v2.1 levels A and AA. If you don't do this then Axe will also flag best practices as well as WCAG violations.

```javascript
    // Checks for accessibility against WCAG 2.1 A and AA, and outputs a meaningful response back to the terminal
    cy.checkA11y(
      null,
      {
        runOnly: {
          type: 'tag',
          values: ['wcag21a', 'wcag21aa']
        }
      },
      terminalLog
    )
```

By this stage you should hopefully have a basic, working accessibility test suite. Run it with `npx cypress run` and check the outputs.

### Convert shared functions to custom commands

If you plan to reuse functions such as the Axe violation callback and your customised `cy.checkA11y()` function, then you will save time and make your tests more readable by converting them to custom commands.

[Custom commands example](https://github.com/andrewhick/andrewhick-test/blob/main/cypress/support/commands.js)

## Pitfalls

This section covers some of the issues you may face when setting up a test suite.

### 1 accessibility violation was detected: expected 1 to equal 0

This just means the number of accessibility issues was 1 but should have been 0.

To make Axe produce a more meaningful report in the terminal you can use the [violation callback](https://github.com/avanslaars/cypress-axe#using-the-violationcallback-argument).

I changed this by adding it as a custom command into `support/commands.js`, and calling it back from `cy.checkA11y` as `cy.terminalLog`.

This is what a report looks like:
```
┌─────────┬─────────────────────┬────────────┬─────────────────────────────────────────────────────────────────────────────────────────────────────────────┬───────┐
│ (index) │         id          │   impact   │                                                 description                                                 │ nodes │
├─────────┼─────────────────────┼────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────────────┼───────┤
│    0    │ 'landmark-one-main' │ 'moderate' │ 'Ensures the document has only one main landmark and each iframe in the page has at most one main landmark' │   1   │
│    1    │      'region'       │ 'moderate' │                            'Ensures all page content is contained by landmarks'                             │   1   │
└─────────┴─────────────────────┴────────────┴─────────────────────────────────────────────────────────────────────────────────────────────────────────────┴───────┘
```

### Non-WCAG rules were still included in scope

I tried setting rules to only test for WCAG 2.1 A and AA as follows:

```javascript
    // Tags were not successfully applied:
    cy.configureAxe({
      rules: [
        {
          id: 'WCAG 2.1',
          tags: ['wcag21a', 'wcag21aa'],
          disableOtherRules: true
        }
      ]
    })
```

But this still seemed to flag up landmark violations, which aren't part of WCAG 2.1 A/AA. I don't know why yet (suggestions welcome), but I found another solution which worked:

Instead, skipping the configureAxe step and applying the config directly to `cy.checkA11y()` worked for me:

```javascript
    // This worked and only flagged WCAG rules:
    cy.checkA11y(
      null,
      {
        runOnly: {
          type: 'tag',
          values: ['wcag21a', 'wcag21aa']
        }
      },
      terminalLog
    )
```

## Further reading on Cypress and Axe

* [Documentation on cy.checkA11y()](https://www.npmjs.com/package/cypress-axe#cychecka11y)
* [NPM documentation on cypress-axe](https://www.npmjs.com/package/cypress-axe)
* [Axe rules configuration](https://www.deque.com/axe/core-documentation/api-documentation/#parameters-1)
* [List of available rules tags](https://www.deque.com/axe/core-documentation/api-documentation/#axe-core-tags)
