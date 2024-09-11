## 1. Introduction
This test plan outlines the test cases for the MoralDecisionDisplay class. This class is responsible for displaying the screen where the player is to make their moral decision that will impact future levels. 

## 2. Test Objectives
- Verify the correct initialization of the MoralDecisionDisplay class


## 3. Test Cases

### 3.1 Valid Initialisation
#### 3.1.1 Valid Initialization
- **Test Method:** `testToggleVisibility_Hide()`
- **Objective:** Verify that the MoralDecisionDisplay class does not initialise when a game is started.
- **Expected Result:** The component should not initialise.

## 4. Test Execution
All tests should be executed as part of the test suite in InventoryComponentTest.java. The testing framework (JUnit) will report on the success or failure of each test case.

## 5. Conclusion
This test plan covers the functionality of the MoralDecisionDisplay class, including initialisation. Successful execution of test cases will provide confidence in the robustness and correctness of the MoralDecisionDisplay implementation.