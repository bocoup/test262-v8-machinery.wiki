## Indirect improvements

- V8
  - Reports
    - [Issue 3895: Array.prototype.find incorrectly skips "holes" ](https://code.google.com/p/v8/issues/detail?id=3895&thanks=3895&ts=1424191701)
    - [Issue 3897: No distinct IteratorPrototype value](https://code.google.com/p/v8/issues/detail?id=3897&thanks=3897&ts=1424212636)
    - [Issue 3921: Block scoping tests: "Dynamic lookup from closure" inner function never runs](https://code.google.com/p/v8/issues/detail?id=3921)
    - [Issue 3932: Block scoping tests: "closure_in_for_cond" in block-for is never called](https://code.google.com/p/v8/issues/detail?id=3932)
    - [Issue 3938: const bindings in for loop: invalid assignment in next expression](https://code.google.com/p/v8/issues/detail?id=3938)
    - [Issue 3939: Invalid source strings for "Test function declarations in statement position in strict mode." tests](https://code.google.com/p/v8/issues/detail?id=3939)
    - [Issue 3944: All functions born of non-legacy function syntactic forms do not have caller and arguments properties](https://code.google.com/p/v8/issues/detail?id=3944) This bug was accidentally deleted.
    - [Issue 3945: Computed static property named prototype is read only](https://code.google.com/p/v8/issues/detail?id=3945)
    - [Issue 3946: All functions born of non-legacy function syntactic forms do not have caller and arguments properties](https://code.google.com/p/v8/issues/detail?id=3946) (refiled)
    - [Issue 3964:  Object.{getPrototypeOf, getOwnPropertyDescriptor}(non-object) throws TypeError in violation of spec](https://code.google.com/p/v8/issues/detail?id=3964&thanks=3964&ts=1426532063)
    - [Issue 3965: Object.{freeze, preventExtensions, seal}(non-object) throws TypeError in violation of spec](https://code.google.com/p/v8/issues/detail?id=3965&thanks=3965&ts=1426532446)
    - [Issue 3966:  Object.{isExtensible, isFrozen, isSealed}(non-object) throws TypeError in violation of spec](https://code.google.com/p/v8/issues/detail?id=3966&thanks=3966&ts=1426532682)
    - [Issue 3971:	Symbol may not be used as a WeakMap key](https://code.google.com/p/v8/issues/detail?id=3971&thanks=3971&ts=1426617353)
    - [ Issue 3970:	Symbol may not be used as a WeakSet entry](https://code.google.com/p/v8/issues/detail?id=3970&thanks=3970&ts=1426617323)
    - [Issue 3975: Incorrect restriction on BindingIdentifier of FunctionDeclaration](https://code.google.com/p/v8/issues/detail?id=3975&thanks=3975&ts=1426780340)
    - [Issue 3979: Generator instance's `prototype` property descriptor is incorrect](https://code.google.com/p/v8/issues/detail?id=3979)
    - [Issue 3982: Forbidden Extensions on function objects](https://code.google.com/p/v8/issues/detail?id=3982)
    - [Issue 3983: Incorrect restriction on binding identifiers of function expressions](https://code.google.com/p/v8/issues/detail?id=3983)
    - [Issue 3986: GeneratorPrototype property descriptors are incorrect](https://code.google.com/p/v8/issues/detail?id=3986)
    - [Issue 3991: %Generator% intrinsic incorrectly implemented as a function](https://code.google.com/p/v8/issues/detail?id=3991)

  - Patches
    - [fix exponentiation in harmony array-concat tests](https://chromium.googlesource.com/v8/v8.git/+/ea3f39486c37d6188706ac22081c610c9acc29db) Reported directly to V8 author Cait Potter
    - [Issue 1046963002: Remove invalid assertion ](https://codereview.chromium.org/1046963002/)
    - [Issue 1049523003: Re-write duplicated assertions](https://codereview.chromium.org/1049523003/)

- SpiderMonkey 
  - Reports
    - [Bug 1138736 - Invalid const binding reassignment in for loop's "next" expression should be TypeError, not Syntax Error](https://bugzilla.mozilla.org/show_bug.cgi?id=1138736)
    - [Bug 1145191 - Incorrect restriction on BindingIdentifier of FunctionDeclaration](https://bugzilla.mozilla.org/show_bug.cgi?id=1145191)
    - [Bug 1146532 - Incorrect interpretation of FutureReservedWords in sloppy mode](https://bugzilla.mozilla.org/show_bug.cgi?id=1146532)
    - ~~[Bug 1150184 - Incorrect application of restriction on octal escape sequences](https://bugzilla.mozilla.org/show_bug.cgi?id=1150184)~~ (invalid)

- Test262
  - Reports
    - [gh-144: ES6-specific tests with an es5id?](https://github.com/tc39/test262/issues/144)
    - [gh-150: "Test Case Names" in CONTRIBUTING.md appears out of date](https://github.com/tc39/test262/issues/150)
    - [gh-156: compareArray is wrong](https://github.com/tc39/test262/issues/156)
  - Patches
    - [gh-148: Update front matter to include eithe es5id or es6id where missing. Closes gh-144 #148](https://github.com/tc39/test262/pull/148)
    - [gh-151: Contributing: updates the Test Case Names section. Closes gh-150](https://github.com/tc39/test262/pull/151)

- ECMAScript specification
  - [Bug 4206 - 25.2.4: 'name' property omitted from GeneratorInstance](https://bugs.ecmascript.org/show_bug.cgi?id=4206)
  - [Bug 4210 - 25.1.1.3 - Incorrect parenthesis placement](https://bugs.ecmascript.org/show_bug.cgi?id=4210)
  - [Bug 4247 - Inconsistent `prototype` property descriptors](https://bugs.ecmascript.org/show_bug.cgi?id=4247)

- HTML View of the Draft
  - Patches
    - [gh-88 Fix broken references](https://github.com/jorendorff/es-spec-html/pull/88)

- OSS
  - Reports
    - [recast - gh-153: Treat comment objects as reprintable AST nodes](https://github.com/benjamn/recast/issues/153) ([reported via comment](https://github.com/benjamn/recast/pull/152#issuecomment-74110506))
    - [recast - gh-156: Computed Properties losing brackets when printed](https://github.com/benjamn/recast/issues/156)
  - Patches
    - [Sweet.js - gh-451: Recognize function declarations](https://github.com/mozilla/sweet.js/pull/451)