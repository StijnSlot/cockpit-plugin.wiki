# Installation
1. Open command prompt (in administrator mode)
2. Run command:
   `npm install -g mocha sinon chai jsdom jsdom-global requirejs`
3. Either execute new `run.bat` or do following steps (4,5)
4. Go to cockpit-plugin/src directory
1. Run command:
   `mocha --recursive -r jsdom-global/register`

# Creating tests
Look at other tests files for inspiration, especially for the template stuff (requiring, etc). Put tests in correct directory and use naming convention `“*.spec.js”` where * is the file you want to test.

# Mocha
[https://mochajs.org](https://mochajs.org)
Use describe(‘test set name’, function() { *tests* });  to define sets of tests, structure it based on functions and different executions of a function. 
Than use it(‘should …’, function() { *test* }); for individual tests. Inside you will use Chai’s expect to do assertions.

# Chai
[http://www.chaijs.com/api/bdd/ ](http://www.chaijs.com/api/bdd/ )
Used for assertion checking. For example: expect(*).to.be.eql(1)

# Sinon
http://sinonjs.org/releases/v5.0.10/
Used to record calls to functions, trigger certain behavior, etc.
Use spies for faking a function and recording any calls.
Use stubs to fake a function with certain behavior, like always returning null. (can also record any calls).
