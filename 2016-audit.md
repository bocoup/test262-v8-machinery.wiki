

Additional tests:

- section 8 (continued from yesterday)
  - Object Environment Records: I don't think CreateMutableBinding or
    InitializeBinding can be tested without a global object that is a Proxy
    (`with` statement is out because `var` statements use PutValue)







- section 7 (continued from yesterday)
  - 7.2.8 - IsRegExp - tests for reference to @@match
  - 7.2.12 - Use of ToPrimitive (comparison operators, Math.{min,max},
    Array.prototype.sort)
  - 7.3.14/15 - observable operations from SetIntegrityLevel and
    TestIntegrityLevel
  - 7.3.17 - use of elementTypes parameter from Proxy.[[OwnPropertyKeys]]
  - 7.4.8.1 - ListIterator `next` called on another ListIterator (only
    observable with module namespace objects, I believe)
- Section 8
  - 8.1.1.2.1 - honoring `withEnvironment` (e.g. making sure that a
    @@unscopables property on the global scope does not do anything)
  - 8.1.1.2.2
    - creating a binding for a non-configurable, no-writable property
    - creating a deletable binding within a `with` statement (verify
      property descriptor)

- Other
  - 12.3.4.1 - `this` value of CallExpression inside a `with` statement body








- Section 6
  - Typos: 1
  - Editorial changes: 1
  - Tests
    - Realms test for Proxy's [[DefineOwnProperty]] trap (SM fails, V8 passes)
    - Data Block byte initialization
- Section 7
  - Tests
    - Additional uses of @@toPrimitive
    - Additional uses of IsArray (bug in SpiderMonkey)



