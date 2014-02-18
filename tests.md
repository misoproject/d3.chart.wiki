## Running/Writing tests

The test suite for d3.chart is written using the following libraries:

* [Chai Assertion Library](http://chaijs.com/)
* [Mocha](http://visionmedia.github.io/mocha/)
* [Sinon.js](http://sinonjs.org/)

Tests are located in the `test/tests/*.js` directory.

### Running the tests:

Run `grunt` or `grunt test` or
Open the `test/index.html` file in your browser to run the tests.

### Writing new tests:

When submitting a pull request for a new feature/bug report, please add a corresponding test to allow us to verify the issue and your fix. A few rules about the tests:

0. Do write tests to accompany your pull request.
1. Do not test internal API.
2. Do not inspect internal properties for checking state.
3. Do use spies/stubs and mocks where appropriate.
4. Do position your tests in the appropriate place in the `test/tests/*.js` files.
