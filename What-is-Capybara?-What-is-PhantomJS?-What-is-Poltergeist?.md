**Capybara** is a testing system, designed to be able to use programs like a real user would, but automatically. It is used to help find errors in applications, simulating the way a human tester would find them.

**PhantomJS** is a web browser, using the Webkit browser engine (the core part of Safari). It runs from the command-line, without showing a browser window.

**Poltergeist** allows Capybara to interact with PhantomJS. Capybara has a standardized way to do tests, which Poltergeist is designed to understand. It also knows how to translate these tests to a way that PhantomJS will understand.

All together: Capybara tells Poltergeist what to do, Poltergeist tells PhantomJS what to do. This way, our site gets tested in a real browser (somewhat like Safari), automatically.

Capybara can also be used with Cucumber, so look out for a Cucumber article some time later.

## PhantomJS is the web browser at the core.

PhantomJS is programmed to run JavaScript files (i.e. have a full WebKit browser execute your JavaScript files) and return some output so you know how it went. Considering how completely web pages can be navigated using lines of JavaScript code, this ends up being very powerful. See [this guide](http://phantomjs.org/quick-start.html) for details.

## Poltergeist makes PhantomJS do stuff.

Not much to say here. Capybara defines some capabilities it needs from an application, in order for Capybara to run any tests on said application. Poltergeist provides those capabilities... and can generate JavaScript commands for PhantomJS to run. Poltergeist's job is to ensure Capybara and PhantomJS can talk to one-another and function properly. More info here: https://github.com/teampoltergeist/poltergeist

## Capybara 

This section is just a collection of Capybara resources.

- Quick Examples/Tutorial: https://www.sitepoint.com/basics-capybara-improving-tests/

- Official Documentation: https://github.com/teamcapybara/capybara/blob/master/README.md

- More Quick Examples / Another tutorial: http://tutorials.jumpstartlab.com/topics/capybara/essentials.html

- Explaining Capybara, From the Beginning: http://tutorials.jumpstartlab.com/topics/capybara/capybara_and_phantom.html