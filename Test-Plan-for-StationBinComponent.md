# Test Environment
* **Framework:** JUnit4
* **Objects Used:** Bin
# Test Cases - Testing StationBinComponent
## Bin Does Not Accept Non-Default Interaction
### Purpose:
The purpose of this test is to verify that the `stationBinComponent` does not remove items from the players inventory when a non-default interaction occurs. 
### Test Method:
`TestBinDoesntAcceptNonDefaultInteraction()
### Expected Outcome:
* The players inventory should still contain the item after a non default interaction.
* The item should remain registered in the `EntityService`

