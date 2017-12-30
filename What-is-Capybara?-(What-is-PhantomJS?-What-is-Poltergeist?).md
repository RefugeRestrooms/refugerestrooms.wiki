# Capybara lets you automate testing of web apps.

## What does each component do?

**Capybara** is a testing system, designed to be able to use a web browser like a real user would, but automatically. It is used to help find errors in "web apps" (websites like Refuge Restrooms), simulating the way a human tester would find them.

**PhantomJS** is a web browser, using the Webkit browser engine (the core part of Safari). It runs from the command-line, without showing a browser window.

**Poltergeist** allows Capybara to interact with PhantomJS. Capybara has a standardized way to do tests, which Poltergeist is designed to understand. Poltergeist also knows how to translate these tests to a way that PhantomJS will understand.

All together: Capybara tells Poltergeist what to do, Poltergeist tells PhantomJS what to do. This way, our site gets tested in a real browser (somewhat like Safari), automatically.

Capybara can also be used with Cucumber and Rspec, more on that below.

## PhantomJS is the web browser at the core.

PhantomJS is programmed to run JavaScript files (i.e. have a full WebKit browser execute your JavaScript files) and return some output so you know how it went. Considering how completely web pages can be navigated using lines of JavaScript code, this ends up being very powerful. See [this guide](http://phantomjs.org/quick-start.html) for details. 

(By the way: PhantomJS includes a bunch of functions of its own, accessible by JavaScript, such as a function that takes a screenshot of the current web page. e.g.: `page.render('output.png')`.<sup>[1]</sup> We aren't using PhantomJS directly, so knowing about these functions isn't directly useful to Refuge Restrooms.)

## Poltergeist makes PhantomJS do stuff.

Not much to say here. Capybara defines some capabilities it needs from an application, in order for Capybara to run any tests on said application. Poltergeist understands those capabilities... and can generate JavaScript commands for PhantomJS to run. Poltergeist's job is to ensure Capybara and PhantomJS can talk to one-another and function properly. More info here: https://github.com/teampoltergeist/poltergeist

## Capybara is the testing framework.

Capybara has one language you can write to do many standardized actions on a web page. (It can't do any of those actions by itself; it relies on other software to provide a working web browser, and if that browser doesn't "speak" Capybara's language, some software will be needed to translate between Capybara and the browser. Lots of software has been made compatible with Capybara to provide a working browser to test with. The big ones are RackTest, Selenium, Capybara-webkit, and Poltergeist.<sup>[2]</sup>)

## How do we use Capybara?

Capybara has a "language" of its own, but it is written in Ruby. It is a series of terms that have a special meaning to Capybara, and which are all about working with a web browser. (Capybara's developers call this a "Domain-Specific Language" or "DSL".)

These functions are focused on things a user would want to do, like clicking on stuff,<sup>[3]</sup> for example:

- `click_link('id-of-link')`
- `click_button('save')`

But also can do things that are more technical, like finding HTML elements by their CSS properties...<sup>[4]</sup>

- `find_link(class: ['some_class', 'some_other_class'])`

Or asserting that a certain feature of the page has certain qualities:<sup>[5]</sup>

 - `expect(find('#sidebar').find('h1')).to have_content('Something')`

## Where do we use Capybara?

We use it with our other testing frameworks, RSpec and Cucumber, which are more generically designed to test Ruby software. Capybara gives those test frameworks browser-testing superpowers.

Since Rspec, Cucumber and Capybara all have their tests written in Ruby, and they are all actively designed so as to work together, you can type a bit of Capybara or Rspec code in the middle of a Cucumber test, and it all "just works."

You'll find Capybara written into our RSpec and Cucumber tests:
- Rspec: https://github.com/RefugeRestrooms/refugerestrooms/tree/develop/spec
- Cucumber: https://github.com/RefugeRestrooms/refugerestrooms/tree/develop/features 

## More resources

Here are some Capybara resources:

- Quick Examples/Tutorial: https://www.sitepoint.com/basics-capybara-improving-tests/

- Official Documentation: https://github.com/teamcapybara/capybara/blob/master/README.md

    - Capybara's custom "Domain-Specific Language": https://github.com/teamcapybara/capybara/blob/master/README.md#the-dsl

        - Deeper into the DSL: www.rubydoc.info/github/teamcapybara/capybara/master/Capybara/Node/ (click links along the sidebar under Node!)

- More Quick Examples / Another tutorial: http://tutorials.jumpstartlab.com/topics/capybara/essentials.html

- Explaining Capybara, From the Beginning: http://tutorials.jumpstartlab.com/topics/capybara/capybara_and_phantom.html

[1]: https://en.wikipedia.org/wiki/PhantomJS#PhantomJS_usage
[2]: https://github.com/teamcapybara/capybara/#drivers
[3]: https://github.com/teamcapybara/capybara/blob/master/README.md#clicking-links-and-buttons
[4]: https://github.com/teamcapybara/capybara/blob/master/README.md#finding
[5]: https://github.com/teamcapybara/capybara/blob/master/README.md#asynchronous-javascript-ajax-and-friends