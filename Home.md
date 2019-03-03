Welcome to the javascript-unit-testing wiki!

# JavaScript Unit Testing->>>
......................................>>>

JavaScript Unit tests are usually run in the browser or on the frontend. Some JavaScript code is written for running a test for a page of the website or a single module of an application, and then this code is combined with HTML as an inline event handler
These unit tests are organized one by one in a Suite. Each and every suite contains number of tests separately performed for a separate module
Most importantly they don't conflict with any other module and runs with fewer dependencies on each other (some critical situation may cause dependencies)

# JavaScript Unit Testing Frameworks......
..................................................>>>>>>

Sometimes you find the error message on your screen regarding such as 'Unable to load example.js' or any other JavaScript error regarding version control, these vulnerabilities comes under JavaScript Unit Testing.

We will review some tools and frameworks that are being used to perform JavaScript Unit Testing.


JSUnit: JSUnit is an open source unit testing framework for client-side JavaScript running in the browser. This framework runs on different platforms and browsers. It fulfills server needs such as;
Logging results in XML format
Running JSUnit from JUnit and Ant and more than one or more browser and remote machines as well
2. Unit.js: It is known as an open source assertion library running on browser and Node.js. It is extremely compatible with other JavaScript Unit Testing frameworks like Mocha, Karma, Jasmine, QUnit, Protractor, etc. Provides the full documented API of assertion list

3. QUnit: It is used for both client-side as well as server-side JavaScript Unit Testing. This Free framework is used for jQuery projects. It follows Common JS unit testing Specification for unit testing. It supports the Node Long-term Support Schedule.

4. Jasmine: Jasmine is the behavior-driven development framework for JavaScript unit Testing. It is used for testing both synchronous and asynchronous JavaScript Code. It does not require DOM and comes with the easy syntax that can be Written for any test.

5. Karma: Karma is an open source productive testing environment. Easy workflow control Running on the command line. Offers the freedom to write the tests with Jasmine, Mocha, and QUnit. You can run the test on real devices with easy debugging.

6. Mocha: Mocha runs on Node.js and in the browser. Mocha performs asynchronous Testing in a simpler way. Provides accuracy and flexibility in reporting. Provides tremendous support of rich features such as test-specific timeouts, JavaScript APIs etc.

7. Jest: Jest is used by Facebook so far to test all of the JavaScript code. It provides the 'zero-configuration' testing experience. Supports independent and non-interrupting running test without any conflict. Do not require any other setup configuration and libraries.

8. AVA: AVA is simple JavaScript Unit Testing Framework. Tests are being run in parallel and serially. Parallel tests run without interrupting each other. AVA Supports asynchronous testing as well. AVA uses subprocesses to run the test.

# Summary
JavaScript Unit Testing may become tedious and tricky sometimes as it is performed for the front-end basically. One can use the JS libraries to for adding little ease. The challenge might become bigger as JavaScript is getting incorporated with Node.js and TypeScript.
You should keep three things in mind while performing the test such as; The feature that needs to be tested, the final output and the expected output. Some tools and framework may help you in performing this task. Above mentioned tool lists is mentioned with most popular and useful frameworks used for JavaScript Unit Testing.
More than these with upcoming challenges in performing testing there, some more powerful frameworks and tools may get evolved in future.


**# Challenges in JavaScript Unit Testing**.....
------------------------------------------------------------->>>>
There are certain problems one can find while performing JavaScript Unit Testing such as;

Many other languages support unit testing in browsers, in the stable as well as in runtime environment but JavaScript can not
You can understand some system actions with other languages, but this is not the case with JavaScript
Some JavaScript are written for a web application may have multiple dependencies
JavaScript is good to use in combination with HTML and CSS rather than on the web
Difficulties with page rendering and DOM manipulation
To avoid such issues what you can do is;

Do not use global variables
Do not manipulate predefined objects
Design core functionalities based on library
Try to create small pieces of functionalities with lesser dependencies