# RSpec runs code that tests your code
###### So you can develop while you develop.

In all seriousness, RSpec files are Ruby files (`filename.rb`). These files contain a number of tests. The tests are written so that if our site is working properly, the tests will run without errors. Each part of the RSpec file is set up to test an individual feature of RefugeRestrooms.org. If any test fails, RSpec will tell us what feature isn't working.

Note: The tests are run every time someone makes a [Pull Request](https://help.github.com/articles/about-pull-requests/) on our GitHub page.

One line of our main build test mentions our RSpec pass or fail status: [RSpec status, March 27th 2017](https://travis-ci.org/RefugeRestrooms/refugerestrooms/builds/215380607#L1439)

## Ruby files, eh? Tell me more.

RSpec has its own functions that help make tests work.

`RSpec.describe` is a line that defines a test. At minimum, it gives the test a name, like so: `#[testname]`. It also marks the beginning and end of the test. The beginning is a `do` statement. The end is an `end` statement.

`RSpec.context` adds a line of text that helps explain (give context for) the test that follows in the lines below. (This line is optional, but can make the tests, and the results, much more understandable to read.)

`RSpec.it` starts the first line of an actual test, often a `do` command, meaning the start of a programming "loop". Every `do` corresponds with an `end` somewhere later in the file. If none of the code in the test errors out, the test passes. 

In most cases, the `RSpec.it` line should start with a line of text that describes what the test result should be, if the test passes. This descriptive text is optional, so some tests do not include it. Some descriptive text is usually a good idea, to help keep the tests easy to read for the next person who reads it.

Once a test is written properly, any test failures indicate that a part of the site is broken. Occasionally, the site is working okay, but the test fails anyway. This usually means the test should be re-written. 

## Show me the files!

Alright, here you go: https://github.com/RefugeRestrooms/refugerestrooms/blob/develop/spec/

## What's Behavior Driven Development? 

Behavior Driven Development, aka Test Driven Development, is a philosophy of coding that started with the notion that all code should be covered with small tests for each feature ("unit tests"). And if every feature must have tests, why not write the tests first, to define your features, then code the features until the tests work?

BDD/TDD suggests we ought to begin with a test file, and grow out our app from there. It's a radical idea. But, thankfully, we can still use their test-writing programs (in this case RSpec) the traditional way, which is writing the code first, tests later.

- Official Documentation: http://rspec.info/