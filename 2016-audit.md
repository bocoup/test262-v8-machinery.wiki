# 2016 Coverage Audit

## 6 ECMAScript Data Types and Values

Status: review complete

- Spec bugs/editorial changes
  - [x] [gh-617](https://github.com/tc39/ecma262/pull/617) Various typos
- Coverage holes
  - [ ] **Under review** [gh-688](https://github.com/tc39/test262/pull/688)
    Realms test for Proxy's [[DefineOwnProperty]] trap (SM fails, V8 passes)
  - [x] Data Block byte initialization [gh-663](https://github.com/tc39/test262/pull/663)
- Notes
  - (none)

## 7 Abstract Operations

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [x] Additional uses of @@toPrimitive [gh-666](https://github.com/tc39/test262/pull/666)
  - [x] Additional uses of IsArray (bug in SpiderMonkey) [gh-667](https://github.com/tc39/test262/pull/667)
- Notes
  - (none)

## 8 Executable Code and Execution Contexts

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [x] 8.1.1.2.1 - honoring `withEnvironment` (e.g. making sure that a
    @@unscopables property on the global scope does not do anything);
    tests submitted: [gh-675](https://github.com/tc39/test262/pull/675)
  - [ ] **Under review** [gh-689](https://github.com/tc39/test262/pull/689)
    8.1.1.2.2 - creating a binding for a non-configurable, no-writable
    property
  - [x] 8.1.2.1 - error thrown during HasBinding check; tests submitted:
    [gh-675](https://github.com/tc39/test262/pull/675)
- Notes
  - Object Environment Records: CreateMutableBinding and InitializeBinding may
    not be testable without a global object that is a Proxy (`with` statement
    is not a vector because `var` statements use PutValue)

## 9 Ordinary and Exotic Objects Behaviours

Status: review complete

- Spec bugs/editorial changes
  - [x] [gh-617](https://github.com/tc39/ecma262/pull/617) Various typos
- Coverage holes
  - [ ] [9.1.6.3
    ValidateAndApplyPropertyDescriptor](https://tc39.github.io/ecma262/#sec-validateandapplypropertydescriptor)
    current coverage very difficult to assess--over 1,100 existing tests with
    non-descriptive names
  - [x] ~~[9.2.8
    MakeConstructor](https://tc39.github.io/ecma262/#sec-makeconstructor) -
    four different combinations of [[Writable]] and [[Configurable]] property
    desciptor values for `constructor`~~ Already covered by:
    - test/language/statements/class/definition/prototype-property.js
    - test/language/statements/class/definition/constructor-property.js
    - test/language/statements/function/13.2-17-1.js
    - test/language/statements/function/13.2-18-1.js
  - [ ] **Under review** [gh-726](https://github.com/tc39/test262/pull/726) [9.2.12
    FunctionDeclarationInstantiation](https://tc39.github.io/ecma262/#sec-functiondeclarationinstantiation)
    - creation of arguments object when "arguments" is an element of
      functionNames but hasParameterExpressions is true (implicit, but a
      possible source of bugs)
    - conditions that disable "mapped" arguments object
  - [ ] **Under review** [gh-726](https://github.com/tc39/test262/pull/726) [9.4.1.2
    [[Construct]]](https://tc39.github.io/ecma262/#sec-bound-function-exotic-objects-construct-argumentslist-newtarget)
    overriding the NewTarget when constructing a bound function
  - [ ] **Under review** [gh-726](https://github.com/tc39/test262/pull/726) [9.4.3.1
    [[GetOwnProperty]]](https://tc39.github.io/ecma262/#sec-string-exotic-objects-getownproperty-p)
    Property descriptor for numeric indices
- Notes
  - Tests for arguments objects could use re-organizing. There are dedicated
    "mapped" and "unmapped" sub-directories, but many tests are not placed in
    either

## 10 ECMAScript Language: Source Code

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [ ] [10.1 Source Text](https://tc39.github.io/ecma262/#sec-source-text) -
    UTF16Encoding and UTF16Decode throughout the spec; basically, surrogate
    pairs support.
    - [x] ~~decodeURI, decodeURIComponent, encodeURI, encodeURIComponent~~
      covered by:
      - `test/built-ins/encodeURI/S15.1.3.3_A2.4_T1.js`
      - `test/built-ins/encodeURIComponent/S15.1.3.4_A2.4_T1.js`
      - `test/built-ins/decodeURI/S15.1.3.1_A2.5_T1.js`
      - `test/built-ins/decodeURIComponent/S15.1.3.2_A2.5_T1.js`
    - [x] String.prototype.codePointAt
    - [ ] **Under review** [gh-722](https://github.com/tc39/test262/pull/722) RegExp literal
    - [x] ~~Identifier names~~ Syntactic forms do not themselves need "support"
      for surrogate pairs--the feature is only appreciable from the APIs that
      interface with string values
    - [x] ~~String literals~~ Syntactic forms do not themselves need "support"
      for surrogate pairs--the feature is only appreciable from the APIs that
      interface with string values
    - [x] ~~Template literals~~ Syntactic forms do not themselves need
      "support" for surrogate pairs--the feature is only appreciable from the
      APIs that interface with string values
    - [x] ~~String.fromCodePoint~~ covered by `test/built-ins/String/fromCodePoint/return-string-value.js`
    - [x] ~~String.prototype.toLowerCase~~ covered by `String/prototype/toLowerCase/supplementary_plane.js`
    - [x] ~~String.prototype.toUpperCase~~ covered by `String/prototype/toUpperCase/supplementary_plane.js`
- Notes
  - (none)

## 11 ECMAScript Language: Lexical Grammar

Status: review complete

- Spec bugs/editorial changes
  - [x] [gh-617](https://github.com/tc39/ecma262/pull/617) Minor typo
- Coverage holes
  - [ ] **Under review** [gh-723](https://github.com/tc39/test262/pull/723)
    Early error for RegExp literal whose flags contain a Unicode escape
    sequence
- Notes
  - Only superficial verification of literal values conducted; a more thorough
    review of may find coverage holes, but given the history of these features,
    it seems unlikely to be an efficient use of our time

## 12 ECMAScript Language: Expressions

Status: review complete

- Spec bugs/editorial changes
  - [x] HasComputedPropertyKey looks to be superfluous. We're proposing it's
    removal here: https://github.com/tc39/ecma262/pull/605
  - [ ] Substitutional expressions for tagged templates are evaluated, but
    subsequent Reference values are never retrieved. We submitted this patch to
    address that: https://github.com/tc39/ecma262/pull/609
- Coverage holes
  - [ ] **Under review** [gh-693](https://github.com/tc39/test262/pull/693)
    [12.2.1.5 Static Semantics:
    IsValidSimpleAssignmentTarget](https://tc39.github.io/ecma262/#sec-semantics-static-semantics-isvalidsimpleassignmenttarget)
    negative syntax test for recursive application through cover grammar (e.g.
    `([]) = []`)
  - [x] [gh-695](https://github.com/tc39/test262/pull/695)
    [12.3.4 Function Calls](https://tc39.github.io/ecma262/#sec-function-calls)
    honoring WithBaseObject (`this` value of CallExpression inside a `with`
    statement)
  - [x] [12.2.5.2 Runtime Semantics:
    ArrayAccumulation](https://tc39.github.io/ecma262/#sec-runtime-semantics-arrayaccumulation)
    "spread element" (we only have tests for spread in function call
    positions); test submitted: [gh-672](https://github.com/tc39/test262/pull/672)
  - [x] [gh-695](https://github.com/tc39/test262/pull/695)
    [12.2.6.1 Static Semantics: Early
    Errors](https://tc39.github.io/ecma262/#sec-object-initializer-static-semantics-early-errors)
    early error for CoverInitializedName (e.g. `({ a = 1 })`)
  - [x] [gh-687](https://github.com/tc39/test262/pull/687)
    [12.3.5 The super
    Keyword](https://tc39.github.io/ecma262/#sec-super-keyword)
    Coverage here is very light, and organized inconsistently. Instead of
    `language/statements/class/super/`, we need `language/expressions/super/`.
  - [x] [gh-695](https://github.com/tc39/test262/pull/695)
    [12.3.8 Meta
    Properties](https://tc39.github.io/ecma262/#sec-meta-properties) We have
    tests for use of `new.target` from within an arrow function (which is
    probably the most interesting case), but we should have test for mainline
    usages, as well. Note that since the expression simply returns the result
    of the GetNewTarget abstract operation, we are implicitly testing it
    through a number of other tests that use that abstract operation.
  - [x] [gh-695](https://github.com/tc39/test262/pull/695)
    [12.5.3 The delete
    Operator](https://tc39.github.io/ecma262/#sec-delete-operator)
    ReferenceError from deleting a SuperReference
  - [x] [gh-695](https://github.com/tc39/test262/pull/695)
    [12.14 Conditional Operator ( ?
    :)](https://tc39.github.io/ecma262/#sec-conditional-operator) contextual
    usage of `in` operator
  - [x] ~~[12.15 Assignment
    Operators](https://tc39.github.io/ecma262/#sec-assignment-operators)
    Reference is created prior to evaluation of right-hand side~~ (already
    covered:
    - [`language/expressions/assignment/S11.13.1_A5_T1.js`](https://github.com/tc39/test262/blob/149cd4ae9a7641d41c210c1fe540e67ddf94e276/test/language/expressions/assignment/S11.13.1_A5_T1.js)
    - [`language/expressions/postfix-increment/S11.3.1_A5_T1.js`](https://github.com/tc39/test262/blob/149cd4ae9a7641d41c210c1fe540e67ddf94e276/test/language/expressions/postfix-increment/S11.3.1_A5_T1.js)
    - [`language/expressions/postfix-increment/S11.3.1_A5_T2.js`](https://github.com/tc39/test262/blob/149cd4ae9a7641d41c210c1fe540e67ddf94e276/test/language/expressions/postfix-increment/S11.3.1_A5_T2.js)
    - [`language/expressions/postfix-increment/S11.3.1_A5_T3.js`](https://github.com/tc39/test262/blob/149cd4ae9a7641d41c210c1fe540e67ddf94e276/test/language/expressions/postfix-increment/S11.3.1_A5_T3.js)
    - [`language/expressions/postfix-increment/S11.3.1_A5_T4.js`](https://github.com/tc39/test262/blob/149cd4ae9a7641d41c210c1fe540e67ddf94e276/test/language/expressions/postfix-increment/S11.3.1_A5_T4.js)
    - [`language/expressions/postfix-increment/S11.3.1_A5_T5.js`](https://github.com/tc39/test262/blob/149cd4ae9a7641d41c210c1fe540e67ddf94e276/test/language/expressions/postfix-increment/S11.3.1_A5_T5.js)
    - `language/expressions/postfix-decrement/S11.3.2_A5_*`
    - `language/expressions/prefix-decrement/S11.4.5_A5_*`
    - `language/expressions/prefix-increment/S11.4.4_A5_*`

- Notes
  - (none)

## 13 ECMAScript Language: Statements and Declarations

Status: review complete

- Spec bugs/editorial changes
  - Applying Annex B.3.2 entails observing early errors that are not documented
    in the definition of the annex itself (which may account for how we missed
    test coverage initially). We've submitted a patch to make the extent of
    B.3.2 clear https://github.com/tc39/ecma262/pull/607
- Coverage holes
  - [ ] **Under review** [gh-715](https://github.com/tc39/test262/pull/715)
    [13.3.2](https://tc39.github.io/ecma262/#sec-variable-statement)
    Reference is created prior to evaluation of right-hand side
  - [ ] **Under review** [gh-715](https://github.com/tc39/test262/pull/715)
    [13.12 The switch
    Statement](https://tc39.github.io/ecma262/#sec-iteration-statements)
    - early errors (duplicate declarations/re-declarations in CaseBlock)
  - [ ] **Under review** [gh-715](https://github.com/tc39/test262/pull/715)
    [13.4Empty
    Statement](https://tc39.github.io/ecma262/#sec-empty-statement) Completion
    value
  - [ ] **Under review** [gh-715](https://github.com/tc39/test262/pull/715)
    Explicitly disallowing labelled function declarations in non-strict
    code while AnnexB (B.3.2) is applied
  - [ ] **Under review** [gh-715](https://github.com/tc39/test262/pull/715)
    [13.7 Iteration
    Statements](https://tc39.github.io/ecma262/#sec-empty-statement) correct
    parsing/execution of `let[` in head of `for` statements
  - [ ] **Under review** [gh-715](https://github.com/tc39/test262/pull/715)
    [13.13 Labelled
    Statements](https://tc39.github.io/ecma262/#sec-labelled-statements) does
    not recognize "continue" completions
- Notes
  - (none)

## 14 ECMAScript Language: Functions and Classes

Status: review complete

- Spec bugs/editorial changes
  - [x] [gh-617](https://github.com/tc39/ecma262/pull/617) Minor typo
  - [x] The spec allows for non-strict anonymous function declarations, although
    the strictness of module code makes this impossible. We submitted a patch
    to clarify the language around this detail:
    https://github.com/tc39/ecma262/pull/610
- Coverage holes
  - [ ] **Under review** [gh-717](https://github.com/tc39/test262/pull/717)
    [14.1 Function Definitions](https://tc39.github.io/ecma262/#sec-function-definitions)
    - Early errors for SuperCall and SuperProperte
  - [x] \(already covered by
    [param-dflt-yield-expr.js](https://github.com/tc39/test262/blob/a3fffa754bdb3b78e955f34cb73074ebef6e20ad/test/language/expressions/arrow-function/param-dflt-yield-expr.js))
    ~~[14.2 Arrow Function
    Definitions](https://tc39.github.io/ecma262/#sec-function-definitions)~~
    - ~~Early error for "ArrowParameters Contains YieldExpression"~~
  - [ ] **Under review** [gh-717](https://github.com/tc39/test262/pull/717)
    [14.3 Method Definitions](https://tc39.github.io/ecma262/#sec-function-definitions)
    - property descriptor for accessor methods (note the enumerability
      distinction between Object Initializers and ClassTail)
  - [ ] **Under review** [gh-681](https://github.com/tc39/test262/pull/681)
    14.4.14 - YieldExpression (especially delegating yield)
  - [ ] **Under review** [gh-688](https://github.com/tc39/test262/pull/688)
    [12.3.3.1.1 Runtime Semantics:
    EvaluateNew](https://tc39.github.io/ecma262/#sec-object-initializer-static-semantics-early-errors)
    realm of TypeError thrown when applied to a non-constructor function
  - [ ] **Under review** [gh-717](https://github.com/tc39/test262/pull/717)
    [14.4.12 Runtime Semantics:
    PropertyDefinitionEvaluation](https://tc39.github.io/ecma262/#sec-generator-function-definitions-runtime-semantics-propertydefinitionevaluation)
    Error from DefinePropertyOrThrow during method definition
  - [ ] **Under review** [gh-717](https://github.com/tc39/test262/pull/717)
    [14.5.13 Runtime Semantics:
    ClassDefinitionEvaluation](https://tc39.github.io/ecma262/#sec-runtime-semantics-classdefinitionevaluation)
    Observable array iteration during execution of "inferred" constructor
  - [ ] **Under review** [gh-718](https://github.com/tc39/test262/pull/718)
    [14.5.14 Runtime Semantics:
    BindingClassDeclarationEvaluation](https://tc39.github.io/ecma262/#sec-runtime-semantics-bindingclassdeclarationevaluation)
    & [14.5.15 Runtime Semantics:
    Evaluation](https://tc39.github.io/ecma262/#sec-class-definitions-runtime-semantics-evaluation)
    Skipping name inference when object already defines a "name" property
- Notes
  - (none)

## 15 ECMAScript Language: Scripts and Modules

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [ ] [15.1 Scripts](https://tc39.github.io/ecma262/#sec-scripts)
    - [gh-695](https://github.com/tc39/test262/pull/695)
      `new.target` early error (and permitted use in eval code)
    - **Under review** [gh-719](https://github.com/tc39/test262/pull/719) `super`
      early error (and permitted use in eval code)
  - [ ] **Under review** [gh-719](https://github.com/tc39/test262/pull/719)
    `super` [15.2 Modules](https://tc39.github.io/ecma262/#sec-modules)
    - [~Return] production parameter
    - Re-export of IdentifierName which is an invalid IdentifierReference
    - Early error for export of IdentifierReference
- Notes
  - (none)

## 16 Error Handling and Language Extensions

Status: review complete

- Spec bugs/editorial changes
  - [x] [gh-698](https://github.com/tc39/test262/pull/698)remove tests for ConversionError and RegExpError
- Coverage holes
  - [ ] Add test restricting ":" following BindingIdentifier
- Notes
  - 2 tests exists to assert their values are undefined as they got removed from "IE9 Standard". This is not a valid spec-test, even asserting their value is undefined.
  - As many as 24 tests concerning the "caller" property of function objects
    are invalid. We opened https://github.com/tc39/test262/issues/674 to report
    this and verify our intention to remove them

## 17 ECMAScript Standard Built-in Objects

Status: review in progress

- Spec bugs/editorial changes
  - [ ] Update prop-desc tests, s/DontDelete/NonConfigurable
  - [ ] Update prop-desc tests, s/DontEnum/NonEnumerable
  - [ ] Update prop-desc tests, s/ReadOnly/NonWritable
- Coverage holes
  - [ ] Many prototype and prototype methods from ES5 are missing tests for
    property descriptors
- Notes
  - (none)

## 18 The Global Object

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [ ] __under review__ [gh-714](https://github.com/tc39/test262/pull/714) 18.2.2 isFinite
    - throws on Symbol arguments
    - return abrupt completion from ToNumber
    - ToNumber followed by ToPrimitive
      - assert uses of @@ToPrimitive
    - might improve tests for length property
    - might improve assertions
  - [ ] __under review__ [gh-714](https://github.com/tc39/test262/pull/714) 18.2.3 isNaN
    - throws on Symbol arg
    - return abrupt completion from ToNumber
    - ToNumber followed by ToPrimitive
      - assert uses of @@ToPrimitive
    - might improve tests for length property
    - might improve assertions
- Notes
  - [ ] Improve tests replacing current with propdesc helper
  - [ ] decodeURI* and encodeURI*: lots of trailing spaces

## 19 Fundamental Objects

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [ ] 19.1.1.1 Object
    - [ ] all tests for "If NewTarget is neither undefined nor the active function"
      e.g.: `a = Reflect.construct(Object, [{a: 42}], function() {});`
    - [ ] symbol values where newtarget is Object
    - [ ] length prop-desc
    - [ ] name property value and desc
  - [ ] Object.getOwnPropertySymbols: missing abrupt completions, tests on object with multiple symbol keys, etc
  - [ ] Object#isPrototypeOf returning abrupt from [[GetPrototypeOf]], in Proxies; Returning false when V is not Object (before evaluating ToObject(this)), and true for regular conditions
  - [ ] Function#constructor missing prop-desc
  - [ ] Boolean#toString and Boolean#valueOf called with literal boolean types as this
  - [ ] Well-known symbols might have a value check to verify their transcription, this can be done with a String() call passing the symbol as the value; include typeof checks as well?
  - [ ] Symbol#toString is missing some coverage (this is not Symbol, etc, see #valueOf)
  - [ ] Symbol.prototype prop-desc
  - [ ] Error#message is the empty String
  - [ ] Error#toString abrupt completions from get name, get message and ToString operations
- Notes
  - [ ] `test/built-ins/Object/assign/source-get-attr-error.js` is using ES6's method definition syntax, it might be replaced.
  - [ ] remove duplicated tests for Object#toString when this is null or undefined
  - [ ] `test/built-ins/Symbol/species/builtin-getter-name.js` is a duplicate
  - [ ] Symbol auto-boxing tests on strict mode can have a better isolation on the part that throws; it's probably placed wrong in that folder as this is not a test for `Symbol()`

## 20 Numbers and Dates

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [ ] prop-desc tests
  - [ ] Custom NewTarget on OrdinaryCreateFromConstructor: Number and Date
  - [x] [gh-682](https://github.com/tc39/test262/pull/682) Number: custom abrupt completions from ToNumber
  - [x] [gh-682](https://github.com/tc39/test262/pull/682) Number.EPSILON
  - [x] [gh-682](https://github.com/tc39/test262/pull/682) Number.isFinite (only covers length and name, different from isFinite)
  - [x] [gh-682](https://github.com/tc39/test262/pull/682) Number.isInteger: non-number args; -Infinity; negatives; 0s; edge cases(?)
  - [x] [gh-682](https://github.com/tc39/test262/pull/682) Number.isNaN: add other cases that would return true in isNaN only, but false here, like undefined, "NaN", etc
  - [x] [gh-682](https://github.com/tc39/test262/pull/682) Number.isSafeInteger
  - [x] [gh-679](https://github.com/tc39/test262/pull/679) Number.MIN_VALUE: value is approximately 5e-324, remove assertion with exact value. Otherwise, replace assertion with assert.sameValue
  - [x] [gh-682](https://github.com/tc39/test262/pull/682) Number.NaN: replace isNaN check
  - [x] [gh-682](https://github.com/tc39/test262/pull/682) Number.NEGATIVE_INFINITY: assert value. remove isFinite check
  - [x] [gh-682](https://github.com/tc39/test262/pull/682) Number.POSITIVE_INFINITY: assert value. remove isFinite check
  - [x] [gh-682](https://github.com/tc39/test262/pull/682) Number.parseFloat
  - [x] [gh-682](https://github.com/tc39/test262/pull/682) Number.parseInt
  - [ ] Number.prototype: improve assertions where it is a Number object with value == 0
  - [x] [gh-682](https://github.com/tc39/test262/pull/682) Number#constructor: missing prop-desc
  - [ ] Number#toFixed: `S15.7.4.5_A1.3_T01.js` is unnecessary; improve assertions on 1e21 cases; missing > 1e21 cases; missing abrupt completions from this and arg
  - [ ] Number#toString: Throws if this is Symbol; ToInteger operations on radix, including abrupt completions; RangeError for out of bound radix values;
  - [ ] Number#valueOf: this is symbol
  - [x] [gh-692](https://github.com/tc39/test262/pull/692) 20.2 The Math Object
    - assert TypeErrors for no call/construct internals
    - assert prototype is %ObjectPrototype%
  - [ ] 20.2.2 Function Properties of the Math Object
    - [ ] Assert ToNumber operations
      - throws on Symbol arg
      - Return custom abrupt completion
      - cast values to number
    - [ ] Fix tests with NaN (replace isNaN(x) with x !== x)
    - [x] [gh-692](https://github.com/tc39/test262/pull/692) Fix tests asserting the result is -0 or +0. e.g.: `if (Math.ceil(x) !== -0)`
    - [x] [gh-692](https://github.com/tc39/test262/pull/692) Some methods are missing `.length` prop-desc assertions
    - [x] [gh-692](https://github.com/tc39/test262/pull/692) 20.2.2.1 Math.abs is missing assertions (42, -42, etc)
    - [x] [gh-692](https://github.com/tc39/test262/pull/692) 20.2.2.3 Math.acosh
      - Assert return when x === +Infinity
      - Assert return on negative and/or floating numbers < 1
    - [x] [gh-679](https://github.com/tc39/test262/pull/679) 20.2.2.6 Math.atan: return values for -Infinity and +Infinity args are implementation
    dependent, Math.PI/2 is not reliable to assert them as in `isEqual(Math.atan(x),Math.PI/2)`
    - [x] [gh-692](https://github.com/tc39/test262/pull/692) 20.2.2.11 Math.clz32: missing edge cases and other numbers as values, including NaN, Infinity,
    `> 2 ** 32`, etc
    - [x] [gh-692](https://github.com/tc39/test262/pull/692) 20.2.2.17 Math.fround: missing returns for `If x is one of +0, -0, +∞, -∞, return x.`,
    especially when the initial value of x is not a number. e.g.:
    `Math.fround(new Number(Infinity)) === Infinity`
    - [x] [gh-692](https://github.com/tc39/test262/pull/692) 20.2.2.18 Math.hypot: missing coverage for -0
    - [x] [gh-692](https://github.com/tc39/test262/pull/692) 20.2.2.19 Math.imul: missing coverage for results
    - [x] [gh-692](https://github.com/tc39/test262/pull/692) 20.2.2.21 Math.log1p: missing coverage for results
    - 20.2.2.24 Math.max
      - [ ] missing prop-desc and length prop-desc
      - [x] [gh-692](https://github.com/tc39/test262/pull/692) compare -0 and +0 (current assertions does not secure that)
    - 20.2.2.25 Math.min
      - [ ] missing prop-desc and length prop-desc
      - [x] [gh-692](https://github.com/tc39/test262/pull/692) compare -0 and +0 (current assertions does not secure that)
    - [x] [gh-692](https://github.com/tc39/test262/pull/692) 20.2.2.29 Math.sign: missing assertions where x is not zero and not NaN
    - [x] [gh-692](https://github.com/tc39/test262/pull/692) 20.2.2.30 Math.sin: missing coverage for x === +0
    - [x] [gh-692](https://github.com/tc39/test262/pull/692) 20.2.2.35 Math.trunc
      - [ ] `Math.trunc_Infinity.js` is wrong, asserting `Math.trunc(.9) === 0`
      - [ ] Assertions with negative message, e.g.: `"Math.trunc produces incorrect result for 10"`
  - [ ] 20.3.2.2 Date ( value )
    - Missing coverage for ToPrimitive operations on value
    - Custom NewTarget on OrdinaryCreateFromConstructor
    - ToNumber(v) operations
    - length and name properties
    - [ ] Date.prototype methods are missing abrupt completion assertions from thisTimeValue; handling NaN; and ToNumber operations on args
    - [ ] Date.prototype.toString: "Invalid Date" cases
    - [ ] Date.prototype.valueOf: many tests are covering the `Date` constructor; missing coverage for thisTimeValue validations
- Notes
  - [ ] Date.now: Remove duplicate/unnecessary test file: `15.9.4.4-0-4.js`
  - [gh-690](https://github.com/tc39/test262/pull/690) rewrite tests for 20.2.2.8 Math.atan2, especially S15.8.2.5_A1.js
  - [ ] rewrite tests for 20.2.2.24 Math.max
  - [gh-682](https://github.com/tc39/test262/pull/682) built-ins/Number/symbol-number-coercion.js is covering parts beyond the built-in, needs cleanup
  - (ecma262) Number.isInteger steps 4 and 5 can be replaced by SameValue(number, integer), non-observable change, same behavior
  - built-ins/Date/prototype/* has some wrong info when testing for non writable props but mentioning DontEnum

## 21 Text Processing

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [ ] **Under review** [gh-711](https://github.com/tc39/test262/pull/711)
    `y` should not effect the meaning of `^`
  - [ ] **Under review** [gh-711](https://github.com/tc39/test262/pull/711)
    Special casing of RegExp prototype as "this" value in `global`,
    `ignoreCase`, `multiline`, `source`, `sticky`, and `unicode`
  - [ ] **Under review** [gh-711](https://github.com/tc39/test262/pull/711)
    [21.2.5.10 get RegExp.prototype.source](https://tc39.github.io/ecma262/#sec-get-regexp.prototype.source)
    Semantics are not tested at all
  - [ ] **Under review** [gh-711](https://github.com/tc39/test262/pull/711)
    [21.2.6.1 lastIndex](https://tc39.github.io/ecma262/#sec-lastindex)
    property enumerability; this test should be updated:
    test/built-ins/RegExp/prototype/lastIndex/S15.10.7.5_A9.js
  - [x] [gh-712](https://github.com/tc39/test262/pull/712)
    String.prototype methods: most are missing RequireCoercibleObject abrupt completions
  - [x] [gh-712](https://github.com/tc39/test262/pull/712)
    String#charAt: ToInteger(pos) operations
  - [x] [gh-712](https://github.com/tc39/test262/pull/712)
    String#charCodeAt: isNaN checks; ToInteger(pos) operations
  - [x] [gh-712](https://github.com/tc39/test262/pull/712)
    length of String instances, including prop-desc
- Notes
  - [ ] **Under review** [gh-711](https://github.com/tc39/test262/pull/711)
    `test/language/literals/regexp/u-unicode-esc-bounds.js` should be updated
    with the correct lower boundary
  - Some tests are asserting language features for obj instances of String, they are irrelevant to the String ctor.

## 22 Indexed Collections

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [ ] 22.1.3.32 Array.prototype [ @@unscopables ] - Assert all own keys
  - [ ] Array#sort
    - [ ] comparefn is not callable
    - [ ] return abrupt from comparefn
    - [ ] return abrupt from ToNumber(comparefn)
    - [ ] ToNumber(comparefn) when it returns equiv type values for 1 and -1
  - [x] [gh-707](https://github.com/tc39/test262/pull/707) [22.2.3.5 %TypedArray%.prototype.copyWithin](https://tc39.github.io/ecma262/#sec-%typedarray%.prototype.copywithin)
    preservation of bit-level encoding
  - [x] [gh-708](https://github.com/tc39/test262/pull/708) [22.2.3.6 %TypedArray%.prototype.entries](https://tc39.github.io/ecma262/#sec-%typedarray%.prototype.entries)
    Iterator's prototype is the ArrayIteratorPrototype
  - [x] [gh-708](https://github.com/tc39/test262/pull/708) [22.2.3.16 %TypedArray%.prototype.keys](https://tc39.github.io/ecma262/#sec-%typedarray%.prototype.keys)
    Iterator's prototype is the ArrayIteratorPrototype
  - [] _partially covered_ in [gh-708](https://github.com/tc39/test262/pull/708) [22.2.4.6 TypedArrayCreate](https://tc39.github.io/ecma262/#typedarray-create)
    Verification of `[[ArrayLength]]`; observable from `of`, `from`,
    `#filter`, `#map`, and `#slice`; `#subarray` will need a unique test which
    asserts that the verification does *not* take place
     - `TypedArray.of.call(function() { return new Int8Array(0); }, 1)` should not pass
     - `TypedArray.of.call(function() { return new Int8Array(2); }, 1)` should pass
  - [ ] [22.2.3.26 %TypedArray%.prototype.sort](https://tc39.github.io/ecma262/#sec-%typedarray%.prototype.sort)
    Sort order of +0 and -0 (current test is inadequate)
  - [x] [gh-708](https://github.com/tc39/test262/pull/708) [22.2.3.30 %TypedArray%.prototype.values](https://tc39.github.io/ecma262/#sec-%typedarray%.prototype.values)
    Iterator's prototype is the ArrayIteratorPrototype
  - [ ] [22.2.4.3 TypedArray ( typedArray )](https://tc39.github.io/ecma262/#typedarray-create)
    - Verify that array buffer contents are copied
    - Verify that `srcByteOffset` is preserved in new instance
  - [ ] [22.2.4.5 TypedArray ( buffer [ , byteOffset [ , length ] ] )](https://tc39.github.io/ecma262/#sec-typedarray-buffer-byteoffset-length)
    - Assert a TypeError when buffer is detached
    - Avoid false positive for tests where bufferByteLength % elementSize != 0
- Notes
  - [ ] Array#sort: the test in S15.4.4.11_A2.2_T1.js can have a better description
  - [ ] Array#sort: S15.4.4.11_A2.2_T2.js and S15.4.4.11_A2.2_T3.js are duplicates
  - [x] [gh-708](https://github.com/tc39/test262/pull/708) %TypedArray%.prototype.length: the tests named `this-is-not-object.js`
    and `this-is-not-object-strict-mode.js` should be merged into a single file
  - [x] [gh-708](https://github.com/tc39/test262/pull/708) Tests for using `call` or `apply` with static TypedArray methods do not
    need `testWithTypedArrayConstructors` and do not belong in
    `built-ins/TypedArrays/`
  - [ ] Test for `TypedArray(typedArray)` should be updated to verify that the
    array buffer contents are copied

## 23 Keyed Collection

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - (none)
- Notes
  - (none)

## 24 Structured Data

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [ ] 24.3.1.1 - Abrupt completions from abstract operations and internal
    methods
- Notes
  - (none)

## 25 Control Abstraction Objects

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    name and length properties of GeneratorFunction ctor
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    extensibility test for GeneratorFunction ctor
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    extensibility test for GeneratorFunction prototype
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    missing prop-desc tests for GeneratorFunction.prototype
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    missing prop-desc test for GeneratorFunction.prototype.prototype
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    missing tests for GeneratorFunction.prototype.constructor
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    missing tests for the length property on instances
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    GeneratorFunction: SyntaxError when parameters Contains YieldExpression
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    GeneratorFunction: `prototype` property of instance
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    Generator.prototype.next validation
    - [x] [gh-700](https://github.com/tc39/test262/pull/700)
      TypeError when this is not object (missing coverage for a few types)
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    Generator.prototype.return validation
    - [ ] TypeError when this is not object (missing coverage for a few types)
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    Generator.prototype.throws validation
    - [ ] TypeError when this is not object (missing coverage for a few types)
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    Generator#return completion value when invoked from "completed" state
  - [ ] **Under review** [gh-701](https://github.com/tc39/test262/pull/701)
    [25.4.1.3.1 Promise Reject
    Functions](https://tc39.github.io/ecma262/#sec-promise-reject-functions)
    Extend existing tests to assert return value (`undefined` in all cases)
  - [ ] **Under review** [gh-701](https://github.com/tc39/test262/pull/701)
    [25.4.1.3.2 Promise Resolve
    Functions](https://tc39.github.io/ecma262/#sec-promise-resolve-functions)
    - Tests for the `[[AlreadyResolved]]` check (`resolve-ignored-via-*.js` tests to
      match the existing `reject-ignored-via-*.js` tests)
    - Extend existing tests to assert return value (`undefined` in all cases)
  - [ ] **Under review** [gh-701](https://github.com/tc39/test262/pull/701)
    [25.4.4.1.1 Runtime Semantics:
    PerformPromiseAll](https://tc39.github.io/ecma262/#sec-performpromiseall)
    Abrupt completion from `Call(resultCapability.[[Resolve]]` (should lead to
    a rejected promise
  - [ ] **Under review** [gh-701](https://github.com/tc39/test262/pull/701)
    [25.4.4.2
    Promise.prototype](https://tc39.github.io/ecma262/#sec-promise.prototype)
    Property descritor for `Promise.prototype`
  - [ ] **Under review** [gh-701](https://github.com/tc39/test262/pull/701)
    [25.4.4.3 Promise.race](https://tc39.github.io/ecma262/#sec-promise.race)
    Tests should more strictly assert adherence to the iterator protocol--that
    IteratorClose is called when `then` returns an abrupt compleetion (we have
    a test for `resolve`), and that IteratorClose is *not* called for other
    abrupt completions (due to iteratorRecord.[[Done]] being `true`)
  - [ ] **Under review** [gh-701](https://github.com/tc39/test262/pull/701)
    [25.4.4.4
    Promise.reject](https://tc39.github.io/ecma262/#sec-promise.reject)
    - Invocation of promiseCapability.[[Reject]]
    - Abrupt completion from promiseCapability.[[Reject]]
  - [ ] **Under review** [gh-701](https://github.com/tc39/test262/pull/701)
    [25.4.4.5
    Promise.resolve](https://tc39.github.io/ecma262/#sec-promise.resolve)
    - Invocation of promiseCapability.[[Reject]] (partial coverage in `resolve-from-promise-capability.js`
    - Abrupt completion from promiseCapability.[[Reject]]
  - [ ] **Under review** [gh-701](https://github.com/tc39/test262/pull/701)
    [25.4.5.1
    Promise.prototype.catch](https://tc39.github.io/ecma262/#sec-promise.prototype.catch)
    - Non-object `this` value
    - `this` value does not define `then`
    - `this` value has a "poisoned" `then` property
    - Abrupt completion returned by `then`
- Notes
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    Improve description for GeneratorPrototype/return/from-state-executing.js
  - [x] [gh-700](https://github.com/tc39/test262/pull/700)
    Improve contents of GeneratorPrototype/return/from-state-suspended-start.js, as we can observe from the GeneratorBody along with uses of yield.
  - [ ] **Under review** [gh-701](https://github.com/tc39/test262/pull/701)
    [Promise/prototype/S25.4.5_A1.1_T1.js](https://github.com/tc39/test262/blob/91d06f50b5626214a76b5c315d88cd287913e6fc/test/built-ins/Promise/prototype/S25.4.5_A1.1_T1.js)
    does not test the semantics it describes and should be re-written
  - [ ] **Under review** [gh-701](https://github.com/tc39/test262/pull/701)
    [25.4.5Properties of the Promise Prototype
    Object](https://tc39.github.io/ecma262/#sec-properties-of-the-promise-prototype-object)
    Replace "weak" `instanceof` test with "strong" test for value of
    [[Prototype]] internal slot

## 26 Reflection

Status: review complete

- Spec bugs/editorial changes
  - (none)
- Coverage holes
  - [ ] **Under review** [gh-716](https://github.com/tc39/test262/pull/716): Proxy[[setPrototypeOf]] handler new observable order
    - If booleanTrapResult is false, return false before checking [[IsExtensible]]
      on the Proxy's target, this can be observed.
  - [ ] __in progress__: Some common steps on Proxy traps are not covered
    - [ ] if trap is undefined call target's internal (we don't check the values of this call)
    - [ ] if trap is null call target's internal
    - [ ] Abrupt completions on getting trap value
    - [ ] Abrupt completions calling target internals
    - [ ] Assert trap non-callable values throwing a TypeError (currently testing with a single value on many)
    - [ ] If a trap calls other internals, assert the order
- Notes
  - (none)
