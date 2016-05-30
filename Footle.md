# Testing

## Techonologies

* **[Karma](http://karma-runner.github.io)**: testing environment, for execution, driving and automation. 
 * _Browsers_: PhantomJS, Chrome, Mozilla
 * _Reporters_: mocha
* **[Mocha](https://mochajs.org/)**: testing framework that uses assertions, reporters, etc. _(equivalent to Jasmine)_
* **[Chai](http://chaijs.com/)**: assertion library, since `Mocha` doesn't include it by default _(not like Jasmine)_. It uses expect, should or assert like assertions.
 * ***[sinon-chai](https://github.com/domenic/sinon-chai)***: Support for stubs, mocks and spies, using [Sinon].(http://sinonjs.org/). For example, it can be used to test if a function has been run.
 * ***[chai-things](https://github.com/chaijs/chai-things)***: Support for array assertions.
 * ***[chai-as-promised](https://github.com/domenic/chai-as-promised)***: Support for promises.

***Future considerations***:_ 
* [Instanbul](https://github.com/gotwarlost/istanbul) and [Insparta](https://github.com/douglasduteil/isparta) for code coverage.
* [jsdom](https://github.com/tmpvar/jsdom) for React testing (consider if it makes testing quicker).


## Server and Client

Footle uses different configurations for client and server:

* **Server**:
** 
* **Client**:
** 