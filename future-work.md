# Avenues for future work

At the conclusion of the 2015/2016 contract, the V8 team expressed interest in
continuing to collaborate with Bocoup. This document identifies potential
avenues for future work along these lines.

### Complete writing missing tests discovered in 2016 coverage audit

**Description** During the end of the most recent contract, we performed an
audit of Test262's coverage for the complete ES2016 specification. We
documented our findings but were unable to complete writing the necessary
tests.

**Value to V8** Additional tests will protect V8 against regressions, and they
may uncover previously-unreported implementation bugs.

**Value to web platform** Other engines will enjoy the same benefits.

**Time estimate** 1 week

### Extending meta-data for "negative" tests

**Description** Re-encode "negative" meta-data to describe the expected
"phase" of execution. Update V8's testing harness to use this for additional
validations.

**Value to V8** Existing tests can be used to validate parity between parser
and pre-parser. With a precedent set for this more expressive format, V8 will
continue to receive new tests along these lines as they are accepted in
Test262.

**Value to web platform** Other engines with architectures similar to V8 would
be also be able to test their optimization routines. Standalone JavaScript
parsers (e.g. Uglify, Shift, Esprima, and Babylon) could consume Test262 (which
would tend to increase contribution to the test suite itself).

**Time estimate** 2 weeks

### Revitalize Test262 website

**Description**

**Value to V8**

**Value to web platform**

**Time estimate**

### ~~Create a performance benchmark suite~~

**Description** [There has been interest among Node.js developers for a standard
benchmark suite.](https://github.com/nodejs/benchmarking/issues/45) The Node.js
platform layers a large number of performance-critical APIs (e.g. for file
access, process management, etc.) that are particularly relevant for
performance testing. However, the performance characteristics of ECMA262
features can also vary widely across implementations. A test suite geared
specifically towards engine efficiency and maintained by the committee would
provide an unbiased view into the relative performance of many runtimes.

It's not clear if this is really necessary, given the existence of projects
like:

- https://arewefastyet.com
- https://developers.google.com/octane/

**Value to V8**

**Value to web platform**

**Time estimate**

### Improve test coverage through automated coverage analysis of es6draft

**Description** Although the audit of the specification text uncovered many
areas of incomplete test coverage, additional perspectives are likely to
highlight still more. "es6draft" is a runtime whose source code closely
parallels the specification text. By instrumenting that runtime with code
coverage tooling, we can expect to generate a report that identifies aspects of
ECMA262 that are not currently verified by Test262.

**Value to V8** Additional tests will protect V8 against regressions, and they
may uncover previously-unreported implementation bugs.

**Value to web platform** Other engines will enjoy the same benefits.

**Time estimate** 2 weeks
