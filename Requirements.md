The following sections detail the use cases software requirements specifications for the ViewRay MLC Position Check tool.  Each use case is assigned a letter ID and describes the rationale, intended users, preconditions, a step by step sequence of events, and the software tool version where this use case was introduced.  

Software requirements are classified into three categories: user interface, functional, and non-functional.  Non-functional requirements are further broken down into three additional types: performance, compatibility and documentation.  Each interface and functional requirement is traced to a specific use case and step within the course of events and is provided a four character ID, where the first character is a letter indicating the requirement type and the final three are an incremental number.

Performance requirements may reference _modern hardware_.  This refers to a typical base-level configuration of a business desktop or laptop computer, which would include a 64-bit operating system, 4 GB of RAM, and Intel Core i5 processor at minimum.  Refer to the [[Unit Testing]] page for details on the system configuration used to verify these requirements.

To determine which requirements apply to a given software version, trace the requirement back to the Use Case using the referenced Use Case letter ID and note the version.  It is implied that all specifications attached to Use Cases that include the statement _and forward_ will continue to be applied to the current and all future versions of the application.

## Contents

* [Use Cases](#use-cases)
* [User Interface Requirements](#user-interface-requirements)
* [Functional Requirements](#functional-requirements)
* [Performance Requirements](#performance-requirements)
* [Compatibility Requirements](#compatibility-requirements)
* [Documentation Requirements](#documentation-requirements)

## Use Cases

| ID | A |
|----|---|
| Summary | Evaluate MLC positioning accuracy for standard set of MLC positions |
| Rationale | This is the primary use case for this application, where the user has measured IC Profiler data at each MLC position and would like to compare the MLC positioning accuracy (defined here as the FWHM-defined field edge of along the MLC-Y axis) to an expected value (determined from the Treatment Planning System). |
| Users | Medical physicist |
| Preconditions | The user has acquired SNC IC Profiler ASCII data on a ViewRay MRIdian system |
| Course of Events | <ol><li>The user installs the ViewRay MLC Position Check application<li>The user acquires measurement data using the SNC IC Profiler<li>The user executes the application from MATLAB<li>The user selects the location of the measured ASCII data<li>The application computes the measured FWHM-defined field edges for each profile provided along the primary axis<li>The application finds the the reference file that best matches each measured field<li>The application computes the reference FWHM-defined field edges along the primary axis<li>The application computes the field edge differences<li>The application plots the front and back field edge differences for each measured profile<li>The application reports the maximum and minimum variation<li>The user repeats the analysis for the remaining heads</ol> |
| Version | 1.0.0 and forward |

| ID | B |
|----|---|
| Summary | Compare results from multiple gantry angles |
| Rationale | In addition to comparing the measured MLC accuracy at a single position, the user may also wish to evaluate the impact of gantry angle on MLC positioning accuracy by repeating the test at multiple locations. |
| Users | Medical physicist |
| Preconditions | The user completed Use Case A |
| Course of Events | <ol><li>The user loads an additional data set for a given head<li>The field edge difference results are plotted alongside the first dataset</ol> |
| Version | 1.0.0 and forward |

| ID | C |
|----|---|
| Summary | Compare FWHM to expected values |
| Rationale | Although the principal metric is field edge position, the combined influence of front and back MLC positions will also impact field width. |
| Preconditions | The user completed Use Case A |
| Course of Events | <ol><li>The user selects to display the FWHM difference for each measured profile<li>The application plots the FWHM difference<li>The maximum deviation is reported</ol> |
| Version | 1.0.0 and forward |

| ID | D |
|----|---|
| Summary | Compare Gamma index for measured data |
| Rationale | In addition to comparing field edge and FWHM, the user may also wish to compare the measured to reference data using a [Gamma index](Computation-Methods).  The application should provide default values but should be customizable such that users can adjust the Gamma parameters. |
| Users | Medical physicist, Software developer |
| Preconditions | The user has completed Use Case A |
| Course of Events | <ol><li>The developer adjusts the Gamma parameters<li>The application computes the Gamma index between the measured and reference profiles along each axis<li>The user selects to display the Gamma comparison for a given axis<li>The maximum Gamma index is displayed</ol> |
| Version | 1.0.0 and forward |

| ID | E |
|----|---|
| Summary | Generate results PDF report |
| Rationale | After computing all statistics, the user will need to export the results to a file they can include in their quality management program.  This report should include the most relevant results |
| Users | Medical physicist |
| Preconditions | The user has completed Use Cases A-D |
| Course of Events | <ol><li>The user selects a Print Report button<li>A PDF report is generated<li>The PDF report opens using the default system application</ol> |
| Version | 1.1.0 and forward |

| ID | F |
|----|---|
| Summary | Load PRM data |
| Rationale | It may be more efficient for the user to acquire all profiles for a given head with the same IC Profiler measurement, where the results are saved as a PRM file.  |
| Users | Medical physicist |
| Preconditions | The user has acquired SNC IC Profiler PRM data on a ViewRay MRIdian system |
| Course of Events | <ol><li>The user installs the ViewRay MLC Position Check application<li>The user acquires measurement data using the SNC IC Profiler<li>The user executes the application from MATLAB<li>The user selects the location of the measured PRM data<li>The application performs the same analysis as Use Case A</ol> |
| Version | 1.1.0 and forward |
