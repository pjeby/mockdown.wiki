# Roadmap

### 0.3.0

* [ ] Fix `SyntaxError` not showing the actual error location (maybe in `mock-globals`?)
* [ ] `ellipsis` and `ignoreWhitespace` matching options
* [x] `Parser.parse()` should return a new document every time
* [ ] `wait(emitter, "event")` to e.g. allow waiting for streams
* [ ] `expect` option to end an async example when a string or regexp is matched in the output
* [ ] `resultName` option (default `"_"`) to record result of an example
* [ ] Support JS+gnode and CS+gnode engines

### 0.4.0

* [ ] Support trapping unhandled errors via domains
* [ ] demo/test multiple languages in README, or a separate piece of documentation 
* [ ] Try narrative series in Babel and CS to see how compilation holds up
* [ ] Proper API docs for engine creation
* [ ] Some way to hide a `wait()` outside the actual example, e.g. via one or more of the following:
  * string-or-function `before` and `after` hooks?
  * a `waitFor` expression?
  * auto-detect via `_`/result?  (would only work *well* for promises; stream detection could be funky)
  * `wait(string)` as a predicate string to eval instead of a function?
  * a `doneName` to check for use of, so `wait()` needn't be called?
  * Some kind of idle detection or async activity monitoring (e.g. via `addAsyncListener()`)

### 0.5.0

* [ ] Mocha command-line support, i.e. `mockdown` as a mocha "interface"
