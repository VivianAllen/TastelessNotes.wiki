The following code will allow the syntax expect(x).toEqual(y), to be used. It will return nothing if the test passes, and return a failure message if it fails. 

```
(function(exports) {
  function expect(x) {
    return {
      toEqual: function(y) {
        if (x !== y) {
        return `FAIL: ${x} is not equal to ${y}`;
        }
      }
    }
  }
  exports.expect = expect;
})(this)
```

**How it works:**

The main body is an anonymous function that contains a single function (expect). Expect has one argument (x) and returns an anonymous object (the {} after the first return statement) which contains a single function, isEqual. toEqual also has one argument (y), and just tests if x is equal to y. As the toEqual function is contained in an anonymous object within the main expect function, you can **method chain** them as expect(x).toEqual(y). This is similar to calling class functions defined using the constructor-prototype pattern, but as expect is a function not a class, it can also take an argument.

Finally, this method is an IIFE uses the module pattern to immediately execute append the method expect to the the window (equivalent to the kernel in ruby), which is what the 'this' in the final set of brackets means. On execution, the window this script is run from will now have the 'expect' method, which can be used by just calling 'expect' etc. The advantage of the module pattern is that 'expect' cannot have its internals fiddled with after initial execution.

To add more sub-functions to 'expect' just add them in as the 'toNotEqual' function has been added below:

```
(function(exports) {
  function expect(x) {
    return {
      toEqual: function(y) {
        if (x !== y) {
        return `FAIL: ${x} is not equal to ${y}`;
        },
      toNotEqual: function(y) {
        if (x === y) {
        return `FAIL: ${x} is not equal to ${y}`;
        }
      }
    }
  }
  exports.expect = expect;
})(this)
```