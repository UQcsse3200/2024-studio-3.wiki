# Table of Contents

>[Introduction](#Introduction)
>
>
>&nbsp;&nbsp;&nbsp;[Station Animation Controller](#station-animation-controller)
>
>&nbsp;&nbsp;&nbsp;[Ingredient Station Handler Component](#ingredient-station-handler-component)
>
>&nbsp;&nbsp;&nbsp;[Fire Extinguisher Handler Component](#fire-extinguisher-handler-component)
>
>&nbsp;&nbsp;&nbsp;[Station Chopping Component](#station-chopping-component)
>
>&nbsp;&nbsp;&nbsp;[Station Collection Component](#station-collection-component)
>
>&nbsp;&nbsp;&nbsp;[Station Cooking Component](#station-cooking-component)
>
>&nbsp;&nbsp;&nbsp;[Station Item Handler Component](#station-item-handler-component)
>
>&nbsp;&nbsp;&nbsp;[Station Serving Component](#station-serving-component)


# Introduction
Components were developed for all the different types of stations for the game so that code could be generated and seperated into its constituent's parts.
[general uml stuff here prolly?] 

# Station Animation Controller
[stuff here]

[To Top](#table-of-contents)


# Ingredient Station Handler Component 

[To Top](#table-of-contents)

# Fire Extinguisher Handler Component
merge changes done in this wiki page here https://github.com/UQcsse3200/2024-studio-3/wiki/Fire-Extinguisher 
i dont remember what team worked on the fireextinguisher but we should probably just merge our wikis so its all in the same place 

[To Top](#table-of-contents)


# Station Chopping Component
[stuff here]

[To Top](#table-of-contents)
# Station Collection Component:
[stuff here]

[To Top](#table-of-contents)
# Station Cooking Component
[stuff here]

[To Top](#table-of-contents)
# Station Item Handler Component: merge changes done in this wiki page here? 
https://github.com/UQcsse3200/2024-studio-3/wiki/General-Stations-Overview 
[stuff here]

[To Top](#table-of-contents)
# Station Submission Component
The submission component is the station where the player can submits an item which will be marked against the criteria given from the selected customer.
It's initialised to retrieve the ticketDetails class so that it can be called to compare 

`    /**`
     `* On creation a listener for Submit Meal will be added to the station.`
     `*/`
    `@Override`
    `public void create() {`
        `entity.getEvents().addListener("Station Interaction", this::handleInteraction);`
        `bigTicket = ServiceLocator.getTicketDetails();`
    `}`

You can send  
[stuff here]

[To Top](#table-of-contents)