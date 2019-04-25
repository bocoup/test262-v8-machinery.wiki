# Additional Contributions

## V8

Type  | Link                                                           | Status
------|----------------------------------------------------------------|-------
Issue | [3895: Array.prototype.find incorrectly skips "holes"](https://code.google.com/p/v8/issues/detail?id=3895&thanks=3895&ts=1424191701) | Fixed
~~Issue~~ | ~~[3897: No distinct IteratorPrototype value](https://code.google.com/p/v8/issues/detail?id=3897&thanks=3897&ts=1424212636)~~ | Rejected (duplicate)
Issue | [3921: Block scoping tests: "Dynamic lookup from closure" inner function never runs](https://code.google.com/p/v8/issues/detail?id=3921) | Fixed
Issue | [3932: Block scoping tests: "closure_in_for_cond" in block-for is never called](https://code.google.com/p/v8/issues/detail?id=3932) | Fixed
Issue | [3938: const bindings in for loop: invalid assignment in next expression](https://code.google.com/p/v8/issues/detail?id=3938) | Fixed
Issue | [3939: Invalid source strings for "Test function declarations in statement position in strict mode." tests](https://code.google.com/p/v8/issues/detail?id=3939) | Fixed
Issue | ~~[3944: All functions born of non-legacy function syntactic forms do not have caller and arguments properties](https://code.google.com/p/v8/issues/detail?id=3944)~~ | This bug was accidentally deleted.
Issue | [3945: Computed static property named prototype is read only](https://code.google.com/p/v8/issues/detail?id=3945) | Fixed
Issue | [3946: All functions born of non-legacy function syntactic forms do not have caller and arguments properties](https://code.google.com/p/v8/issues/detail?id=3946) (refiled) | Fixed
Issue | [3964: Object.{getPrototypeOf, getOwnPropertyDescriptor}(non-object) throws TypeError in violation of spec](https://code.google.com/p/v8/issues/detail?id=3964&thanks=3964&ts=1426532063) | Fixed
Issue | [3965: Object.{freeze, preventExtensions, seal}(non-object) throws TypeError in violation of spec](https://code.google.com/p/v8/issues/detail?id=3965&thanks=3965&ts=1426532446) | Fixed
Issue | [3966:  Object.{isExtensible, isFrozen, isSealed}(non-object) throws TypeError in violation of spec](https://code.google.com/p/v8/issues/detail?id=3966&thanks=3966&ts=1426532682) | fixed
Issue | [3971: Symbol may not be used as a WeakMap key](https://code.google.com/p/v8/issues/detail?id=3971&thanks=3971&ts=1426617353) | Fixed
Issue | [3970: Symbol may not be used as a WeakSet entry](https://code.google.com/p/v8/issues/detail?id=3970&thanks=3970&ts=1426617323) | Fixed
Issue | [3975: Incorrect restriction on BindingIdentifier of FunctionDeclaration](https://code.google.com/p/v8/issues/detail?id=3975&thanks=3975&ts=1426780340) | Contested (see [ECMAScript bug 4243](https://bugs.ecmascript.org/show_bug.cgi?id=4243))
Issue | [3979: Generator instance's `prototype` property descriptor is incorrect](https://code.google.com/p/v8/issues/detail?id=3979) | Rejected (see [ECMAScript bug 4247](https://bugs.ecmascript.org/show_bug.cgi?id=4247))
Issue | [3982: Forbidden Extensions on function objects](https://code.google.com/p/v8/issues/detail?id=3982) | Fixed
Issue | [3983: Incorrect restriction on binding identifiers of function expressions](https://code.google.com/p/v8/issues/detail?id=3983) | Accepted
Issue | [3986: GeneratorPrototype property descriptors are incorrect](https://code.google.com/p/v8/issues/detail?id=3986) | Fixed (via [1051363003](https://codereview.chromium.org/1051363003/))
Issue | [3991: %Generator% intrinsic incorrectly implemented as a function](https://code.google.com/p/v8/issues/detail?id=3991) | Fixed (via [1062633002](https://codereview.chromium.org/1062633002/))
Issue | Incorrect use of logical XOR in `Array.prototype.concat` tests (no issue--reported directly to V8 contributor Cait Potter) | Fixed (via [Issue 921683006](https://codereview.chromium.org/921683006/))
Patch | [1046963002: Remove invalid assertion ](https://codereview.chromium.org/1046963002/) | Merged
Patch | [1049523003: Re-write duplicated assertions](https://codereview.chromium.org/1049523003/) | Merged
Patch | [1051363003: Correct property descriptors on GeneratorPrototype](https://codereview.chromium.org/1051363003/) | Merged
Patch | [1062633002: Re-implement %Generator% intrinsic as an object](https://codereview.chromium.org/1062633002/) | Merged
~~Issue~~ | ~~[4008: Duplicate Class Definition names produce a TypeError, not SyntaxError](https://code.google.com/p/v8/issues/detail?id=4008)~~ | Invalid
Issue | [4009: Class Definition Evaluation: if heritage is generator throw TypeError](https://code.google.com/p/v8/issues/detail?id=4009) | Fixed
Issue | [4010: Harmony sloppy classes uses wrong error on duplicate declarations](https://code.google.com/p/v8/issues/detail?id=4010) | Fixed *
Issue | [4018: Arrow Function used as callbackfn to forEach with explicit thisArg allowed overridden "this"](https://code.google.com/p/v8/issues/detail?id=4018) | Fixed
Issue | [4030: SuperCall from within ArrowFunction defined in Constructor should produce a ReferenceError](https://code.google.com/p/v8/issues/detail?id=4030) | Fixed
Issue | [4031: Allow SuperProperty reference from within ArrowFunction](https://code.google.com/p/v8/issues/detail?id=4031) | Fixed
~~Issue~~ | ~~[4051: Set.length is 0, not 1](https://code.google.com/p/v8/issues/detail?id=4051)~~ | Closed as dup
Issue | [4140: Generator method `prototype` property incorrectly defined as non-writable](https://code.google.com/p/v8/issues/detail?id=4140) | Fixed (via [1153633003](https://codereview.chromium.org/1153633003))
Patch | [1153633003: [es6] Define generator prototype as writable prop](https://codereview.chromium.org/1153633003/) | Merged
Issue | [4183: Tagged template incorrectly restricted from CallExpressions](https://code.google.com/p/v8/issues/detail?id=4183) | Fixed
~~Issue~~ | ~~[4185: Invalid Identifiers Incorrectly Permitted](https://code.google.com/p/v8/issues/detail?id=4185)~~ | Closed as dup
Issue | [4197: Incorrect error type thrown when attempting to create cyclic prototype hierarchies](https://code.google.com/p/v8/issues/detail?id=4197) | Fixed
Issue | [4270 - new Map(iterable) should close the argument iterator after a value is not Object error.](https://code.google.com/p/v8/issues/detail?id=4270) | Closed as dup
Issue | [4302 - String.prototype.normalize throws RangeError if argument is null](https://code.google.com/p/v8/issues/detail?id=4302) | Fixed
Issue | [4303 - String.prototype.normalize.length is 0](https://code.google.com/p/v8/issues/detail?id=4303) | Confirmed
Issue | [4304 - String.prototype.normalize should return abrupt completion from ToString(this) (object or Symbol)](https://code.google.com/p/v8/issues/detail?id=4304) | Accepted
Issue | [4311 - Array.prototype[Symbol.iterator].name == 'values'](https://code.google.com/p/v8/issues/detail?id=4311) | Fixed
Issue | [Expression incorrectly allowed in `for..of` head's AssignmentExpression position](https://bugs.chromium.org/p/v8/issues/detail?id=4692) | Fixed
Patch | [1602823003: [parser] Disallow Expression in for..of statements](https://codereview.chromium.org/1602823003/) | Merged
Issue | [4759 - Rest element does not accept valid user-defined iterables](https://bugs.chromium.org/p/v8/issues/detail?id=4759) | Fixed
~~Patch~~ | ~~[1704533002: Support rest element pattern with user-defined iterable](https://codereview.chromium.org/1704533002/)~~ | Closed in favor of alternate patch
Issue | [4767 - Keyword Incorrectly Permitted in Module Code](https://bugs.chromium.org/p/v8/issues/detail?id=4767) | Fixed (see below)
Patch | [1723313002 - [parser] Enforce module-specific identifier restriction](https://codereview.chromium.org/1723313002) | Merged
Issue | [4973 - NonOctalDecimalIntegerLiteral incorrectly permitted in strict mode code](https://bugs.chromium.org/p/v8/issues/detail?id=4973) | Contested
Issue | [4988 - ArraySpeciesCreate does not convert negative zero](https://bugs.chromium.org/p/v8/issues/detail?id=4988) | Fixed (see below)
Patch | [1950073002 - Convert negative zero in ArraySpeciesCreate](https://codereview.chromium.org/1950073002/) | Merged
Issue | [4996 - NaN value canonicalized inconsistently](https://bugs.chromium.org/p/v8/issues/detail?id=4996) | Confirmed
Issue | [5011 - Incorrect intrinsic default prototype for generator functions](https://bugs.chromium.org/p/v8/issues/detail?id=5011) | Fixed
Issue | [5045 - HTML comments are enabled in module code (violating spec)](https://bugs.chromium.org/p/v8/issues/detail?id=5045) | Confirmed
Patch | [2009963002 [modules] Disable HTML-like comments](https://codereview.chromium.org/2009963002/) | Under review
Issue | [5064 - Preparser does not restrict duplicate parameters in arrow functions](https://bugs.chromium.org/p/v8/issues/detail?id=5064) | Confirmed
Issue | [5090 - Inaccurate error message](https://bugs.chromium.org/p/v8/issues/detail?id=5090) | Unconfirmed
Issue | [5131 - Abrupt completions from delegating yield are not honored](https://bugs.chromium.org/p/v8/issues/detail?id=5131) | Confirmed
Issue | [5132 - Protocol violation incorrectly completes normally](https://bugs.chromium.org/p/v8/issues/detail?id=5132) | Confirmed
Issue | [5181 - DCHECK fails when Proxy target has a null prototype](https://bugs.chromium.org/p/v8/issues/detail?id=5181) | Unconfirmed
Issue | [6944 - new BigInt(number) Fatal error](https://bugs.chromium.org/p/v8/issues/detail?id=6944) | Fixed
Issue | [6950 - BigInt(0n) returns undefined](https://bugs.chromium.org/p/v8/issues/detail?id=6950) | Fixed
Issue | [7874 - Respect OrdinaryOwnPropertyKeys order](https://bugs.chromium.org/p/v8/issues/detail?id=7874) Filed as a result of [test coverage improvements](https://github.com/tc39/test262/pull/1580) | Confirmed


\* Erik filed this after we discovered the bug while writing `test/language/block-scope/syntax/early-errors/class-definition-evaluation-scriptbody-duplicate-binding.js`

## SpiderMonkey

Type  | Link                                                           | Status
------|----------------------------------------------------------------|-------
Issue | [1138736 - Invalid const binding reassignment in for loop's "next" expression should be TypeError, not Syntax Error](https://bugzilla.mozilla.org/show_bug.cgi?id=1138736) | Resolved (fixed at [1215341](https://bugzilla.mozilla.org/show_bug.cgi?id=1215341))
Issue | [1145191 - Incorrect restriction on BindingIdentifier of FunctionDeclaration](https://bugzilla.mozilla.org/show_bug.cgi?id=1145191) | Contested (see [ECMAScript bug 4243](https://bugs.ecmascript.org/show_bug.cgi?id=4243))
Issue | [1146532 - Incorrect interpretation of FutureReservedWords in sloppy mode](https://bugzilla.mozilla.org/show_bug.cgi?id=1146532) | New
~~Issue~~ | ~~[1150184 - Incorrect application of restriction on octal escape sequences](https://bugzilla.mozilla.org/show_bug.cgi?id=1150184)~~ | Rejected (invalid)
Issue | [1155900 - TypeError not thrown for invalid ObjectAssignmentPattern](https://bugzilla.mozilla.org/show_bug.cgi?id=1155900) | Resolved fixed
~~Issue~~ | ~~[1157419 - Elision following AssignmentRestElement should not be permitted](https://bugzilla.mozilla.org/show_bug.cgi?id=1157419)~~ | Rejected (duplicate)
~~Issue~~ | ~~[1157774 - Set.prototype.forEach default "this" should be undefined, not global object](https://bugzilla.mozilla.org/show_bug.cgi?id=1157774)~~ | Invalid \*\*
Issue | [1166950 - Generator methods incorrectly restricted from use as constructors](https://bugzilla.mozilla.org/show_bug.cgi?id=1166950) | Resolved fixed
Issue | [1180286 - iterates after Proxy enumerate trap returning a done iterator iterface](https://bugzilla.mozilla.org/show_bug.cgi?id=1180286) | New
Issue | [1180290 - Set and Map prototype.size accessor get function name should return `get size`](https://bugzilla.mozilla.org/show_bug.cgi?id=1180290) | Resolved fixed
~~Issue~~ | ~~[1180294 - Map/Set/WeakMap/WeakSet should throw a TypeError when called without a new target](https://bugzilla.mozilla.org/show_bug.cgi?id=1180294)~~ | Closed as dup \*\*\*
Issue | [1180306 - new Map(iterable) should close the argument iterator after a value is not Object error](https://bugzilla.mozilla.org/show_bug.cgi?id=1180306) | New
Issue | [1187502 - Function parameters are incorrectly initialized prior to binding](https://bugzilla.mozilla.org/show_bug.cgi?id=1187502) | New
Issue | [1271646 - NaN value canonicalized inconsistently](https://bugzilla.mozilla.org/show_bug.cgi?id=1271646) | New

\*\* See bug for further details

\*\*\* Closed as duplicated. Although, the remaining issue got extended from Set only to Set, Map and WeakMap.


## ChakraCore

Type  | Link                                                           | Status
------|----------------------------------------------------------------|-------
Issue | [Dynamic Imports: import() must produce a SyntaxError #5270](https://github.com/Microsoft/ChakraCore/issues/5270) NOTE: This may be related to the -ESModule flag | Closed
Issue | [Test262/eshost runtime feature request: -module flag for ch #5274](https://github.com/Microsoft/ChakraCore/issues/5274) | Filed
Issue | [Atomics.wake(...) always returns 0 on non-win32 platforms #5368
](https://github.com/Microsoft/ChakraCore/issues/5368) | Filed

## Test262

Type  | Link                                                           | Status
------|----------------------------------------------------------------|-------
Issue | [gh-144: ES6-specific tests with an es5id?](https://github.com/tc39/test262/issues/144) | Fixed
Issue | [gh-150: "Test Case Names" in CONTRIBUTING.md appears out of date](https://github.com/tc39/test262/issues/150) | Fixed
Issue | [gh-156: compareArray is wrong](https://github.com/tc39/test262/issues/156) | Fixed
Patch | [gh-148: Update front matter to include eithe es5id or es6id where missing. Closes gh-144 #148](https://github.com/tc39/test262/pull/148) | Merged
Patch | [gh-151: Contributing: updates the Test Case Names section. Closes gh-150](https://github.com/tc39/test262/pull/151) | Merged

## ECMAScript specification

Type  | Link                                                           | Status
------|----------------------------------------------------------------|-------
Issue | [4206 - 25.2.4: 'name' property omitted from GeneratorInstance](https://bugs.ecmascript.org/show_bug.cgi?id=4206) | Fixed
Issue | [4210 - 25.1.1.3 - Incorrect parenthesis placement](https://bugs.ecmascript.org/show_bug.cgi?id=4210) | Fixed
Issue | [4247 - Inconsistent `prototype` property descriptors](https://bugs.ecmascript.org/show_bug.cgi?id=4247) | Fixed
Issue | [4277 - 14.2.16: Misleading non-normative note](https://bugs.ecmascript.org/show_bug.cgi?id=4277) | Filed
Issue | [4315 - Extend Object.is to reject suspicious invocation patterns](https://bugs.ecmascript.org/show_bug.cgi?id=4315) | Filed
Issue | [4316 - 12.14.5 - Omitted Productions](https://bugs.ecmascript.org/show_bug.cgi?id=4316) | Filed
~~Issue~~ | ~~[4334 - Abrupt completion discarded in native collection constructors](https://bugs.ecmascript.org/show_bug.cgi?id=4334)~~ | Rejected (invalid)
Issue | [4380 - 9.5.5 \[\[GetOwnProperty\]\] (P): Unnecessary call to ToBoolean](https://bugs.ecmascript.org/show_bug.cgi?id=4380) | Fixed
Issue | [4386 - Incorrect reference to internal value](https://bugs.ecmascript.org/show_bug.cgi?id=4386) | Fixed
Issue | [4391 - 19.1.2.1 Object.assign unnecessary step](https://bugs.ecmascript.org/show_bug.cgi?id=4391) | Fixed
Issue | [4425 - 21.1.3.18 Typo: "searchStr" vs "searchString"](https://bugs.ecmascript.org/show_bug.cgi?id=4425) | Filed
Issue | [4434 - 21.2.5.11 RegExp.prototype [ @@split ]: Missing Boundary Check](https://bugs.ecmascript.org/show_bug.cgi?id=4434) | Filed
~~Issue~~ | ~~[gh-299: Possibly-unreachable specification text](https://github.com/tc39/ecma262/issues/299)~~ | Duplicate
~~Patch~~ | ~~[gh-304: Correct argument in invocation of UpdateEmpty](https://github.com/tc39/ecma262/pull/304) | Invalid
Issue | [gh-305: %TypedArray% constructor calling super](https://github.com/tc39/ecma262/issues/305) | Fixed
Patch | [gh-306: Fix TypedArray constructor name definition](https://github.com/tc39/ecma262/pull/306) | Merged
Patch | [gh-313: %TypedArray% constructor simplification](https://github.com/tc39/ecma262/pull/313) | Merged
~~Patch~~ | ~~[gh-319: Standardize a RangeError for call stack overflow](https://github.com/tc39/ecma262/pull/319)~~ | Won't fix
Patch | [gh-336: Replaced unused variables with Perform keyword](https://github.com/tc39/ecma262/pull/336) | Merged
~~Patch~~ | ~~[gh-337: Remove detached buffer](https://github.com/tc39/ecma262/pull/337)~~ | Invalid
~~Patch~~ | ~~[gh-349: Fix TypedArrays.prototype.constructor reference](https://github.com/tc39/ecma262/pull/349)~~ | Invalid
Patch | [gh-399: [editorial] Rename "Bound Function Exotic Object"](https://github.com/tc39/ecma262/pull/399) | Merged
Patch | [gh-405: Normative: account for possible abrupt completion](https://github.com/tc39/ecma262/pull/405) | Merged
Patch | [gh-408: Editorial: Correct typo](https://github.com/tc39/ecma262/pull/408) | Merged
Patch | [gh-409: Change grammar for positive integer assertions](https://github.com/tc39/ecma262/pull/409) | Merged
Patch | [gh-410: Normalize TypedArray, ArrayBuffer and DataView constructors](https://github.com/tc39/ecma262/pull/410) | Under review
Patch | [gh-411: Remove interoperability between TypedArrays and DataView instances](https://github.com/tc39/ecma262/pull/411) | Merged
Patch | ~~[gh-412: Remove unnecessary step on %ArrayIteratorPrototype%.next](https://github.com/tc39/ecma262/pull/412)~~ | Won't fix
~~Patch~~ | ~~[gh-417: Editorial: Fully Specify ModuleRequests](https://github.com/tc39/ecma262/pull/417)~~ | Invalid
Patch | [gh-456: [editorial] Remove unreachable branch](https://github.com/tc39/ecma262/pull/456) | Merged
Patch | [gh-460: [normative] Limit application of Annex B extension](https://github.com/tc39/ecma262/pull/460) | Merged
Patch | [gh-465: Add missing ! on Integer Indexed's [[DefineOwnProperty]] step](https://github.com/tc39/ecma262/pull/465) | Merged
Patch | [gh-466: Remove unnecessary step on Integer Indexed's [[DefineOwnProperty]]](https://github.com/tc39/ecma262/pull/466) | Merged
Patch | [gh-476: [editorial] Assert normal completion value](https://github.com/tc39/ecma262/pull/476) | Merged
Patch | [gh-485: [normative] Prevent module binding "rescuing"](https://github.com/tc39/ecma262/pull/485) | Merged (indirectly)
Patch | [gh-488: [editorial] Document invariant more consistently](https://github.com/tc39/ecma262/pull/488) | Merged
Patch | [gh-490: [editorial] Remove unreachable method](https://github.com/tc39/ecma262/pull/490) | Merged (indirectly)
Patch | [gh-505: [editorial] Insert omitted parameter](https://github.com/tc39/ecma262/pull/505) | Merged
Patch | [gh-507: [editorial] Assert normal completion value](https://github.com/tc39/ecma262/pull/507) | Merged
Patch | [gh-510: [editorial] Specify order of module namespace keys](https://github.com/tc39/ecma262/pull/510) | Merged
Issue | [gh-524: Missing UpdateExpression](https://github.com/tc39/ecma262/issues/524) | Fixed
Patch | [gh-542: [editorial] Document algorithm modification](https://github.com/tc39/ecma262/pull/542) | Merged
~~Patch~~ | ~~[gh-547: [normative] Promote consistent scoping for classes](https://github.com/tc39/ecma262/pull/547)~~ | Invalid
Patch | [gh-553: TypedArrays slice set operation does not throw](https://github.com/tc39/ecma262/pull/553) | Merged
Patch | [gh-557: Fix binary32/64 NaN formats in SetValueInBuffer](https://github.com/tc39/ecma262/pull/557) | Merged
Patch | [gh-558: Editorial: Optimize _if_ order in TypedArray#set](https://github.com/tc39/ecma262/pull/558) | Merged
Patch | [gh-559: [normative] Specify char case of `escape` output](https://github.com/tc39/ecma262/pull/559) | Merged
Patch | [gh-563: [editorial] Remove tautological condition](https://github.com/tc39/ecma262/pull/563) | Merged
Patch | [gh-565: Normative: Return this on %TypedArray%.prototype.set](https://github.com/tc39/ecma262/pull/565) | Won't fix
Patch | [gh-576: [editorial] Correct typos](https://github.com/tc39/ecma262/pull/576) | Under review
Patch | [gh-579: [editorial] Assert normal completion value](https://github.com/tc39/ecma262/pull/579) | Under review
Issue | [proposal-async-iteration: [normative] One more modified function: FunctionAllocate](https://github.com/tc39/proposal-async-iteration/issues/124) | Under review
Issue | [proposal-bigint: [normative] Additional clarification re: new and super ](https://github.com/tc39/proposal-bigint/pull/145) | Open
Issue | [Editorial: Remove unnecessary steps](https://github.com/tc39/ecma262/pull/1516) | Open




## HTML View of the Draft

Type  | Link                                                           | Status
------|----------------------------------------------------------------|-------
Patch | [gh-88 Fix broken references](https://github.com/jorendorff/es-spec-html/pull/88) | Open

## Miscellaneous Open Source Projects

Type  | Link                                                           | Status
------|----------------------------------------------------------------|-------
Issue | [recast - gh-153: Treat comment objects as reprintable AST nodes](https://github.com/benjamn/recast/issues/153) ([reported via comment](https://github.com/benjamn/recast/pull/152#issuecomment-74110506)) | Fixed
Issue | [recast - gh-156: Computed Properties losing brackets when printed](https://github.com/benjamn/recast/issues/156) | Fixed
Patch | [Sweet.js - gh-451: Recognize function declarations](https://github.com/mozilla/sweet.js/pull/451) | Open
Issue | [es6draft - gh-8: Promise.resolve does not honor `constructor` property](https://github.com/anba/es6draft/issues/8) | Fixed
Issue | [joyent / node - gh-25659 VM: Breaking Change in 0.12](https://github.com/joyent/node/issues/25659) | Open
Patch | [bterlson / test262-harness - gh-39: Avoid errors in inter-process test transmission](https://github.com/bterlson/test262-harness/pull/39) | Open
~~Issue~~ | ~~[es6draft - gh-9: Function `name` property incorrectly derived from description-less Symbol](https://github.com/anba/es6draft/issues/9)~~ | Invalid
Issue | [es6draft - gh-11: Misbehaving RegExp-likes can crash the VM](https://github.com/anba/es6draft/issues/11) | Open
Issue | [es6draft - gh-12: Incorrect Function Length](https://github.com/anba/es6draft/issues/12) | Open


## HTML View of the Draft

Type  | Link                                                           | Status
------|----------------------------------------------------------------|-------
Bug | [[css-typed-om] 6.3. CSSUnitValue Serialization unit string bug #761](https://github.com/w3c/css-houdini-drafts/issues/761) (This was discovered while reviewing Numeric Literal Separator vs Extension Literal proposal | Open
