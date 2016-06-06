# 2016 Coverage Audit

## 6 ECMAScript Data Types and Values

Status: review complete

- Spec bugs/editorial changes
  - [ ] Various typos
- Coverage holes
  - [ ] Realms test for Proxy's [[DefineOwnProperty]] trap (SM fails, V8
    passes)
  - [ ] Data Block byte initialization
- Untestable language
  - (none discovered)

## 7 Abstract Operations

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [ ] Additional uses of @@toPrimitive [gh-666](https://github.com/tc39/test262/pull/666)
  - [ ] Additional uses of IsArray (bug in SpiderMonkey) [gh-667](https://github.com/tc39/test262/pull/667)
- Untestable language
  - (none discovered)

## 8 Executable Code and Execution Contexts

Status: not yet begun

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [ ] 8.1.1.2.1 - honoring `withEnvironment` (e.g. making sure that a
    @@unscopables property on the global scope does not do anything)
  - [ ] 8.1.1.2.2
    - creating a binding for a non-configurable, no-writable property
    - creating a deletable binding within a `with` statement (verify property
      descriptor)
- Untestable language
  - Object Environment Records: CreateMutableBinding and InitializeBinding may
    not be testable without a global object that is a Proxy (`with` statement
    is not a vector because `var` statements use PutValue)

## 12 ECMAScript Language: Expressions

Status: not yet begun

- spec bugs/editorial changes
  - (none)
- coverage holes
  - [ ] 12.3.4.1 - `this` value of callexpression inside a `with` statement
    body
- untestable language
  - (none discovered)

## 14 ECMAScript Language: Functions and Classes

Status: not yet begun

- spec bugs/editorial changes
  - (none)
- coverage holes
  - [ ] 14.4.14 - YieldExpression (especially delegating yield)
- untestable language
  - (none discovered)

## 24 Structured Data

Status: not yet begun

- spec bugs/editorial changes
  - (none)
- coverage holes
  - [ ] 24.3.1.1 - Abrupt completions from abstract operations and internal
    methods
- untestable language
  - (none discovered)
