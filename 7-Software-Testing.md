# 7 Software Testing

Test driven development involves writing the acceptance criteria for the user story, then writing the test automation script for these acceptance criteria cases. After this has been completed, the code is written to perform the expected results. Lastly, the test is run to confirm the expectation. This process continues in a loop until all tests have passed for a particular user story (and all existing tests pass, meaning none of the existing features have been broken by the  new code).

# 7.1 Testing Frameworks

**Istanbul** (coverage reporter for front and back)  
**Mocha**, **Chai**, **Sinon** (backend)  
**Karma**, **Jasmine**, **Protractor**, **Jest** (frontend)  

# 7.2 Static Tests

Developers perform peer reviews of the code, with changes tracked in Github.

# 7.3 Unit Tests

Dynamic Unit Test is performed in an automated fashion.  Unit tests are to be driven by a test framework that is appropriate or the runtime environment of the executable code and run by a standard test runner.  

For server-side tests, that is a combination of Mocha and Chai, and for client-side tests, that is Jasmine run by the Karma test runner.

Units under test are evaluated for branch, line, and statement coverage, and they are described in a behavior-driven fashion.

## 7.3.1 Unit Test Coverage Reports

These reports are generated using Istanbul coverage tool. Coverage reports are currently being generated for both the client-side and the server-side code.

## 7.3.2 Backend Unit Testing

### 7.3.2.1 Mocha

There are two issues with Mocha that are currently preventing any upgrades to this version of the package:

It no longer terminates automatically when tests are finished running:

https://github.com/mochajs/mocha/issues/3044  
https://boneskull.com/mocha-v4-nears-release/#mochawontforceexit  
https://www.npmjs.com/package/why-is-node-running  

It throws and error it it runs a spec more than once:

https://github.com/mochajs/mocha/issues/2706

### 7.3.2.2 Run a Single Mocha Test

### 7.3.2.3 Use it.only() to run a single test. 

More information can be found at https://jaketrent.com/post/run-single-mocha-test/

## 7.3.3 Frontend Unit Testing

### 7.3.3.1 Debugging the Karma Unit Tests

_npm run test:debug_  
 
Chrome opens, scroll up and then click the  DEBUG button.

![Karma Debug page](https://www.dropbox.com/s/3k3xwr1o44glfeh/Karma%20Debug%20page.png?dl=0)

Click OK.

![Karma Debug file could not be read](https://www.dropbox.com/s/7hu1n3dp9s965a0/Karma%20Debug%20file%20could%20not%20be%20read.png?dl=0)

From the new tab, right-click, and select Inspect to open the developer tools.
Click Sources.
Expand webpack://
Expand .
Click a file, set breakpoint, etc...

### 7.3.3.2 Run A Single Karma Test (f = focus)

Place an f in from of the it statement for running only one karma unit test  
Please an f in front of the describe to run all of those tests, fdescribe  

### 7.3.3.3 Karma / Jasmine Runs Timers and setInterval

https://stackoverflow.com/questions/32387308/how-to-write-a-jasmine-test-for-a-setinterval-inside-a-prototype

### 7.3.3.4 Frontend Combined Coverage Reports

If both Karma and Jest are covering the same file, there needs to be at least one Jest test for that file or the combined-coverage will fail.

# 7.4 Integration Tests

Integration tests (or end to end tests) run from the front end  with Protractor, which opens a browser to exercise the features of the app. A continuous integration service (Circle Ci) shall be connected to the Github repository, which will run all of the automation tests to confirm all tests pass prior to deploying the application to the production hosting platform.

# 7.5 Circle CI - Continuous Integration Test Server

## 7.5.1 View the code coverage in CircleCi

![Circle CI Test Summary Tabs](https://www.dropbox.com/s/f96dhdmqm7301wz/Circle%20CI%20Test%20Summary%20Tab.png?dl=0)

Click the Artifact tab, drill into the Coverage folder and click the index.html link

Example url that is generated

https://750-175982354-gh.circle-artifacts.com/0/coverage/lcov-report/index.html

For more information, go to https://circleci.com/docs/2.0/build-artifacts/

## 7.5.2 Project Stops Building

Note: This can occur after you decided to rename a repo or org in GitHub

To fix:

go to Builds, find the project and click the settings icon ![Settings cog](https://www.dropbox.com/s/qmbz0olujmopz3s/Settings%20Cog.png?dl=0)  
Project Overview page opens, click "Stop Building"  
A confirmation box appears, click Stop Building again.  
Go to Projects, select the GitHub Organization, select the repository to add, click "Build Project"  
The build should start.  

## 7.5.3 Project Builds with Errors

Note: This can occur after you upgraded the project’s NodeJS version.

To Fix:

Go to the Build that failed and click "FAILED"
Click the drop down beside Rebuild
Select Rebuild without cache; the Rebuild should succeed