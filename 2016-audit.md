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

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [ ] 8.1.1.2.1 - honoring `withEnvironment` (e.g. making sure that a
    @@unscopables property on the global scope does not do anything)
  - [ ] 8.1.1.2.2
    - creating a binding for a non-configurable, no-writable property
    - creating a deletable binding within a `with` statement (verify property
      descriptor)
  - [ ] 8.1.2.1 - error thrown during HasBinding check
- Notes
  - Object Environment Records: CreateMutableBinding and InitializeBinding may
    not be testable without a global object that is a Proxy (`with` statement
    is not a vector because `var` statements use PutValue)

## 9 Ordinary and Exotic Objects Behaviours

Status: review complete

- Spec bugs/editorial changes
  - [ ] Various typos
- Coverage holes
  - [ ] [9.1.6.3
    ValidateAndApplyPropertyDescriptor](https://tc39.github.io/ecma262/#sec-validateandapplypropertydescriptor)
    current coverage very difficult to assess--over 1,100 existing tests with
    non-descriptive names
  - [ ] [9.2.8
    MakeConstructor](https://tc39.github.io/ecma262/#sec-makeconstructor) -
    four different combinations of [[Writable]] and [[Configurable]] property
    desciptor values for `constructor`
  - [ ] [9.2.12
    FunctionDeclarationInstantiation](https://tc39.github.io/ecma262/#sec-functiondeclarationinstantiation)
    - creation of arguments object when "arguments" is an element of
      functionNames but hasParameterExpressions is true (implicit, but a
      possible source of bugs)
    - conditions that disable "mapped" arguments object
  - [ ] [9.4.1.2
    [[Construct]]][https://tc39.github.io/ecma262/#sec-bound-function-exotic-objects-construct-argumentslist-newtarget]
    overriding the NewTarget when constructing a bound function
  - [ ] [9.4.3.1
    [[GetOwnProperty]]](https://tc39.github.io/ecma262/#sec-string-exotic-objects-getownproperty-p)
    Property descriptor for numeric indices
- Notes
  - Tests for arguments objects could use re-organizing. There are dedicated
    "mapped" and "unmapped" sub-directories, but many tests are not placed in
    either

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
