### **Test Environment**

- **Framework:** JUnit 5
- **Dependencies:**
    - **DocketLineDisplay:** The main class under test.
    - **SpriteBatch:** Mocked to isolate rendering operations.
    - **ServiceLocator:** Manages the services used in the game.
    - **Texture:** Represents the texture used for the pin line image.
    - **Table, Image:** UI components used within the `DocketLineDisplay`.
    - **Stage:** Represents the rendering stage, where actors are added.

### **Test Cases**

**1. Initialisation Test**

- **Purpose:** Verify that the `DocketLineDisplay` is properly initialized and attached to the stage.
- **Setup:**
    - Instantiate a `DocketLineDisplay` object.
    - Mock necessary components, such as `SpriteBatch` and `Stage`.
    - Simulate the `create()` method call to initialise the UI component.
- **Expected Outcome:**
    - The `DocketLineDisplay` component should be correctly initialised.
    - The `table` and `pineLine` objects should be instantiated and added to the stage.
    - The pin line image should be correctly loaded from the resource service and added to the `table`.

**2. SpriteBatch Initialisation Test**

- **Purpose:** Ensure that the `SpriteBatch` used in the `DocketLineDisplay` is properly initialised and not `null`.
- **Setup:**
    - Mock the `SpriteBatch` object using Mockito.
    - Verify that the `SpriteBatch` object is correctly instantiated in the `DocketLineDisplay`.
- **Expected Outcome:**
    - The `SpriteBatch` object should be properly initialised and should not be `null`.

**3. Actor Addition Test**

- **Purpose:** Verify that actors (e.g., `pineLine`) are correctly added to the `table` and displayed on the stage.
- **Setup:**
    - Mock the `Texture` object and ensure it is loaded correctly by the `ServiceLocator`.
    - Call the `addActors()` method to add the pin line image to the `table`.
    - Verify that the `table` contains the `pineLine` actor.
- **Expected Outcome:**
    - The `pineLine` image should be correctly added to the `table`.
    - The `table` should be added to the stage, and its layout should be correctly set.

**4. Z-Index Management**

- **Purpose:** Verify that the `DocketLineDisplay` component has the correct Z-index for rendering order.
- **Setup:**
    - Instantiate the `DocketLineDisplay` component.
    - Retrieve the Z-index using the `getZIndex()` method.
- **Expected Outcome:**
    - The Z-index should be set to `2f`, ensuring that the `DocketLineDisplay` is rendered in the correct order relative to other UI components.

**5. Disposal of Resources**

- **Purpose:** Ensure that the `DocketLineDisplay` component properly disposes of resources and cleans up the `table`.
- **Setup:**
    - Instantiate the `DocketLineDisplay` component and call the `create()` method.
    - Call the `dispose()` method to simulate the cleanup process.
- **Expected Outcome:**
    - The `table` object should be cleared, and its children should be removed.
    - The component should not retain any references, and no memory leaks should occur.

### **Error Handling**

- **Purpose:** Ensure that the `DocketLineDisplay` class handles cases where resources (e.g., textures) are not available, logging appropriate warnings and avoiding exceptions.
- **Scenario:** Test what happens if the texture for the pin line cannot be loaded. Ensure that the application doesn't crash and logs a suitable warning.

### **Visual Verification**

- **Purpose:** While primarily tested through unit tests, visual verification may be necessary to confirm that the pin line is correctly displayed on the screen.
- **Scenario:** Manually verify that the `pineLine` image is visually displayed in the correct position on the screen during gameplay.

The following video demonstrates the resizing functionality added to DocketLineDisplay. 

https://github.com/user-attachments/assets/446cf6c1-a8ab-4ce3-98c5-55e1bff139b9

