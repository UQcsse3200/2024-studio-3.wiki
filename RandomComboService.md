## Test Environment

- **Framework**: JUNIT 5
- **Dependencies**:
* `EventHandler`: Used to trigger events
* `RandomComboService`: Class being tested
* `ServiceLocator`: Manages services used throughout
* `Mockito`: Used to mock dependencies

## Test Cases
**1. testGetSelectedUpgrade**
* **Purpose**: To verify that `getSelectedUpgrade()` returns one of the upgrades
* **Setup**: Initialise `RandomComboService` with a mocked Eventhandler
* **Expected Outcome**: Returns a string that matches a valid upgrade


