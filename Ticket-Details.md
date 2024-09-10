# Introduction

The ticket details is where information of the current order being considered by the player is stored. It keeps track of three details of each ticket: 
1. The order number 
2. The recipe name 
3. The time left on the order 

The ticket details will be retrieved from the Station Serving Component once a submission has been made. Further details of this can be seen [here](https://github.com/UQcsse3200/2024-studio-3/wiki/Station-Components#station-serving-component).

Here is an image below of a list of tickets. In this example, it is the last ticket, Order 1, would be getting saved in TicketDetails. 

![image](https://github.com/user-attachments/assets/024b6265-4801-4538-9c15-28bf73ecbf31)



![image](https://github.com/user-attachments/assets/80266465-37fc-4b23-ac95-404c0ce4d50b)

To go into more detail of the format of values being saved, take the following example: 

currentOrderNumber = "1"

currentMeal = "fruitsalad" 

currentTimeLeft = "10" 