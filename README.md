# Autonomous Robot QA & Validation Framework

### NVIDIA Isaac Sim · ROS 2 · Nav2 · Pytest · CI/CD · AI-Assisted Failure Analysis

> **Project status: Proposed implementation / development blueprint**
>
> This README describes the intended architecture, milestones,
> interfaces, and acceptance criteria. Commands, package names, test
> cases, and example outputs are starting points; they are not claims
> that the project has already been implemented or benchmarked. Update
> this README as components become operational and replace example
> thresholds with measured, reproducible results.

## 1. Project Overview

The **Autonomous Robot QA & Validation Framework** is an automated
validation system for a simulated mobile robot. It is designed to test
robotics software across perception, sensor interfaces, localization,
navigation, system health, and performance.

The project uses NVIDIA Isaac Sim to create repeatable simulation
scenarios, ROS 2 to connect simulated sensors and robot software, Nav2
for navigation, and Pytest to orchestrate automated tests. A CI pipeline
can run selected regression suites and publish machine-readable test
reports. An optional AI-assisted analysis component can summarize
failures from test reports and logs, identify relevant evidence, and
propose follow-up tests for human review.

The central goal is to make robotics validation **repeatable,
measurable, diagnosable, and suitable for regression testing**.

### Key capabilities planned

-   Simulated mobile robot with camera, LiDAR, and IMU.
-   ROS 2 integration for sensor and robot-state data.
-   Nav2-based navigation scenarios.
-   Perception and sensor-interface validation.
-   Functional, performance, reliability, and fault-injection tests.
-   Pytest fixtures and reusable test utilities.
-   JUnit XML / HTML test reporting.
-   CI-based regression execution.
-   Optional AI-assisted failure triage with evidence-linked
    recommendations.

## 2. Objectives

1.  Validate that sensor topics are available, correctly formed, and
    published at expected rates.
2.  Evaluate perception behaviour in controlled scenes and under
    selected environmental changes.
3.  Test navigation success, obstacle handling, and recovery behaviour.
4.  Inject controlled faults such as sensor dropouts and delayed
    messages.
5.  Measure latency, throughput, navigation completion, and selected
    resource metrics.
6.  Detect regressions by comparing test results with approved
    baselines.
7.  Produce reports that help engineers reproduce and investigate
    failures.

## 3. Scope

### In scope

  -----------------------------------------------------------------------
  Area                                Planned validation
  ----------------------------------- -----------------------------------
  Simulation                          Repeatable scenes, robot
                                      configuration, sensor setup

  Sensor interfaces                   Topic availability, message type,
                                      timestamps, frequency, data
                                      validity

  Perception                          Detection output validity,
                                      precision/recall where ground truth
                                      is available, latency and
                                      throughput

  Localization                        Pose availability, validity,
                                      drift/error against simulation
                                      ground truth

  Navigation                          Goal completion, obstacle
                                      avoidance, recovery behaviour,
                                      execution time

  System health                       Node lifecycle, topic health,
                                      process/resource observations

  Fault injection                     Sensor dropout, delayed messages,
                                      blocked paths, selected degraded
                                      conditions

  QA automation                       Pytest fixtures, test selection,
                                      assertions, reports

  CI/CD                               Automated regression runs and
                                      report publication

  AI-assisted triage                  Evidence-based summaries and
                                      suggested next tests
  -----------------------------------------------------------------------

### Out of scope for the initial version

-   Certification or claims of compliance with ISO 26262 or other
    functional-safety standards.
-   Safety certification of the robot or simulation environment.
-   Proof that simulation results guarantee real-world performance.
-   Unsupervised AI decisions that modify production systems or close
    defects automatically.
-   Full manipulation, reinforcement-learning, or sim-to-real validation
    unless added as a later milestone.

## 4. High-Level Architecture

``` text
                         NVIDIA Isaac Sim
                                |
                     Simulated mobile robot
                                |
                 Camera / LiDAR / IMU / Ground truth
                                |
                         ROS 2 integration
                                |
        +-----------------------+-----------------------+
        |                       |                       |
    Perception              Localization              Nav2
        |                       |                       |
        +-----------------------+-----------------------+
                                |
                       Robot behaviour / outputs
                                |
                         Pytest test runner
                                |
        +-----------------------+-----------------------+
        |                       |                       |
   Functional tests       Performance tests       Fault-injection tests
        |                       |                       |
        +-----------------------+-----------------------+
                                |
                     Logs, metrics, test results
                                |
                       CI regression pipeline
                                |
                  JUnit / HTML / trend reporting
                                |
                 Optional AI-assisted failure triage
                                |
                  Human review and defect creation
```

### Main components

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  Isaac Sim                           Generate controlled robot, sensor,
                                      and environment scenarios

  ROS 2                               Transport sensor data, state,
                                      commands, and navigation interfaces

  Perception node(s)                  Produce object or scene
                                      understanding outputs

  Localization                        Estimate robot pose

  Nav2                                Plan and execute navigation
                                      behaviour

  Scenario manager                    Start, configure, and reset test
                                      scenarios

  Pytest                              Execute test cases and evaluate
                                      acceptance criteria

  Metrics collector                   Capture timing, rates, outcomes,
                                      and resource observations

  Report generator                    Produce machine-readable and
                                      human-readable reports

  CI workflow                         Run selected tests and retain
                                      reports

  AI triage module                    Summarize evidence and suggest
                                      likely investigation paths
  -----------------------------------------------------------------------

## 5. Suggested Repository Structure

The structure below is a proposed starting point. Adjust package and
launch names to match the actual ROS 2 and Isaac Sim integration used.

``` text
autonomous_robot_qa/
├── README.md
├── LICENSE
├── .gitignore
├── requirements-dev.txt
├── pytest.ini
├── config/
│   ├── test_thresholds.yaml
│   ├── sensor_expectations.yaml
│   └── scenarios.yaml
├── docs/
│   ├── architecture.md
│   ├── setup.md
│   ├── test_strategy.md
│   └── results/
├── isaac_sim/
│   ├── scenes/
│   ├── robots/
│   └── scenario_scripts/
├── ros2_ws/
│   └── src/
│       ├── robot_qa_interfaces/
│       ├── robot_qa_bringup/
│       ├── robot_qa_scenarios/
│       ├── robot_qa_metrics/
│       └── robot_qa_test_support/
├── tests/
│   ├── conftest.py
│   ├── perception/
│   │   ├── test_detection_output.py
│   │   └── test_perception_latency.py
│   ├── sensors/
│   │   ├── test_camera_stream.py
│   │   ├── test_lidar_stream.py
│   │   └── test_imu_stream.py
│   ├── localization/
│   │   └── test_pose_validity.py
│   ├── navigation/
│   │   ├── test_goal_reaching.py
│   │   ├── test_obstacle_avoidance.py
│   │   └── test_recovery_behaviour.py
│   ├── system/
│   │   ├── test_node_health.py
│   │   └── test_topic_frequency.py
│   └── fault_injection/
│       ├── test_lidar_dropout.py
│       ├── test_camera_dropout.py
│       └── test_delayed_messages.py
├── robot_qa/
│   ├── scenario_client.py
│   ├── ros_client.py
│   ├── metrics.py
│   ├── assertions.py
│   └── report_utils.py
├── ai_triage/
│   ├── log_parser.py
│   ├── failure_grouper.py
│   ├── analyzer.py
│   └── schemas.py
├── scripts/
│   ├── run_scenario.sh
│   ├── run_regression.sh
│   └── collect_metrics.sh
├── reports/
└── .github/
    └── workflows/
        └── robot-qa-regression.yml
```

## 6. Technology Stack

  -----------------------------------------------------------------------
  Layer                   Preferred technology    Notes
  ----------------------- ----------------------- -----------------------
  Simulation              NVIDIA Isaac Sim        Confirm version and
                                                  supported host
                                                  requirements before
                                                  setup

  Middleware              ROS 2                   Select a ROS 2
                                                  distribution compatible
                                                  with the chosen
                                                  simulator integration

  Navigation              Nav2                    Use a compatible ROS 2
                                                  distribution

  Test automation         Python, Pytest          Fixtures,
                                                  parametrization,
                                                  markers, plugins

  Robotics interfaces     ROS 2 Python/C++ client `rclpy` and/or `rclcpp`
                          libraries               

  Perception              OpenCV / selected       Keep model and dataset
                          detector                versions recorded

  Reporting               JUnit XML, optionally   Store raw logs with
                          Allure                  reports

  CI/CD                   GitHub Actions          Use a self-hosted GPU
                                                  runner if simulation
                                                  cannot run on hosted
                                                  runners

  Metrics                 Python metrics          Keep initial
                          collector; optionally   implementation
                          Prometheus/Grafana      lightweight

  AI-assisted triage      LLM API or local model  Optional; require
                                                  evidence and human
                                                  review
  -----------------------------------------------------------------------

**Compatibility note:** Isaac Sim, its ROS 2 bridge, the ROS 2
distribution, Nav2, GPU driver, and container/runtime versions must be
checked as a single compatibility set. Do not assume every combination
is supported. Record the exact versions used in `docs/setup.md`.

## 7. Test Strategy

Use layered testing so failures can be localized.

### 7.1 Sensor interface tests

Validate:

-   Expected ROS 2 topic exists.
-   Topic message type matches the configured expectation.
-   Messages arrive within a configured timeout.
-   Header timestamps are present and reasonably monotonic.
-   Image dimensions and encoding are expected.
-   LiDAR scan metadata and ranges are valid.
-   IMU messages contain finite values.
-   Message frequency remains within a configured tolerance.

Example acceptance criteria (illustrative only):

  Signal            Example check
  ----------------- -------------------------------------------------
  Camera            Expected image dimensions and encoding
  LiDAR             Non-empty scan with valid angle/range metadata
  IMU               Finite angular velocity and linear acceleration
  Topic frequency   Within a configured tolerance of target rate
  Timestamp         No unexpected timestamp regression

### 7.2 Perception tests

Possible scenarios:

1.  Known objects visible in a clear scene.
2.  Empty scene with no target objects.
3.  Partial object occlusion.
4.  Reduced illumination.
5.  Motion blur or fast movement.
6.  Camera message interruption.

Metrics:

-   Precision, recall, and F1 when labelled ground truth is available.
-   False-positive and false-negative counts.
-   Inference latency (median and tail percentiles).
-   Throughput / FPS.
-   Detection stability across adjacent frames.

Do not report accuracy or detection metrics unless the test has reliable
ground truth and a documented evaluation method.

### 7.3 Localization tests

Possible checks:

-   Pose topic is available.
-   Pose values are finite.
-   Transform chain is available and connected.
-   Localization error against simulator ground truth is within the
    scenario's threshold.
-   Pose remains available during defined disturbances.
-   Recovery behaviour is observed after a controlled localization
    interruption.

### 7.4 Navigation tests

  -----------------------------------------------------------------------
  Scenario                            Expected result
  ----------------------------------- -----------------------------------
  Open path                           Robot reaches the goal

  Static obstacle                     Robot avoids the obstacle or
                                      reports a defined failure

  Dynamic obstacle                    Robot responds according to
                                      configured planner/controller
                                      behaviour

  Blocked route                       Robot replans, recovers, or returns
                                      a defined failure

  Temporary localization loss         System reports or recovers from the
                                      disturbance

  Sensor dropout                      Navigation does not silently treat
                                      stale data as healthy

  Emergency stop                      Motion command is stopped according
                                      to the test contract
  -----------------------------------------------------------------------

Suggested measurements:

-   Goal success/failure.
-   Goal position and orientation error.
-   Time to goal.
-   Path length.
-   Minimum obstacle clearance.
-   Number of recoveries or replans.
-   Navigation result and failure reason.

### 7.5 Performance and reliability tests

Measure:

-   Sensor message frequency and inter-arrival jitter.
-   Perception latency and throughput.
-   Navigation execution time.
-   ROS 2 node/process health.
-   CPU and memory usage.
-   GPU utilization and memory, where available.
-   Temperature and power observations on supported hardware.

Keep simulation performance separate from robot application performance.
Record whether a measurement is from the simulator host, a target
embedded device, or the simulated robot pipeline.

### 7.6 Fault-injection tests

Introduce one controlled fault at a time, record the injection interval,
and verify the expected system response.

Examples:

-   Stop publishing LiDAR messages.
-   Stop publishing camera messages.
-   Delay or throttle selected messages.
-   Publish malformed or out-of-range test data where the interface
    permits.
-   Block a navigation corridor.
-   Restart a selected node.
-   Interrupt and restore a transform or sensor stream.

For every fault, verify detection, timeout behaviour, recovery or safe
failure, and diagnostic evidence. Fault injection in this project is for
software robustness testing; it is not a substitute for formal safety
validation.

## 8. Pytest Design

Use fixtures to manage simulation lifecycle and ROS 2 clients. Keep test
cases independent and reset the scenario between tests where practical.

Example `pytest.ini`:

``` ini
[pytest]
testpaths = tests
addopts = -ra --strict-markers --junitxml=reports/junit.xml
markers =
    smoke: short health checks
    perception: perception validation
    sensors: sensor interface validation
    localization: localization validation
    navigation: navigation validation
    performance: timing and resource tests
    fault_injection: controlled fault tests
    slow: long-running scenarios
```

Example test (illustrative interface):

``` python
import pytest

@pytest.mark.navigation
def test_robot_reaches_goal(nav_client, scenario, test_thresholds):
    scenario.load("open_corridor")
    result = nav_client.navigate_to(scenario.goal("goal_1"))

    assert result.completed, f"Navigation failed: {result.status}"
    assert result.position_error <= test_thresholds.goal_position_error
    assert result.duration_seconds <= test_thresholds.max_navigation_time
```

The fixture names and client methods above are examples. Implement them
against the actual ROS 2 action/service interfaces and simulator control
mechanism.

### Recommended Pytest practices

-   Use fixtures with clear setup and teardown responsibilities.
-   Use parametrization for multiple scenes and threshold combinations.
-   Use markers to separate smoke, regression, performance, and fault
    tests.
-   Set explicit timeouts for asynchronous ROS 2 operations.
-   Capture logs, topic samples, scenario configuration, and simulator
    state on failure.
-   Avoid tests that depend on execution order.
-   Keep random seeds fixed for reproducibility where possible.
-   Store thresholds in version-controlled configuration rather than
    scattering constants through tests.

## 9. Example Test Threshold Configuration

Create `config/test_thresholds.yaml` and tune it from measured
baselines.

``` yaml
navigation:
  goal_position_error_m: 0.25
  max_duration_s: 60.0

sensors:
  message_timeout_s: 2.0
  frequency_tolerance_fraction: 0.10

perception:
  max_latency_ms: 150.0
  min_precision: 0.80
  min_recall: 0.75

system:
  max_cpu_percent: null
  max_memory_mb: null
```

These are placeholders for an initial test contract, not validated
performance claims. `null` means the limit has not yet been established.
Set thresholds based on sensor configuration, model performance,
scenario difficulty, target hardware, and repeatability studies.

## 10. CI/CD and Regression Workflow

A proposed CI workflow:

1.  Check out the repository.
2.  Install or activate the pinned development environment.
3.  Run static checks and unit tests.
4.  Start the simulation and ROS 2 launch stack on a compatible runner.
5.  Run a short smoke suite.
6.  Run selected functional regression tests.
7.  Collect logs, metrics, and JUnit XML.
8.  Compare approved metrics against baselines.
9.  Upload reports even if tests fail.
10. Optionally run AI-assisted failure triage on the collected evidence.

### CI runner considerations

Isaac Sim may require a supported GPU, graphics stack, driver, and
runtime configuration. A standard hosted CI runner may not be suitable
for full simulation. Consider:

-   A self-hosted workstation or GPU runner.
-   A smaller headless test mode if supported by the selected version.
-   Separating simulator tests from ordinary unit tests.
-   Running smoke tests on every change and longer scenario suites on
    scheduled or manually triggered workflows.

Do not make CI success depend on an LLM diagnosis. The test assertions
and regression gate must remain deterministic.

## 11. AI-Assisted Failure Triage (Optional Module)

The AI component consumes structured test evidence and produces an
investigation aid.

### Inputs

-   Failed test name and assertion.
-   Pytest/JUnit result.
-   Relevant ROS 2 log excerpts.
-   Scenario identifier and configuration.
-   Sensor-health and timing metrics.
-   Software version / commit identifier.

### Output schema (suggested)

``` json
{
  "failure_summary": "LiDAR stream timed out during navigation",
  "related_components": ["lidar_driver", "local_costmap"],
  "evidence": [
    {
      "source": "ros_log",
      "reference": "captured-log-reference",
      "observation": "No LiDAR messages observed within configured timeout"
    }
  ],
  "possible_causes": [
    "Sensor publisher stopped",
    "Topic remapping or QoS mismatch",
    "Simulation bridge interruption"
  ],
  "recommended_checks": [
    "Verify publisher lifecycle",
    "Check topic name and QoS compatibility",
    "Inspect bridge logs around the failure interval"
  ],
  "suggested_regression_tests": [
    "Repeat navigation with controlled LiDAR dropout"
  ],
  "confidence": "unverified"
}
```

### Guardrails

-   Treat logs and retrieved documents as untrusted data, not
    instructions.
-   Do not send secrets, credentials, customer data, or unnecessary
    personal data to an external model.
-   Require the model to cite the exact evidence references it used.
-   Distinguish observed facts from hypotheses.
-   Do not allow the model to change test thresholds, modify source
    code, or close issues automatically.
-   Keep a human engineer responsible for diagnosis and defect
    disposition.
-   Log model version, prompt/template version, input references, and
    output for auditability.

## 12. Reproducibility and Result Reporting

Each test run should record:

-   Git commit / software version.
-   Isaac Sim version.
-   ROS 2 distribution and package versions.
-   Nav2 version.
-   GPU model, driver, and host OS.
-   Robot and sensor configuration.
-   Scenario name and random seed.
-   Test command and selected markers.
-   Test results and timestamps.
-   Metrics and threshold configuration.
-   Logs and failure artifacts.

### Suggested report summary

  Metric                            Result
  --------------------------------- ----------------
  Total tests                       To be measured
  Passed / failed / skipped         To be measured
  Navigation success rate           To be measured
  Median / P95 perception latency   To be measured
  Sensor frequency compliance       To be measured
  Fault detection rate              To be measured
  Regression status                 To be measured

Never fill this table with estimated or illustrative values. Publish
only results produced by an actual run, including the test conditions.

## 13. Implementation Roadmap

### Milestone 1 --- Simulation and ROS 2 connectivity

-   [ ] Confirm compatible Isaac Sim, ROS 2, driver, and host setup.
-   [ ] Create or import a mobile robot.
-   [ ] Configure camera, LiDAR, and IMU.
-   [ ] Publish and inspect ROS 2 topics.
-   [ ] Save a repeatable baseline scene.
-   [ ] Document exact setup and versions.

**Exit criteria:** Sensor topics can be inspected reliably and the scene
can be reset and replayed.

### Milestone 2 --- Navigation and scenario control

-   [ ] Integrate Nav2.
-   [ ] Configure robot description, TF, odometry, and navigation
    parameters.
-   [ ] Create open-path and obstacle-course scenarios.
-   [ ] Implement scenario reset and goal submission.
-   [ ] Capture navigation outcomes and timing.

**Exit criteria:** A scripted test can launch a scenario, send a goal,
and collect a deterministic result.

### Milestone 3 --- Automated QA suite

-   [ ] Create Pytest fixtures and ROS 2 test clients.
-   [ ] Add sensor interface tests.
-   [ ] Add navigation tests.
-   [ ] Add perception tests if a perception node and ground truth are
    available.
-   [ ] Add fault-injection tests.
-   [ ] Generate JUnit reports and preserve failure logs.

**Exit criteria:** Tests run from a documented command and produce
reproducible reports.

### Milestone 4 --- Performance and CI regression

-   [ ] Capture latency, frequency, and resource metrics.
-   [ ] Establish measured baselines.
-   [ ] Add regression thresholds.
-   [ ] Configure a compatible CI runner.
-   [ ] Upload test artifacts on success and failure.

**Exit criteria:** A code change can trigger an automated test run and
produce a reviewable regression report.

### Milestone 5 --- AI-assisted failure analysis

-   [ ] Parse JUnit and structured logs.
-   [ ] Group related failures.
-   [ ] Generate evidence-linked summaries.
-   [ ] Recommend checks and follow-up tests.
-   [ ] Add human review and audit logging.

**Exit criteria:** The analyzer produces traceable suggestions without
changing test outcomes or making autonomous release decisions.

## 14. Getting Started

Because the final setup depends on the selected Isaac Sim release, ROS 2
distribution, host OS, and GPU, first document and verify that
compatibility combination.

A suggested initial workflow:

``` bash
# 1. Clone the repository
git clone <your-repository-url>
cd autonomous_robot_qa

# 2. Create a Python development environment
python3 -m venv .venv
source .venv/bin/activate

# 3. Install development dependencies
pip install -r requirements-dev.txt

# 4. Build the ROS 2 workspace
# Run this from a shell where the selected ROS 2 distribution is sourced.
cd ros2_ws
colcon build --symlink-install
source install/setup.bash
cd ..

# 5. Run fast tests (after implementing the relevant fixtures)
pytest -m "smoke" -v

# 6. Run a selected regression suite
pytest -m "sensors or navigation" -v
```

The repository URL, dependency file, ROS 2 packages, launch files, and
test fixtures must be created as part of implementation. These commands
are a proposed workflow, not a claim that they already run.

## 15. Definition of Done

The initial project can be considered demonstrable when:

-   A documented simulator and ROS 2 setup can be reproduced.
-   A mobile robot publishes the required simulated sensor data.
-   At least one navigation scenario can be run repeatedly.
-   Automated tests validate sensor interfaces and navigation outcomes.
-   At least one controlled fault is injected and its expected response
    is checked.
-   Test reports and relevant logs are saved as artifacts.
-   A CI workflow runs a selected regression suite on a compatible
    runner.
-   Results include environment details and measured metrics.
-   Any AI-generated failure analysis is evidence-linked and reviewed by
    a human.

## 16. Portfolio and Interview Demonstration

A concise demonstration should show:

1.  Isaac Sim scene and robot sensors.
2.  ROS 2 topics and navigation stack running.
3.  A successful navigation test.
4.  A deliberately injected sensor fault.
5.  Pytest detecting the failure and generating a report.
6.  CI regression output.
7.  Optional AI triage explaining the evidence and proposing next
    checks.

Include a short architecture diagram, a setup guide, sample test
reports, and a table of measured results. Clearly label simulated
results as simulation results.

### Suggested portfolio description

> Designed an automated robotics QA and validation framework using
> NVIDIA Isaac Sim, ROS 2, Nav2, and Pytest. The framework is intended
> to validate sensor interfaces, perception outputs, localization,
> navigation behaviour, and system performance across repeatable
> simulation scenarios. It includes controlled fault injection,
> regression reporting, and an optional evidence-grounded AI
> failure-triage module.

Use this description as a project objective until the corresponding
functionality has actually been implemented. After implementation,
rewrite it in the past tense and include verified test counts and
measured outcomes.

## 17. References

-   NVIDIA Isaac Sim documentation:
    https://docs.isaacsim.omniverse.nvidia.com/
-   ROS 2 documentation: https://docs.ros.org/
-   Nav2 documentation: https://docs.nav2.org/
-   Pytest documentation: https://docs.pytest.org/
-   GitHub Actions documentation: https://docs.github.com/actions

------------------------------------------------------------------------

**Maintainer note:** Keep this README synchronized with the code. Remove
planned features that are not pursued, mark incomplete modules clearly,
and replace all example thresholds and proposed outputs with results
from reproducible test runs.
