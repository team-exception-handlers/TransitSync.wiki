# Library Comparisons

Every external library added to `requirements*.txt` or `web/package.json` is compared here against at least two named alternatives before it is added. The [Infrastructure and Tools](Infrastructure-and-Tools) page lists what we use; this page records why we chose it.

## Front end

### Front end test coverage: chose @vitest/coverage-v8 5.1.0

**Need:** SonarQube Cloud counted every line in `web/` as untested because CI never sent it a coverage report for the front end. That pulled new code coverage down to 61.9%, below the 80% the quality gate requires. We need a tool that measures which lines the existing Vitest tests run and writes the result as an lcov file that Sonar can read.

Terms used below:
- **Code coverage:** the share of source lines (or branches, such as each side of an `if`) that run at least once while the tests run
- **lcov:** a plain text coverage report format that SonarQube and most CI tools read
- **V8:** the JavaScript engine inside Node.js and Chrome. It can count which code ran by itself, with no changes to our code
- **Instrumentation:** rewriting the source before the tests run, adding a counter to every line and branch so the tool knows what ran

| Option | Pros | Cons | Licence | Maintained (last release) | Fit for TransitSync |
|---|---|---|---|---|---|
| @vitest/coverage-v8 | Official Vitest plugin, enabled with `--coverage`. Uses V8's own counters, so no instrumentation step and almost no slowdown. Writes lcov, text and HTML reports. Since Vitest 4 it maps results back to the source with AST analysis, so line results match Istanbul's | Only works on V8-based runtimes (Node, Chromium). Branch counts can differ slightly from Istanbul on unusual code | MIT | Yes (5.1.0, 2026-11-02) | Good. Our tests run in Node with jsdom, which is V8. Released together with our Vitest 5.1.0 |
| @vitest/coverage-istanbul | Official Vitest plugin. Istanbul is the long-standing standard and works on any JavaScript runtime. Very precise branch counting | Instruments every file before the tests run, which makes the test run slower and uses more memory. Adds Babel-based instrumentation dependencies | MIT | Yes (5.1.0, 2026-11-02) | Works, but we pay the instrumentation cost for runtime support (Firefox, WebKit, Bun) we do not need |
| c8 | Standalone V8 coverage command line tool. Works with any test runner | Not built into Vitest: it wraps the whole `vitest` process, its settings live outside `vite.config.ts` and it cannot use Vitest's source remapping | ISC | Yes (12.0.0, 2026-07-14) | Weak. Adds a second tool for a job Vitest already does through its own plugin |

**Decision:** @vitest/coverage-v8 5.1.0.

**Rationale:**
- **Integration:** an official Vitest plugin, set up in the `test.coverage` section of `web/vite.config.ts` and run with `npm run test:coverage`. No separate tool or config file
- **Speed:** no instrumentation step, so the CI job stays fast. Istanbul would rewrite every file in `web/src` on each run
- **Accuracy:** line coverage, which is what the Sonar gate measures, matches Istanbul's. The small branch count differences do not affect the gate
- **Runtime support:** we only run tests in Node, so Istanbul's support for other runtimes brings nothing
- **Version compatibility:** its peer dependency requires exactly the same Vitest version, so npm refuses to install a mismatched pair. Upgrade it together with `vitest`
- **Licence:** MIT, like the rest of our front end dependencies
- **Dev only:** it is a dev dependency, so it never ships in the built site or the nginx image

**Added in:** [#351](https://github.com/team-exception-handlers/TransitSync/pull/351)
