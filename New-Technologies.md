A `fsg` generated project is geared towards education and has a **Just Enough**™ philosophy; the goal is to create an understandable foundation, not to provide pre-baked solutions to every problem that may arise.

Despite this aspiration for leanness, a generated project will include and encourage the use of some technologies that are not officially taught in the Fullstack curriculum. This document aims to list these technologies and provide resources for self-learning.

# Gulp

Gulp is used to manage and run a number of development-time and on-deploy tasks.

[Learning Gulp](http://leveluptuts.com/tutorials/learning-gulp).

# Socket.io

Socket can be used in order to allow for real-time messaging between the server process and connected browsers.

http://socket.io/get-started/chat/

# Testing

The Gulp process facilitates automated testing for both server and browser code. Included in the initial scaffolding are examples of unit test files: a server-side test for the user model (`tests/server/models/user-test.js`) and browser tests for the `fsaPreBuilt` functionality (`tests/browser/fsa-prebuilt/*`).

**Notable technologies being used for this testing workflow**:

### Sinon

A library for creating spies, stubs, etc., useful for creating isolated unit tests.

http://sinonjs.org/

### Karma

A utility technology for instantiating a mock browser and environment in order to test front-end code. Configuration for this environment can be found at `tests/browser/karma.conf.js`.

http://karma-runner.github.io/0.12/index.html

