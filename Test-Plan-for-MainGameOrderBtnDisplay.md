# MainGameOrderBtn Test Plan

### **Test Environment**

- **Framework:** JUnit 5
- **Dependencies:**
    - **MainGameOrderBtnDisplay:** The main class under test.
    - **ServiceLocator:** Manages the services used in the game.
    - **RenderService, DocketService, EventHandler:** Mocked services to isolate the class under test.
    - **Stage, OrthographicCamera, Viewport:** Mocked components of the rendering system.
    - **Entity:** Represents the game entity to which the `MainGameOrderBtnDisplay` component is attached.

### **Test Cases**

**1. Initialisation Test**

- **Purpose:** Verify that `MainGameOrderBtnDisplay` is properly initialised and attached to the entity.
- **Setup:**
    - Mock the `RenderService` and its `Stage` component.
    - Instantiate `MainGameOrderBtnDisplay` and attach it to an `Entity`.
    - Simulate the `create()` method call to initialise the UI component.
- **Expected Outcome:**
    - The `MainGameOrderBtnDisplay` component should be correctly initialised and attached to the `Entity`.
    - The button should be properly positioned on the screen as expected.
    - The `table` object should be instantiated and attached to the stage.

**2. Button Creation and Click Event**

- **Purpose:** Ensure that the "Create Order" button is created correctly and triggers the appropriate event when clicked.
- **Setup:**
    - Initialise the `MainGameOrderBtnDisplay` component and simulate the `create()` method call.
    - Access the `table` object to verify that it contains the button.
    - Simulate a button click and verify the event trigger.
- **Expected Outcome:**
    - The "Create Order" button should be created and added to the `table`.
    - When clicked, the button should trigger the `"createOrder"` event.
    - The `pressed` state should be set to `true` during the button press and reset to `false` after the event is triggered.

**3. Entity Association Test**

- **Purpose:** Verify that the `MainGameOrderBtnDisplay` component is correctly associated with its `Entity`.
- **Setup:**
    - Instantiate an `Entity` and attach the `MainGameOrderBtnDisplay` component to it.
    - Simulate the `create()` method call.
- **Expected Outcome:**
    - The `MainGameOrderBtnDisplay` component should be correctly associated with the `Entity`.
    - The `getEntity()` method should return the correct `Entity` instance.

**4. Disposal of Button Display**

- **Purpose:** Ensure that the `MainGameOrderBtnDisplay` component is properly disposed of and that resources are cleaned up.
- **Setup:**
    - Initialise the `MainGameOrderBtnDisplay` component and simulate the `create()` method call.
    - Call the `dispose()` method to clear resources.
- **Expected Outcome:**
    - The `table` object should be cleared, and its children should be removed.
    - The component should not retain any references, and no memory leaks should occur.

**5. Button State Management**

- **Purpose:** Test the state management of the button during and after the click event.
- **Setup:**
    - Initialise the `MainGameOrderBtnDisplay` component and simulate the `create()` method call.
    - Simulate a button click.
    - Access the `pressed` state before, during, and after the click event.
- **Expected Outcome:**
    - The `pressed` state should be correctly managed, being `true` during the click event and reverting to `false` afterward.

### **Error Handling**

- The test plan should include scenarios where the button is not present or the stage fails to initialise, ensuring that `MainGameOrderBtnDisplay` does not throw exceptions and logs appropriate warnings.

### **Visual Verification**

- Ensure that the button is visually displayed in the correct position on the screen.