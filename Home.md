# Mozilla's cross-browser testing lab

At Mozilla, we are concerned about cross-browser compatibility — we [want the Web to work for everyone](https://hacks.mozilla.org/2016/07/make-the-web-work-for-everyone/)! To facilitate this, we have written a beginner's learning module on [cross-browser testing](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing), which provides a general guide explaining all the basics you'll need to know.

The more experienced developers among you, however, will appreciate a fast-track guide to getting set up with the tools you'll want to use to carry out effective cross-browser testing. This means using automated testing, which is made much easier when you use a dedicated tool like that provided by our partners, [Sauce Labs](https://saucelabs.com/).

If you haven't already done so, sign up for the [Mozilla/Sauce Labs extended trial offer](#).

This document provides guidance and links to further information on:

* Best practices and planning
* Manual testing with any browser and OS-combination using Sauce Labs
* Getting Selenium running on your local environment and running automated tests
* Running automated tests in parallel, on any browser and OS-combination, via Sauce Labs
* Integrating test automation with a CI server

## Get acquainted with cross-browser testing best practices

Before you start doing automated testing, you need to understand why it is so important. If you're not already sold on why it is needed, read the business case — [Make the Web work for everyone](https://hacks.mozilla.org/2016/07/make-the-web-work-for-everyone/). In short, cross-browser compatibility:

* improves overall accessibility, opening up your apps to a lot more customers than just supporting one browser.
* is a lot easier to fix if considered at the start of the project.
* is not as hard as it looks.
* improves your skills; it is the mark of a true web crafts person.

You should first consider how you can fit cross browser testing into your workflow. Our [Workflows for cross-browser testing](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Introduction#Workflows_for_cross_browser_testing) provides advice on how to fit it in.

You should work out what your target audience is, what browsers they are using, and therefore what browsers you should test in — see [Gotta test 'em all?](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Testing_strategies#Gotta_test_%27em_all)

You should also familiarize yourself with best practices for writing cross-browser HTML, CSS, and JavaScript, and also take accessibility into consideration, see:

* [Handling common HTML and CSS problems](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/HTML_and_CSS)
* [Handling common JavaScript problems](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/JavaScript)
* [Handling common Accessibility problems](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Accessibility)

Finally, there are many operations you'll want to perform on your codebase to check for errors and get it ready for production — Linting, Minification, adding prefixes for cross-browser support, etc. To speed this process up and minimize errors you should use a task runner — see [Using a task runner to automate testing tools](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Automated_testing#Using_a_task_runner_to_automate_testing_tools) for more information.

## Learn how to test manually with any browser and OS combination

It is possible to set up your own manual testing facilities for a number of browsers and devices (see [Putting together a testing lab](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Testing_strategies#Putting_together_a_testing_lab)), but especially as the number of browser and device combinations increases, this becomes time consuming and difficult to scale.

What you need is a professional tool that abstracts away all the setup and complications. [Sauce Labs](https://saucelabs.com/) allows you to run tests on pretty much any browser and OS-combination that you're testing may require. For a start, you can run manual tests that allow you to choose a browser/OS and a page to test, then remotely control that combination running inside a Sauce Labs virtual machine. If you haven't already done so, sign up for the [Mozilla/Sauce Labs extended trial offer](#).

This is useful for isolated testing needs — see [Using Sauce Labs to speed up browser testing](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Automated_testing#Using_Sauce_Labs_to_speed_up_browser_testing) for setup and manual testing information. You might for example be trying to isolate a tricky bug in a certain browser/OS-combination that you don't have available in your local environment — Sauce Labs can give you what you need.

## Accelerate your testing by learning how to write automated tests in Selenium

Using Sauce Labs to run manual tests has its own uses in certain situations, but its real strength is in automated testing. You can use a browser automation tool like Selenium to run such tests, but point the tool to a browser running in Sauce Labs via its API to carry out the test, rather than a local browser.

The first step is to set up your local environment — Selenium is the most popular tool, and we've provided an easy guide to [setting up Selenium and running tests via Node.js and the selenium-webdriver framework](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Your_own_automation_environment#Selenium).

Once your setup is working, you should learn how to write tests using your chosen framework — see [WebDriver syntax crash course](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Your_own_automation_environment#WebDriver_syntax_crash_course).

Of course, you might want to make different choices:

* A different Operating system, or programming language/framework to write and run the tests in (see [Platforms Supported by Selenium](http://www.seleniumhq.org/about/platforms.jsp)).
* A different testing tool altogether, like [Cucumber](https://cucumber.io/).


## Run automated tests across multiple browsers in parallel on Sauce Labs

When you've got your local environment set up, the next stage is to get your tests [running on the Sauce Lab servers](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Your_own_automation_environment#Sauce_Labs), rather than locally. This step is fairly easy — you just need to create a driver object to run the test(s) in the same way as you do for local tests, but additionally pass it:

* A capabilities object containing details of the browser/OS-combination you want to run your test(s) on.
* The URL of the Sauce Labs server where the test(s) will be run.

You can find instructions on how to do this in the first part of our [Running remote tests section — Sauce Labs](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Your_own_automation_environment#Sauce_Labs).

There is nothing to stop you from creating multiple driver objects at once and then running multiple tests from the same file — see [Testing in multiple browsers at once](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Your_own_automation_environment#Testing_in_multiple_browsers_at_once).

One important part of running tests on Sauce Labs is filling in the test results on the Sauce Labs servers — Sauce Labs runs the tests, but it doesn't know whether they passed or failed unless you tell it. You can update job data using the [Sauce Labs Rest API](https://wiki.saucelabs.com/display/DOCS/The+Sauce+Labs+REST+API) — see (Filling in test details programmatically)[https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Your_own_automation_environment#Filling_in_test_details_programmatically]. Once filled in, you can then view the test results on the Sauce Labs Automated Test Dashboard.

Note: Sauce Labs have some useful resources to help with running automated tests in JavaScript and other programming environments. See [Using Frameworks to Run Tests in Parallel](https://wiki.saucelabs.com/display/DOCS/Using+Frameworks+to+Run+Tests+in+Parallel).

## Integrate with your CI Server to run automated tests every time you commit your code

One final helpful step when running your automated tests is integrating them with a continuous integration (CI) server — the idea being that your tests are run every time you try to commit changes to your code repository, and you can't commit unless all the tests pass.

A wide variety of CI platforms support Sauce Labs — see [Using Sauce Labs with Continuous Integration Platforms](https://wiki.saucelabs.com/display/DOCS/Using+Sauce+Labs+with+Continuous+Integration+Platforms) for links to a wide variety of help documentation.

If you are using Node.js/JavaScript like we did in the MDN tutorials, [Travis CI](https://travis-ci.org/) is a good choice as it works on a variety of platforms, has good integration with web technologies, and is free to use. See [Using Sauce Labs with Travis CI](https://docs.travis-ci.com/user/sauce-connect/) for more information.

##See also

* [Sauce Labs sample test frameworks](https://github.com/saucelabs-sample-test-frameworks): A repository containing a variety of code setups showing how to run automated tests on Sauce Labs via multiple combinations of different automation tools, test harnesses, programming languages, and frameworks.
* [Instant Selenium, Appium, and JavaScript Tests](https://wiki.saucelabs.com/display/DOCS/Instant+Selenium%2C+Appium%2C+and+JavaScript+Tests): Setup instructions and simple code examples to show how to run automated tests in a variety of programming environments.
* [Sauce Labs Sample Scripts](https://github.com/saucelabs-sample-scripts): More code examples showing how to integrate various programming environments with Sauce Labs.
