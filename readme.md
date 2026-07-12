# HyperExecute Configuration and CLI Tasks Documentation

## TASK 1: HyperExecute YAML Configuration Fixes and Improvements

### Objective

Analyze the incorrect HyperExecute YAML configuration, identify configuration issues, and update the YAML file to make the test execution work correctly on the HyperExecute platform.

---

## Changes Made in YAML Configuration

| # | Change | Incorrect Configuration | Correct Configuration | Reason |
|---|---|---|---|---|
| 1 | Added runtime configuration | Runtime configuration was missing | ```yaml<br>runtime:<br>  language: java<br>  version: "11"<br>``` | Specifies the execution environment. HyperExecute uses this information to provision the correct Java runtime. Without this, execution may use an unexpected default environment. |
| 2 | Fixed concurrency key spelling | `conCurrency: 1` | `concurrency: 1` | YAML keys are case-sensitive. `conCurrency` is not recognized as a valid HyperExecute configuration key. |
| 3 | Improved environment variable handling | ```yaml<br>env:<br>  TOKEN: anvdegtod-asdaasda0asda-asda<br>``` | ```yaml<br>env:<br>  TOKEN: ${TOKEN}<br>``` | Avoids storing sensitive credentials directly inside YAML. The value is fetched from an environment variable during execution. |
| 4 | Fixed YAML formatting for environment variables | `env: TOKEN: value` | ```yaml<br>env:<br>  TOKEN: ${TOKEN}<br>``` | YAML requires proper indentation for nested structures. The corrected format avoids parser issues and improves readability. |
| 5 | Updated test discovery command | Used multiple grep, awk, and sed commands with unreliable XML parsing | ```bash<br>grep 'test name' xml/testng_win.xml | sed 's/.*name="//;s/".*//' <br>``` | Extracts TestNG test names directly from XML attributes instead of depending on XML spacing or formatting. |
| 6 | Improved XML extraction approach | `awk '{print $2}'` | Used `sed` extraction | XML is not a space-delimited format. Using awk depends on formatting and can fail if XML structure changes. |
| 7 | Removed unnecessary Maven dependency resolution | ```yaml<br>pre:<br>  - mvn dependency:resolve<br>``` | Removed | Maven automatically resolves dependencies during build execution. Running dependency resolution separately increases execution time unnecessarily. |
| 8 | Removed Maven local repository option | `-Dmaven.repo.local=./.m2` | Removed | Custom Maven repository configuration is not required. Incorrect paths can cause dependency resolution failures. |
| 9 | Fixed Maven command structure | `mvn test ... dependency:resolve` | `mvn test -Dplatname=win -DselectedTests=$test` | `dependency:resolve` is a Maven goal and should not be combined with the test lifecycle command. |
| 10 | Fixed dynamic test selection argument | Incorrect quoting/backticks around `$test` | `-DselectedTests=$test` | `$test` is dynamically populated by HyperExecute during autosplit execution. Incorrect escaping prevents variable substitution. |

---

## Final Result

After updating the YAML:

- YAML validation passed successfully.
- Pre stage executed successfully.
- Test discovery stage completed successfully.
- Tests executed on Windows environment.

---

# TASK 2: Environment Variable Configuration and Access

## Objective

Define a custom environment variable in YAML, print its value before execution, and access the same variable inside a Java test case.

---

## Implementation

### 1. Define Environment Variable in YAML

Added a custom environment variable:

```yaml
env:
  ENVIRONMENT: staging
```

---

### 2. Print Environment Variable in Pre Steps

Added a pre-execution command:

```yaml
pre:
  - echo %ENVIRONMENT%
  - echo Environment is $ENVIRONMENT
```

This prints the variable value before test execution starts.

Example HyperExecute log:

```
Environment is staging
```

---

### 3. Access Environment Variable in Java Test

Java code:

```java
public static String environment = System.getenv("ENVIRONMENT");

System.out.println("test1_Running tests in environment: " + System.getenv("ENVIRONMENT"));
```

---

## Result

The environment variable was successfully:

- Defined in HyperExecute YAML.
- Printed during the pre-execution stage.
- Accessed and displayed during test execution.

---

# TASK 3: Test Failure and Retry Configuration

## Objective

Create a deterministic failing test case and verify that HyperExecute automatically retries the failed test.

---

## Implementation

Added an intentional assertion failure:

```java
    @Test(description = "To Do App on React App")
    public void test1_element_addition_1() throws InterruptedException {

        Assert.fail("Intentional failure for HyperExecute retry.");
```

The failure is intentional and deterministic, ensuring the retry mechanism can be verified.

---

## Retry Configuration in YAML

Configured retry settings:

```yaml
retryOnFailure: true
maxRetries: 2
```

---

## Execution Flow

1. Test execution starts.
2. The test fails due to the intentional assertion failure.
3. HyperExecute detects the failure.
4. The failed test is retried automatically.
5. Retry attempt is visible in HyperExecute dashboard logs.

---

## Result

Verified that:

- Failure was detected.
- Retry was triggered automatically.
- Retry execution appeared in HyperExecute logs/dashboard.

---

# TASK 4: Linux Command Line Operations

## Objective

Use Linux command-line tools (`grep`, `awk`, `sed`) for log processing and combine commands using pipes.

---

# 1. grep Command

## Purpose

Search a file and display only lines containing a specific keyword.

Example:

```bash
$ grep "FAIL" hyperexecute-cli.log
{"level":"info","time":"2026-07-12T14:14:15.017+0530","caller":"jobmanager/JobSummaryManager.go:54","msg":"\n\u001b[101m FAILED \u001b[0m\n"}
{"level":"info","time":"2026-07-12T17:13:47.484+0530","caller":"jobmanager/JobSummaryManager.go:54","msg":"\n\u001b[101m FAILED \u001b[0m\n"}
{"level":"info","time":"2026-07-12T17:24:43.971+0530","caller":"jobmanager/JobSummaryManager.go:54","msg":"\n\u001b[101m FAILED \u001b[0m\n"}
{"level":"info","time":"2026-07-12T19:47:12.880+0530","caller":"jobmanager/JobSummaryManager.go:54","msg":"\n\u001b[101m FAILED \u001b[0m\n"}


```

## Explanation

- Searches the `hyperexecute-cli.log` file.
- Displays only lines containing the word `FAIL`.
- Useful for finding failed test executions quickly.


---

# 2. sed Command

## Purpose

Perform find-and-replace operations in a file.

Example:

```bash
sed 's/staging/production/g' hyperexecute-cli.log
```

## Explanation

- Finds all occurrences of `staging`.
- Replaces them with `production`.
- `g` replaces all matches in each line.

Example:

Before:

```
Environment=staging
```

After:

```
Environment=production
```

---

# 3. awk Command

## Purpose

Extract specific columns from a space-delimited file.

Example:

```bash
awk '{print $2}' hyperexecute-cli.log
```

## Explanation

For a log line:

```
2026-07-12 ERROR Test_1 FAIL
```

Columns are:

```
$1        $2      $3       $4
2026-07-12 ERROR  Test_1   FAIL
```

`$2` prints only the second column:

```
ERROR
```

---

# 4. Pipe (`|`) Command

## Purpose

Combine multiple commands by passing output from one command as input to another.

Example:

```bash
$ grep "FAIL" hyperexecute-cli.log | awk '{print $2}'
FAILED
FAILED
FAILED
FAILED

```

## Explanation

Execution flow:

1. `grep` searches the log file and returns only failed entries.
2. The output is passed to `awk`.
3. `awk` extracts the second column from those lines.

---

