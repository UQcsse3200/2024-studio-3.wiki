# Dependencies
* `ActiveAnimalsManager`: The singleton class being tested, which manages a set of active animals in the game.
* `GameTime`: A service that mimics and controls the time of the game.
* `EventListener0`: To ensure that the right events are triggered, a mocked event listener is used.
* `ServiceLocator`: Registers services used in the game to isolate the class being tested.
* `GameExtension`, `MockitoExtension`: These are JUnit extensions that allow for game-specific configuration and Mockito functionality.

# Implementation
* `setUp()`: To guarantee test independence, the active animals set is cleaned and the singleton instance of ActiveAnimalsManager is fetched prior to each test.
* `testSingletonInstance()`: This test ensures that ActiveAnimalsManager follows the singleton design pattern by asserting that two calls to getInstance() return the same instance.
* `testAddAnimal(`): The test checks that when an animal (e.g., "Monkey") is added to the manager, it appears in the active animals set.
* `testRemoveAnimal()`: It verifies that an animal (e.g., "Gorilla") added to the active animals set can be successfully removed.
* `testGetActiveAnimals()`: The test ensures that the getActiveAnimals() method returns the correct set of active animals, containing only the animals that have been added.