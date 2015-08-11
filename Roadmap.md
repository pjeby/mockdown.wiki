# Roadmap

### 0.3.0

* [x] Fix `SyntaxError` not showing the actual error location (in `mock-globals`)
* [x] `Parser.parse()` should return a new document every time
* [x] `waitForOutput` option to end an async example when a string or regexp is matched in the output

### 0.4.0

* [x] `showCompiled` option to display (compiled) source code as part of error messages
* [x] source code line numbers in error messages
* [ ] `ellipsis` and `ignoreWhitespace` matching options
* [ ] Support trapping unhandled errors via domains
* [ ] `wait(emitter, "event")` to e.g. allow waiting for streams
* [ ] Mocha command-line support, i.e. `mockdown` as a mocha "interface"

### 0.5.0

* [ ] Proper API docs for engine creation
* [ ] Support JS+gnode and CS+gnode engines
* [ ] demo/test multiple languages in README, or a separate piece of documentation 
* [ ] Try narrative series in Babel and CS to see how compilation holds up

### 0.6.0 ???

* [ ] `resultName` option (default `"_"`) to record result of an example
* [ ] Some way to hide a `wait()` outside the actual example, e.g. via one or more of the following:
  * string-or-function `before` and `after` hooks?
  * a `waitFor` expression?
  * auto-detect via `_`/result?  (would only work *well* for promises; stream detection could be funky)
  * `wait(string)` as a predicate string to eval instead of a function?
  * a `doneName` to check for use of, so `wait()` needn't be called?
  * Some kind of idle detection or async activity monitoring (e.g. via `addAsyncListener()`)
