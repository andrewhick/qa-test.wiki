A web product or Digital Service can behave differently based upon the environment in which they are used.  Although the move from Microsoft to use Chromium for their latest release of Edge, the test community still need to evidence that there are no functional or visual defects arising from the context that web systems operate in.

The GDS  [service standard includes compatibility testing](https://www.gov.uk/service-manual/technology/designing-for-different-browsers-and-devices) as part of the core principles


## Javascript Automation Frameworks
A number of automation frameworks are available for Javascript. 

###  WebDriverIO
[WebDriverIO](https://webdriver.io/) is a mature, free, Javascript Automation Framework.  The product is used across the DEFRA estate with [DEFRA WDIO Core code](https://github.com/DEFRA/defra-wdio-core) available on GitHub. 


### Cypress
[Cypress](https://www.cypress.io/) is another free Javascript Automation Framework.  Although it hasn't been out as long as WDIO, the product is highly effective at web testing.  The downside of the use of the product is the lack of cross browser compatibility testing but the authors feel that this is becoming less of a problem.  Cypress is currently in the [adopt category of the ThoughtWorks radar](https://www.thoughtworks.com/radar/tools/cypress) indicative of the view of the test industry for this product.

The product also benefits from a free training course in [Pluralsight](https://www.pluralsight.com/courses/codemash-session-01), a [more formal paid course](https://www.pluralsight.com/courses/cypress-end-to-end-javascript-testing) as well as [formal training through Safebear](https://safebear.co.uk/mat) as part of training in several automation tools.

### AppliTools Eyes
DEFRA, in particular the Environment Agency, relies heavily on the use of maps in order to convey and manage information.  Identifying defects in visual elements such as Maps has often required human effort and has therefore been unsuitable for automation.  Our Flood Service has recently invested time into looking into the commercial product [AppiTools Eyes](https://applitools.com/blog/applitools-eyes-introduction-to-automated-visual-ui-testing/) and results so far are very promising.  

### NightWatch
[NightwatchJS](https://nightwatchjs.org/) is a mature (2014), free, Javascript Automation Framework.  The product is used in a number of test repos across the DEFRA estate but does not have the same uptake as Webdriver IO.  Relatively speaking it is not as widely adopted across industry as Webdriver IO, primarily due to the seemingly smaller support communities available, that said it still boasts 24m npm downloads.  The key advantage that nightwatch is able to push is the lightweight nature, with an emphasis on reduced dependency requirements meaning it aims to include everything you need in automation testing in one package.  Its a very useful tool for quickly building a test project and learning more about how to automate.

### Protractor
Insert an even more animated digger here.

### Cucumber JS
Insert picture of Emmett here

## Integrated Test Environments

## Katalon
Insert animated digger here.

## Selenium IDE
Insert animated digger here.

## BrowserStack
[Browserstack](https://www.browserstack.com/) is the main stalwart in the Digital Engineer arsenal in DEFRA.  It provides access to real devices rather than rely on emulation.  The product has four main offerings.

BrowserTesting (Live) - The ability to run tests against different devices and browsers
BrowserTesting (Automate) - The ability to run automated testings through CI platforms such as Jenkins/ADO.
MobileAppTesting (Live) - The ability to run tests against different devices
MobileAppTesting (Automate) - The ability to run testing in an automated environment

[Browserstack offer guidance for integration](https://www.browserstack.com/guide) with other tools such as Selenium.

