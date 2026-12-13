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


### Data visualization library: chose Recharts 3.11.0

**Need:** TransitSync needs charts to present passenger delay over time and compare the outcomes of holding and not holding trains. The charts must integrate with React, display time-series data, provide axes and tooltips, and support markers for events such as train holds and operating-mode changes.

| Option | Pros | Cons | Licence | Maintained (last release) | Fit for TransitSync |
|---|---|---|---|---|---|
| Recharts | React-based charting library with declarative components. Provides built-in axes, tooltips, lines, reference lines, and responsive containers. Integrates directly with React components | Less flexible than lower-level visualization libraries for highly customized rendering. Some chart-specific behaviour requires custom components | MIT | Yes (3.11.0 used by the project) | Good. Provides the chart components needed for the delay and comparison views without requiring custom SVG rendering |
| D3.js | Powerful low-level visualization library with detailed control over SVG, Canvas, scales, and transitions. Suitable for highly customized visualizations | Requires more implementation code for axes, tooltips, legends, and chart interactions. Does not provide the same ready-made React chart components | ISC | Yes | Capable, but more complex than necessary for the current charts |
| Chart.js | Provides ready-made charts, responsive rendering, axes, tooltips, and datasets. Has a relatively simple API | Its React integration requires an additional wrapper such as `react-chartjs-2`. Less directly aligned with the project's React component-based chart implementation | MIT | Yes | Viable, but Recharts provides a more direct React component model for the current requirements |

**Decision:** Recharts, currently resolved to version 3.11.0.

**Rationale:**
- **React integration:** Recharts provides chart elements as React components, fitting the existing frontend architecture.
- **Built-in components:** The project uses `LineChart`, `Line`, `XAxis`, `YAxis`, `Tooltip`, `ReferenceLine`, and `ResponsiveContainer`.
- **Passenger delay visualization:** `delay-chart.tsx` displays average passenger delay over time, passenger counts, and markers for train holds and mode switches.
- **Scenario comparison:** `comparison-chart.tsx` compares transfer delay for holding and no-holding strategies using separate line series.
- **Responsive layout:** `ResponsiveContainer` allows the charts to adapt to their available container size.
- **Maintainability:** The team can implement the required charts without maintaining a separate custom SVG visualization system.

## Simulation and numerical computation

### Backend programming language: chose Python 3.12+

**Need:** TransitSync requires a backend language for its discrete-event simulation engine, train and passenger modelling, operating-rule logic, and numerical prediction calculations. The language must support scientific computing while remaining understandable and maintainable for the team.

| Option | Pros | Cons | Licence | Maintained (last release) | Fit for TransitSync |
|---|---|---|---|---|---|
| Python | Extensive scientific computing ecosystem, including NumPy and Numba. Readable syntax makes simulation logic and operating rules easier to implement and review. Integrates directly with FastAPI for the backend API | Some operations can be slower than compiled languages when implemented as ordinary Python loops. Performance-critical sections may require optimization | PSF License | Yes (3.12+ used by the project) | Good. Supports the simulation engine, numerical calculations, and API within one backend language |
| Java | Statically typed, object-oriented language with strong performance, mature tooling, and concurrency support. Suitable for large simulation systems | More verbose than Python for mathematical and experimental code. Scientific computing workflow is less direct for this project's NumPy-based calculations | GPL-2.0 with Classpath Exception (OpenJDK) | Yes | Viable, but would require a different numerical computing stack and would not provide the same direct integration with the existing Python libraries |
| C++ | Compiled language with high performance and fine-grained memory control. Suitable for computationally intensive simulation workloads | More complex memory management and development. Slower to develop and maintain for a project with frequently changing simulation rules and parameters | Varies by implementation; GCC uses GPL-3.0 with Runtime Library Exception | Yes | Potentially faster for low-level simulation kernels, but unnecessary for the current project and would increase implementation complexity |
| JavaScript / TypeScript (Node.js) | Uses the same language family as the frontend, allowing shared types and potentially shared validation logic. Suitable for asynchronous APIs | Less direct access to the Python scientific computing ecosystem used by the project. Numerical simulation and compiled array operations would require a different set of libraries | MIT (Node.js) | Yes | Suitable for web applications, but Python provides a better fit for the project's numerical and scientific computing requirements |

**Decision:** Python 3.12+.

**Rationale:**
- **Scientific computing:** NumPy provides array-based numerical operations, while Numba compiles selected numerical functions for faster execution.
- **Simulation development:** Python's readable syntax makes it easier to implement and test train movements, passenger transfers, event scheduling, and operating rules.
- **Backend integration:** FastAPI and Pydantic provide the API and input-validation layers without requiring a second backend language.
- **Maintainability:** The team can develop and modify simulation logic without the additional complexity of a lower-level compiled language.
- **Existing implementation:** The simulation engine and backend API are already implemented in Python, making a language change unnecessary.


### Numerical compilation: chose Numba 0.68.1

**Need:** The simulation performs numerical train-prediction calculations that can be repeated many times during a run. We need to improve the execution speed of these calculations without rewriting the simulation engine in a lower-level language or changing the numerical results.

| Option | Pros | Cons | Licence | Maintained (last release) | Fit for TransitSync |
|---|---|---|---|---|---|
| Numba | Compiles supported Python numerical functions into machine code using LLVM. Works directly with NumPy arrays and allows selected functions to be optimized with minimal changes to their Python implementation | Compilation adds an initial startup cost. Only supported Python and NumPy operations can be compiled. Not every function benefits from JIT compilation | BSD-2-Clause | Yes (0.68.1 used by the project) | Good. Compiles the train prediction kernel while allowing the rest of the simulation to remain in Python |
| Cython | Compiles Python-like code into C extensions. Offers more control over static types and low-level optimization | Requires additional type declarations and a compilation/build process. More code changes are needed compared with decorating an existing numerical function | Apache-2.0 | Yes | Could improve performance, but introduces more implementation and build complexity than currently needed |
| Pure NumPy | Uses optimized numerical operations implemented in compiled code. Avoids an additional JIT compilation dependency | Array operations may not efficiently express every step of the prediction algorithm. Some calculations still require loops or intermediate arrays | BSD-3-Clause | Yes | Already used for numerical arrays, but does not replace the need to compile the repeated prediction loop |

**Decision:** Numba 0.68.1, used alongside NumPy.

**Rationale:**
- **Targeted optimization:** Numba is applied to the `train_values` function in `simulator/control/compiled_prediction.py` using `@njit`.
- **Limited code changes:** The prediction calculation remains expressed in Python rather than being rewritten in C or C++.
- **NumPy integration:** The compiled function accepts and returns NumPy arrays, fitting the existing numerical workflow.
- **Compilation overhead:** The Dockerfile calls `warmup()` during image creation to compile the kernel ahead of execution. If the deployed machine has different CPU features, Numba may need to compile it again at runtime.
- **Scope:** Numba is used for the performance-sensitive prediction kernel rather than being applied to the entire simulation engine.


## Security

### Dependency vulnerability scanning: chose pip-audit 2.10.1 and npm audit

**Need:** The Release 1 feedback found no dependency or security scanning in CI. We need a check that fails a pull request when a Python or npm package we install has a known vulnerability. It must read our hashed `requirements.lock`, run in GitHub Actions without an account or a secret, and be free for a public student project.

Terms used below:
- **Vulnerability advisory:** a public notice that some versions of a package have a security bug, usually naming the version that fixes it
- **Advisory database:** a collection of advisories that a scanner checks our package versions against

| Option | Pros | Cons | Licence | Maintained (last release) | Fit for TransitSync |
|---|---|---|---|---|---|
| pip-audit | Maintained under the Python Packaging Authority; created by Trail of Bits with support from Google. Reads requirements files, including hashed ones (`--require-hashes`, `--disable-pip`), so it audits `requirements.lock` exactly as the Docker image installs it. Uses the Python Packaging Advisory Database through PyPI, or OSV. No account needed | Python only, so the front end needs a second tool | Apache-2.0 | Yes (2.10.1, 2026-06-10) | Good. Pinned in `requirements-dev.txt` and installed with pip, like our other tools |
| Safety | Long-standing Python scanner with its own curated database | Version 3 asks for an account login before it scans. The free plan "is limited to a single user and is not recommended for commercial purposes", and the full database needs a paid plan | MIT (the tool) | Yes (3.8.1, 2026-05-29) | Poor. A login in CI means a shared team secret, and the free data is limited |
| OSV-Scanner | One Google tool for both Python (`requirements.txt`) and npm (`package-lock.json`), using the OSV database, with an official GitHub Action | A separate Go program for the team to install and learn, when npm already includes `npm audit` | Apache-2.0 | Yes (v2.7.1) | Works, but adds a tool where pip-audit and npm's built-in audit already cover the same files |

For the front end, `npm audit` is part of npm, which the project already uses. `npm audit --package-lock-only` reads `web/package-lock.json` without installing anything, and `--audit-level=high` sets the lowest severity that fails the check. It adds no dependency.

**Decision:** pip-audit 2.10.1 for Python, pinned in `requirements-dev.txt`, and `npm audit` for the front end. Both run in `.github/workflows/security.yml` on every pull request, every push to `main` and once a week. Dependabot (`.github/dependabot.yml`) opens the pull requests that update dependencies.

**Rationale:**
- **No account or secret:** both run on a public repository without a login; Safety would need one
- **Hashed lock:** pip-audit checks `requirements.lock` with its hashes, so it audits exactly the packages in the Docker image
- **No new tool for npm:** `npm audit` comes with npm
- **Licence:** pip-audit is Apache-2.0, compatible with the project
- **Dev only:** pip-audit is never installed in the Docker image
- **First run:** pip-audit found no known vulnerabilities in either requirements file. npm audit found 10 in development tools (1 critical in `cross-spawn`, 9 moderate in ESLint, typescript-eslint and minimatch); all were fixed within our existing version ranges in the same pull request

**Added in:** [#484](https://github.com/team-exception-handlers/TransitSync/pull/484)

## Build and deployment

### Locked Python dependencies for the Docker image: chose pip-tools 7.6.2

**Need:** SonarQube Cloud rule `docker:S8544` flagged the root `Dockerfile` because it installed from `requirements.txt`, which pins only our 6 direct packages. The 12 packages those depend on (such as `starlette`, `anyio` and `pydantic-core`) were whatever was newest on the day the image was built, and nothing checked that the downloaded files were the expected ones. We need a lock file that pins every package, direct and transitive, with the hash of each file, and that works for both the x86 CI runners and ARM laptops.

Terms used below:
- **Transitive dependency:** a package we never import ourselves, pulled in because one of our packages needs it
- **Lock file:** a generated list of the exact version of every package to install, including transitive ones
- **Hash:** a fingerprint (SHA-256) of a downloaded file. With `pip install --require-hashes`, pip refuses any file whose fingerprint does not match the lock, so a tampered or swapped package cannot be installed
- **Wheel:** a prebuilt package file. Packages with compiled code, such as `numpy`, publish a different wheel for each operating system and processor

| Option | Pros | Cons | Licence | Maintained (last release) | Fit for TransitSync |
|---|---|---|---|---|---|
| pip-tools (`pip-compile`) | Writes a normal requirements file that plain `pip install --require-hashes` reads. `--generate-hashes` records the hash of every published file for each version, so one lock works on every platform. Small, pip-based tool that fits our pip and `requirements*.txt` workflow | Resolves markers for the Python version it runs on, so the lock must be generated with Python 3.12 (our `.venv` and CI both are). One more dev dependency | BSD-3-Clause | Yes (7.7.0, 2026-11-16; we pin 7.6.2 from 2026-10-07) | Good. No change to how anyone installs packages; only the Dockerfile reads the lock |
| pip's built-in `pip lock` | Already installed, no new dependency. Writes the standard `pylock.toml` format (PEP 751), which `pip install -r` can read | Records only the wheel for the machine that ran it. A lock made on a Mac holds macOS `numpy` wheels, so the Linux Docker build fails. We would need one lock per platform | MIT (part of pip) | Yes (pip 26.3) | Poor today. Tested: the lock only contained `macosx_14_0_arm64` wheels |
| uv (`uv pip compile --universal --generate-hashes`) | Very fast. `--universal` writes one lock valid for every platform and Python version | A large new tool (a Rust binary) that overlaps with pip, venv and pip-tools. The team installs with pip, and the generic skills already note that we do not use uv | MIT OR Apache-2.0 | Yes (0.13.8, 2026-11-12) | Works, but adds a second package manager for one file |
| Poetry | Full project manager with its own `poetry.lock` | Replaces `requirements*.txt` with `pyproject.toml` sections and its own install command; the Dockerfile would need Poetry installed or an export step | MIT | Yes (2.5.1, 2026-09-20) | Poor. Far bigger change than the problem needs |

**Decision:** pip-tools 7.6.2, in `requirements-dev.txt`.

**Rationale:**
- **Cross-platform:** the hashes cover every published file of each pinned version, so one lock builds on x86 CI and ARM Macs. Tested by building the image for both `linux/amd64` and `linux/arm64`
- **Fits the workflow:** output is a requirements file, so the Dockerfile still uses plain `pip install`. Developers keep editing `requirements.txt` and run one command to update `requirements.lock`
- **Reproducible:** regenerating on Linux and on macOS with Python 3.12 gives a byte-identical lock, which lets CI fail when `requirements.txt` changes without the lock
- **Release age:** 7.7.0 came out the day before this change, so we pinned 7.6.2, which had been public for over a month
- **Licence:** BSD-3-Clause, compatible with the project
- **Dev only:** never installed in the Docker image

**Added in:** [#352](https://github.com/team-exception-handlers/TransitSync/pull/352)

**Follow-up ([#505](https://github.com/team-exception-handlers/TransitSync/pull/505)):** Dependabot only regenerates pip-compile output that ends in `.txt`, so its pull requests never updated `requirements.lock` and always failed the lock check. The files were renamed to the layout it supports: `requirements.in` (the pins we edit) compiles to `requirements.txt` (every package with hashes, what the Docker image installs). `--only-binary :all:` moved from `--pip-args` into `requirements.in`, because Dependabot does not keep `--pip-args`, and `.python-version` pins Python 3.12 so Dependabot compiles with the same Python as CI. The sections above describe the decision as it was made in #352

### TypeScript types from the API's OpenAPI schema: chose openapi-typescript 7.13.0

| Option | Pros | Cons | Licence | Maintained (last release) | Fit for TransitSync |
|---|---|---|---|---|---|
| openapi-typescript | Types only (one `.d.ts`-style file, no runtime code in the bundle). Reads FastAPI's `/openapi.json` directly. Named in the spike plan for #267 | No client or runtime validation; the hand-written validators stay | MIT | Yes (7.13.0, 2026-02-11) | Good. Adds compile-time checks without changing how requests are sent |
| @hey-api/openapi-ts | Generates types plus a typed fetch client and optional Zod schemas | Still 0.x, so breaking changes between minor versions. Replacing `simulation-api.ts` with its client is a much bigger change | MIT | Yes (0.99.0, 2026-09-30) | Possible later, too large for this task |
| orval | Types plus clients for fetch, axios or React Query, and mocks | Heavy, many options; built around React Query hooks, which the project does not use (Zustand stores call the API) | MIT | Yes (8.49.0, 2026-11-22) | Poor. Most features unused |
| Hand-written types (current) | No new dependency | Two copies of the contract; the 500 error from missing connection-protection fields (see #267) was only caught at run time | n/a | n/a | The problem #267 describes |

**Decision:** openapi-typescript 7.13.0, exact pin, `devDependencies` in `web/package.json`.

**Rationale:**
- **Size:** types only, nothing added to the production bundle
- **Determinism:** the same schema always gives the same file, so the generated file can be committed and reviewed
- **TypeScript support:** works with TypeScript 5.9; run with `--default-non-nullable false` so fields with server defaults stay optional in request types
- **Release age:** 7.13.0 had been public for over nine months
- **Licence:** MIT, compatible with the project
- **Dev only:** run by `npm run gen:api` against a running API; never installed in the Docker image

**Added in:** [#423](https://github.com/team-exception-handlers/TransitSync/pull/423)
