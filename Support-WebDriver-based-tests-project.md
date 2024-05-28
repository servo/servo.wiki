Contact: [Josh Bowman-Matthews](mailto:jdm@mozilla.com) (jdm on [IRC](https://wiki.mozilla.org/IRC) in #servo)

Servo supports a minimal subset of the [Webdriver protocol](https://w3c.github.io/webdriver/). We want to extend this support and pass the [conformance tests](https://github.com/web-platform-tests/wpt/tree/master/webdriver) to demonstrate our implementation's correctness. Additionally, we want to support running Webdriver-based automated tests like the [WebBluetooth test suite](https://github.com/web-platform-tests/wpt/tree/master/bluetooth), which require complex browser control and automated interactions that WebDriver provides.

This project will require reading and writing code in all of Rust, Python, and JavaScript. It is expected that any project applicants are comfortable writing code in at least one of those, and comfortable reading at least one other. For example, applicants that are curious about Rust but have never used it, but are comfortable using Python and JavaScript are welcome to apply.

If there are parts of this project description that are confusing, please contact Josh with questions.

## Project breakdown

* Modify the [existing webdriver](https://github.com/servo/servo/blob/master/components/webdriver_server/lib.rs) support so that the automated conformance tests can run without intermittently hitting [this error](https://github.com/servo/servo/issues/22619)
* Identify key reasons for test failure in conformance tests, starting with the [simplest](https://github.com/web-platform-tests/wpt/tree/master/webdriver/tests/new_session), fundamental tests and working towards [more complicated](https://github.com/web-platform-tests/wpt/tree/master/webdriver/tests/element_click) ones
* Progressively implement missing webdriver features in Servo to pass the conformance tests and make them run in Servo's CI
* Following [this tutorial](https://web-platform-tests.org/writing-tests/testdriver-tutorial.html), implement a [testdriver.js](https://web-platform-tests.org/writing-tests/testdriver.html) backend for Servo
* Make the [testdriver.js infrastructure tests](https://github.com/web-platform-tests/wpt/tree/c6d4a3c8d42294787a54c9667675873c224e3e1a/infrastructure/testdriver) pass in Servo
* If time allows, investigate running [more](https://github.com/servo/servo/blob/cc131be2e0f48924ffc8cdfc017fc23c361f1140/etc/ci/buildbot_steps.yml#L102-L103) automated tests inside the [webdriver-based](https://github.com/servo/servo/blob/master/tests/wpt/web-platform-tests/tools/wptrunner/wptrunner/browsers/servodriver.py) test harness

Reference:

* [Previous attempt](https://github.com/servo/servo/pull/21370) at enabling automated wdspec tests

Current implementation:
* [Webdriver server](https://github.com/servo/servo/blob/master/components/webdriver_server/lib.rs) that runs as part of Servo
* Webdriver-enabled [test harness](https://github.com/servo/servo/blob/master/tests/wpt/web-platform-tests/tools/wptrunner/wptrunner/browsers/servodriver.py) which [runs Servo](https://github.com/servo/servo/blob/master/tests/wpt/web-platform-tests/tools/wptrunner/wptrunner/executors/executorservodriver.py)

## Suggestions for preparation

(Feel free to ask questions in #servo on [irc.mozilla.org](https://wiki.mozilla.org/IRC), or our [mailing list](https://www.mozilla.org/en-US/about/forums/#dev-servo)!)

* [Compile](https://github.com/servo/servo#setting-up-your-environment) Servo. This can be a resource-intensive and complicated process on some machines and operating systems; if Servo will not compile in your environment it is best to find another GSoC project instead.
* Gain experience using Rust by [solving an easy issue](https://starters.servo.org). Please leave a comment saying that you're working on it.
* Experiment with [using webdriver](https://github.com/servo/servo/wiki/Control-Servo-using-WebDriver) to control Servo
* Try implementing a handler for one of the [missing WebDriver APIs](https://doc.servo.org/webdriver/command/enum.WebDriverCommand.html) in [Servo's server](https://github.com/servo/servo/blob/cc131be2e0f48924ffc8cdfc017fc23c361f1140/components/webdriver_server/lib.rs#L1173-L1224)

## Expectations for project applications

Your project application should demonstrate the following:
* you understand the problem that is being solved
* you have relevant technical experience that will help solve the problem
* you have thought about how to solve the problem and what work will be required

To help prepare your application, please think about these questions:
* what is Servo? what is WebDriver? what is the relationship between Servo and WebDriver?
* what is a WebDriver conformance test? why does Servo want to run them, and what will the results mean?
* what is testdriver.js? how is it related to WebDriver and Servo?
* what programming languages will be useful for each of the parts of the project? why?
* what parts of the project will require learning new technologies/frameworks? what parts of the project make use of familiar technology?

An effective project application includes a proposed timeline that breaks down the project into pieces of work that are expected to take 1-2 weeks to complete. This breakdown will demonstrate that you have thought about the work involved in the project, and reflects your estimate for how long the work will take based on your personal experience.