# SEL_HW4
Lab Exercise 4 - Software Engineering  
Course: Software Engineering  

Topic: Implementation and Testing of Software Using Behavior-Driven Development (BDD) Approach

## 1. Introduction and Objectives

The main goal of this lab is to gain practical familiarity with the Behavior-Driven Development (BDD) approach in the software development lifecycle.  
In BDD, system requirements are written as scenarios understandable by all team members (analyst, developer, tester) and these scenarios are directly used as acceptance tests.

In this project, a simple calculator class was implemented with the ability to perform the four basic arithmetic operations (addition, subtraction, multiplication, division) on two decimal numbers.

Key objectives:

1. Understanding the role of testing in the software development lifecycle.  
2. Learning and practically applying BDD using Cucumber and Gherkin.  
3. Establishing a direct connection between requirements and test cases.  
4. Understanding conceptual and practical differences between TDD and BDD.

## 2. Tools and Prerequisites

The following tools were used for this lab:

- Programming Language: Java  
- IDE: Visual Studio Code (VS Code)  
- Project and Dependency Management: Apache Maven  
- BDD Test Framework: Cucumber  
- Test Runner Framework: JUnit 4  

## 3. Lab Procedure

The implementation process based on the BDD cycle included the following steps:

### Step 1: Define Behavior (Write Feature File)

First, the expected behavior of the system was described in a `.feature` file using the Gherkin language. This file serves as both live documentation and executable project specification.

src/test/resources/com/example/calculator.feature
```Gherkin

Feature: Calculator
  As a user
  I want to perform basic arithmetic operations
  So that I can get the correct result

  Scenario Outline: Perform a calculation
    Given I have a calculator
    When I enter `operand1` and `operand2` with the operator `operator`
    Then the result should be `result`

    Examples:
    | operand1 | operator | operand2 | result |
    | 10.0     | +        | 5.0      | 15.0   |
    | 20.0     | -        | 8.0      | 12.0   |
    | 7.0      | *        | 6.0      | 42.0   |
    | 100.0    | /        | 10.0     | 10.0   |

  Scenario: Division by zero
    Given I have a calculator
    When I try to divide 10.0 by 0.0
    Then the operation should throw an exception
```

### Step 2: Implement Test Steps (Step Definitions)

For each step defined in the `.feature` file, a corresponding Java method was written. These methods act as "Glue Code" connecting textual scenarios to executable code.

src/test/java/com/example/CalculatorStepdefs.java
```Java

package com.example;

import io.cucumber.java.en.Given;
import io.cucumber.java.en.Then;
import io.cucumber.java.en.When;
import static org.junit.Assert.*;

public class CalculatorStepdefs {

    private Calculator calculator;
    private double result;
    private Exception thrownException;

    @Given("I have a calculator")
    public void i_have_a_calculator() {
        calculator = new Calculator();
    }
    // ... other methods ...
}
```

### Step 3: Create Test Runner

To allow Maven and JUnit to recognize and run Cucumber tests, a test runner class was created.

src/test/java/com/example/RunCucumberTest.java
```java

package com.example;

import io.cucumber.junit.Cucumber;
import io.cucumber.junit.CucumberOptions;
import org.junit.runner.RunWith;

@RunWith(Cucumber.class)
@CucumberOptions(plugin = {"pretty"})
public class RunCucumberTest {
    // This class must be empty
}
```

### Step 4: Initial Test Run and Observe Failures (Red Step)

After completing the above steps and before writing the main program code, tests were executed using `mvn test`.  
As expected in BDD, the tests failed because the `Calculator` class did not exist.  
This failure confirmed the correctness of the test infrastructure.

### Step 5: Implement Main Program Logic (Green Step)

At this stage, the `Calculator` class was implemented to satisfy the requirements defined in the scenarios.

src/main/java/com/example/Calculator.java
```Java

package com.example;

public class Calculator {
    public double calculate(double operand1, double operand2, String operator) {
        switch (operator) {
            case "+":

return operand1 + operand2;
            case "-":
                return operand1 - operand2;
            case "*":
                return operand1 * operand2;
            case "/":
                if (operand2 == 0) {
                    throw new IllegalArgumentException("Cannot divide by zero.");
                }
                return operand1 / operand2;
            default:
                throw new IllegalArgumentException("Invalid operator: " + operator);
        }
    }
}
```

## 4. Results

After implementing the main code, the tests were run again with `mvn test`.  
This time, all scenarios passed successfully, indicating full compliance of the software behavior with the defined scenarios.

```Bash

[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running com.example.RunCucumberTest
Scenario Outline: Perform a calculation        # com/example/calculator.feature:13
  Given I have a calculator                    # com.example.CalculatorStepdefs.i_have_a_calculator()
  When I enter 10.0 and 5.0 with the operator "+" # com.example.CalculatorStepdefs.i_enter_and_with_the_operator(java.lang.Double,java.lang.Double,java.lang.String)
  Then the result should be 15.0               # com.example.CalculatorStepdefs.the_result_should_be(java.lang.Double)
# ... (Output of the other scenarios)
Scenario: Division by zero                     # com/example/calculator.feature:18
  Given I have a calculator                    # com.example.CalculatorStepdefs.i_have_a_calculator()
  When I try to divide 10.0 by 0.0             # com.example.CalculatorStepdefs.i_try_to_divide_by(java.lang.Double,java.lang.Double)
  Then the operation should throw an exception # com.example.CalculatorStepdefs.the_operation_should_throw_an_exception()
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.580 s -- in com.example.RunCucumberTest
[INFO]
[INFO] Results:
[INFO]
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```

The `BUILD SUCCESS` output and `Failures: 0` clearly indicate that all five defined scenarios were executed successfully.

## 5. Conclusion

This lab clearly demonstrated the benefits of the BDD approach. By defining requirements as understandable scenarios, a common language was established among all team members.  
These scenarios not only served as project documentation but also automatically became acceptance tests, ensuring the system behaves correctly according to initial requirements.

The cycle "define behavior → observe test failure → write code → observe test success" enabled focused, goal-oriented software development with high confidence in the final product's quality.
