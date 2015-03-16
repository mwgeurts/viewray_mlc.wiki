The principal features of the ViewRay MLC Position Check application have been tested between versions for a set of test suites to determine if regressions have been introduced which may effect the results. These results are summarized below, grouped by test suite. Note that pre-releases have not been included in this unit testing. 

Unit testing was performed using an automated test harness developed to execute each unit test stored in `UnitTest()` and, where relevant, compare the results to pre-validated reference data.  Refer to the documentation `UnitTest()` for a description and conditions of each unit test and `UnitTestHarness()` for details on how the unit test is executed for each software version and test suite.  Each Unit Test is referenced to one or more [[Requirements]] through the [[Traceability Matrix]] using the Test ID.

Unit tests developed for performance requirements are separated from functional or interface tests (even if they execute the same code) to allow the performance metric, typically time to execute, to be reported in addition to the conventional Pass/Fail test outcome.  The purpose of this, along with the cyclomatic complexity and code analyzer summary unit tests (which uniquely do not trace to a requirement) are to not only test unit test passing but to also help identify poor coding practices.  Performance tests that pass requirement but are significantly worse than prior versions of the application are further analyzed for refactoring opportunities to maintain code simplicity.

## Contents

* [System Configuration](#system-configuration)
* [AP Test Suite Results](#ap-test-suite-results)
* [PA (thru couch) Test Suite Results](#pa-(thru-couch)-test-suite-results)
* [PA (no couch) Test Suite Results](#pa-(no-couch)-test-suite-results)
* [Code Coverage](#code-coverage)

## Test System Configuration

Computation times are documented based on the following system configuration and reflect elapsed real time (as opposed to CPU time). Note, other hardware configurations may also be run during compatibility testing.

| Specification | Configuration |
|----|----|
| Operating System | Mac OS X 10.10.2 |
| Processor | Intel(R) Core(TM) i7-4771 CPU @ 3.50GHz |
| Frequency | 3500 MHz |
| Number of Cores | 4 |
| L2 Cache (per core) | 256 KB |
| Memory | 15.99 GB (6.82 GB available) |
| Graphics Card | GeForce GTX 780M |
| Graphics Memory | 4096 MB (445 MB available) |
| CUDA Version | 3.0 |
| MATLAB Version | R2014b |

## AP Test Suite Results

| Input Data | Value |
|------------|-------|

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.1.0 | Version&nbsp;1.1.1 | Version&nbsp;1.1.2 |
|----|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass | Fail |
| 2 | Application Load Time | 2.0 sec | 1.5 sec | 1.5 sec | 1.6 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 311 | 565 | 565 | 574 |


## PA (thru couch) Test Suite Results

| Input Data | Value |
|------------|-------|

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.1.0 | Version&nbsp;1.1.1 | Version&nbsp;1.1.2 |
|----|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass | Fail |
| 2 | Application Load Time | 1.9 sec | 1.5 sec | 1.6 sec | 1.6 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 311 | 565 | 565 | 574 |


## PA (no couch) Test Suite Results

| Input Data | Value |
|------------|-------|

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.1.0 | Version&nbsp;1.1.1 | Version&nbsp;1.1.2 |
|----|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass | Fail |
| 2 | Application Load Time | 2.0 sec | 1.5 sec | 1.5 sec | 1.6 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 311 | 565 | 565 | 574 |


## Code Coverage

| Function | Version&nbsp;1.0 | Version&nbsp;1.1.0 | Version&nbsp;1.1.1 | Version&nbsp;1.1.2 |
|----|----|----|----|----|
| AnalyzeMLCProfiles | 27.5% | 45.9% | 45.9% | 48.2% |
| AnalyzeProfilerFields |   |   |   |   |
| BrowseCallback |   |   |   |   |
| CalcGamma |   |   |   |   |
| ClearCallback |   |   |   |   |
| Event | 56.4% | 56.4% | 56.4% | 61.5% |
| LoadProfilerDICOMReference |   | 68.8% | 68.8% | 63.4% |
| LoadVersionInfo | 84.6% | 84.6% | 84.6% | 84.6% |
| ParseSNCprm |   |   |   |   |
| ParseSNCtxt |   |   |   |   |
| PrintReport |   |   |   |   |
| UpdateDisplay | 3.3% | 3.2% | 3.2% | 3.2% |
| UpdateMLCStatistics |   |   |   |   |