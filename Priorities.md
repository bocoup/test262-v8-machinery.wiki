## Stage 2

Andreas' list

1. Central new language features (in the sense that they are difficult to implement correctly and/or likely to be used heavily)
  - [x] arrow functions
  - [x] classes
  - object extensions
  - iterators & for-of
  - lexical scoping (esp in loops, cross-script, const)
(I would add destructuring, defaults and friends here, but AFAICT, no VM fully implements them yet, so it will be difficult to author tests. Same with anything related to modules.)

2. Most important library features
  - object methods
  - maps & sets
  - promises
  - perhaps selected string & array methods

3. Less central language features
  - generators
  - symbols
  - template literals
  - literal extensions (numbers, strings, regexps, unicode)

4. Less central library features
  - more string methods
  - more array methods
  - math functions
  - Reflect
  - typed arrays

Way down: More fringe language features
  - extension hooks (most @@ stuff)
  - completion reform
  - proxies
  - tail calls


## Stage 2

### Built-ins

1. Maps/Sets/WeakMap/WeakSet
 - don't forget the constructor
 - save subclassing tests for later
 - Test genericness where applicable, e.g. that it calls `this.add`

2. New array methods
 - Focus especially on changes from ES5: compare the specs
 
3. New typed array methods (tons of these)
 - Test that they all have the same prototype
 
- New Function/Arguments behavior for arguments/callee/caller

### Protocols and Syntax

1. Object literal extensions
 - Ways in which methods differ from `prop: function () { }`
 - Ways in which accessors and methods are special (accessor behavior changed from ES5)
 
2. for-of loop
 - iterator protocol, @@iterator
 - return(), throw() edge cases

3. Mini-protocols: @@unscopables, @@toPrimitive, @@hasInstance, @@isConcatSpreadable, @@species, ...

4. Classes
 - Syntax
 - Semantics, especially around super(), super.method(), how constructors are special, how methods are special
 - Details of extends behavior (e.g. extends null, extends Object, extends <any non-constructor> including e.g. arrow functions); when extends clause is evaluated (no hoisting etc.)
 - Subclassing built-ins!