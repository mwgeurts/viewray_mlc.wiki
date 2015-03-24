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
| Memory | 15.99 GB (7.37 GB available) |
| Graphics Card | GeForce GTX 780M |
| Graphics Memory | 4096 MB (1004 MB available) |
| CUDA Version | 3.0 |
| MATLAB Version | R2014b |

## AP Test Suite Results

| Input Data | Value |
|------------|-------|
| AP Reference&nbsp;Data | ./reference/AP-10_PlaneDose_Vertical_Point1.dcm<br>./reference/AP-6_PlaneDose_Vertical_Point2.dcm<br>./reference/AP-2_PlaneDose_Vertical_Point3.dcm<br>./reference/AP+2_PlaneDose_Vertical_Point4.dcm<br>./reference/AP+6_PlaneDose_Vertical_Point5.dcm<br>./reference/AP+10_PlaneDose_Vertical_Point6.dcm |
| PANC Reference&nbsp;Data | ./reference/PA-10_NOCOUCH_PlaneDose_Vertical_Point1.dcm<br>./reference/PA-6_NOCOUCH_PlaneDose_Vertical_Point2.dcm<br>./reference/PA-2_NOCOUCH_PlaneDose_Vertical_Point3.dcm<br>./reference/PA+2_NOCOUCH_PlaneDose_Vertical_Point4.dcm<br>./reference/PA+6_NOCOUCH_PlaneDose_Vertical_Point5.dcm<br>./reference/PA+10_NOCOUCH_PlaneDose_Vertical_Point6.dcm |
| PATC Reference&nbsp;Data | ./reference/PA-10_THRUCOUCH_PlaneDose_Vertical_Point1.dcm<br>./reference/PA-6_THRUCOUCH_PlaneDose_Vertical_Point2.dcm<br>./reference/PA-2_THRUCOUCH_PlaneDose_Vertical_Point3.dcm<br>./reference/PA+2_THRUCOUCH_PlaneDose_Vertical_Point4.dcm<br>./reference/PA+6_THRUCOUCH_PlaneDose_Vertical_Point5.dcm<br>./reference/PA+10_THRUCOUCH_PlaneDose_Vertical_Point6.dcm |
| Gamma Criteria | 3%/1mm |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.1.1 | Version&nbsp;1.1.2 |
|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass |
| 2 | Application Load Time | 1.9 sec | 1.6 sec | 1.5 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 313 | 567 | 576 |
| 5 | Reference Data Loads Successfully | Pass | Pass | Pass |
| 6 | AP Reference Data within 1%/0.1 mm | N/A | Pass | Pass |
| 7 | PANC Reference Data within 1%/0.1 mm | N/A | Pass | Pass |
| 8 | PATC Reference Data within 1%/0.1 mm | N/A | Pass | Pass |
| 9 | H1 Browse 1 Loads Data Successfully | Pass | Pass | Pass |
| 10 | Browse Callback Load Time | 2.7 sec | 13.2 sec | 13.3 sec |


## PA (thru couch) Test Suite Results

| Input Data | Value |
|------------|-------|
| AP Reference&nbsp;Data | ./reference/AP-10_PlaneDose_Vertical_Point1.dcm<br>./reference/AP-6_PlaneDose_Vertical_Point2.dcm<br>./reference/AP-2_PlaneDose_Vertical_Point3.dcm<br>./reference/AP+2_PlaneDose_Vertical_Point4.dcm<br>./reference/AP+6_PlaneDose_Vertical_Point5.dcm<br>./reference/AP+10_PlaneDose_Vertical_Point6.dcm |
| PANC Reference&nbsp;Data | ./reference/PA-10_NOCOUCH_PlaneDose_Vertical_Point1.dcm<br>./reference/PA-6_NOCOUCH_PlaneDose_Vertical_Point2.dcm<br>./reference/PA-2_NOCOUCH_PlaneDose_Vertical_Point3.dcm<br>./reference/PA+2_NOCOUCH_PlaneDose_Vertical_Point4.dcm<br>./reference/PA+6_NOCOUCH_PlaneDose_Vertical_Point5.dcm<br>./reference/PA+10_NOCOUCH_PlaneDose_Vertical_Point6.dcm |
| PATC Reference&nbsp;Data | ./reference/PA-10_THRUCOUCH_PlaneDose_Vertical_Point1.dcm<br>./reference/PA-6_THRUCOUCH_PlaneDose_Vertical_Point2.dcm<br>./reference/PA-2_THRUCOUCH_PlaneDose_Vertical_Point3.dcm<br>./reference/PA+2_THRUCOUCH_PlaneDose_Vertical_Point4.dcm<br>./reference/PA+6_THRUCOUCH_PlaneDose_Vertical_Point5.dcm<br>./reference/PA+10_THRUCOUCH_PlaneDose_Vertical_Point6.dcm |
| Gamma Criteria | 3%/1mm |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.1.1 | Version&nbsp;1.1.2 |
|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass |
| 2 | Application Load Time | 1.8 sec | 1.6 sec | 1.5 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 313 | 567 | 576 |
| 5 | Reference Data Loads Successfully | Pass | Pass | Pass |
| 6 | AP Reference Data within 1%/0.1 mm | N/A | Pass | Pass |
| 7 | PANC Reference Data within 1%/0.1 mm | N/A | Pass | Pass |
| 8 | PATC Reference Data within 1%/0.1 mm | N/A | Pass | Pass |
| 9 | H1 Browse 1 Loads Data Successfully | Pass | Pass | Pass |
| 10 | Browse Callback Load Time | 2.6 sec | 12.7 sec | 12.9 sec |


## PA (no couch) Test Suite Results

| Input Data | Value |
|------------|-------|
| AP Reference&nbsp;Data | ./reference/AP-10_PlaneDose_Vertical_Point1.dcm<br>./reference/AP-6_PlaneDose_Vertical_Point2.dcm<br>./reference/AP-2_PlaneDose_Vertical_Point3.dcm<br>./reference/AP+2_PlaneDose_Vertical_Point4.dcm<br>./reference/AP+6_PlaneDose_Vertical_Point5.dcm<br>./reference/AP+10_PlaneDose_Vertical_Point6.dcm |
| PANC Reference&nbsp;Data | ./reference/PA-10_NOCOUCH_PlaneDose_Vertical_Point1.dcm<br>./reference/PA-6_NOCOUCH_PlaneDose_Vertical_Point2.dcm<br>./reference/PA-2_NOCOUCH_PlaneDose_Vertical_Point3.dcm<br>./reference/PA+2_NOCOUCH_PlaneDose_Vertical_Point4.dcm<br>./reference/PA+6_NOCOUCH_PlaneDose_Vertical_Point5.dcm<br>./reference/PA+10_NOCOUCH_PlaneDose_Vertical_Point6.dcm |
| PATC Reference&nbsp;Data | ./reference/PA-10_THRUCOUCH_PlaneDose_Vertical_Point1.dcm<br>./reference/PA-6_THRUCOUCH_PlaneDose_Vertical_Point2.dcm<br>./reference/PA-2_THRUCOUCH_PlaneDose_Vertical_Point3.dcm<br>./reference/PA+2_THRUCOUCH_PlaneDose_Vertical_Point4.dcm<br>./reference/PA+6_THRUCOUCH_PlaneDose_Vertical_Point5.dcm<br>./reference/PA+10_THRUCOUCH_PlaneDose_Vertical_Point6.dcm |
| Gamma Criteria | 3%/1mm |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.1.1 | Version&nbsp;1.1.2 |
|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass |
| 2 | Application Load Time | 1.8 sec | 1.5 sec | 1.5 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 313 | 567 | 576 |
| 5 | Reference Data Loads Successfully | Pass | Pass | Pass |
| 6 | AP Reference Data within 1%/0.1 mm | N/A | Pass | Pass |
| 7 | PANC Reference Data within 1%/0.1 mm | N/A | Pass | Pass |
| 8 | PATC Reference Data within 1%/0.1 mm | N/A | Pass | Pass |
| 9 | H1 Browse 1 Loads Data Successfully | Pass | Pass | Pass |
| 10 | Browse Callback Load Time | 2.6 sec | 12.7 sec | 12.6 sec |


## Code Coverage

| Function | Version&nbsp;1.0 | Version&nbsp;1.1.1 | Version&nbsp;1.1.2 |
|----|----|----|----|
| AnalyzeMLCProfiles | 30.2% | 46.9% | 48.2% |
| AnalyzeProfilerFields |   | 57.2% | 56.2% |
| BrowseCallback |   | 66.3% | 66.3% |
| CalcGamma | 37.7% | 37.2% | 37.2% |
| ClearCallback |   |   |   |
| Event | 60.0% | 60.0% | 60.0% |
| LoadProfilerDICOMReference |   | 81.2% | 74.6% |
| LoadVersionInfo | 84.6% | 84.6% | 84.6% |
| ParseSNCprm |   |   |   |
| ParseSNCtxt |   | 66.3% | 66.3% |
| PrintReport |   |   |   |
| UpdateDisplay | 17.3% | 29.5% | 29.5% |
| UpdateMLCStatistics | 77.7% | 77.7% | 77.7% |