# Table of Contents

>[Introduction](#Introduction)
>
>[Coding](#Coding)
>
>&nbsp;&nbsp;&nbsp;[UML](#uml)
>
>&nbsp;&nbsp;&nbsp;[Usage Summary](#usage-summary)
>
>&nbsp;&nbsp;&nbsp;[Description](#description)
>
>&nbsp;&nbsp;&nbsp;[Coding Choices](#coding-choices)
>
>&nbsp;&nbsp;&nbsp;[Introduction](#introduction-1)
>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Inspiration and Theory](#inspiration-and-theory)
>

# Introduction
The `PlateComponent` is  game component designed to manage the behavior of plates within the game environment, inspired by mechanics from games like Overcooked. The `PlateComponent` is interactable.

Key functionalities include:

       •	Spawning individual plates with id.
       •	Handling the state of the plate (clean, dirty). 

# Coding

## UML
Below is Rough UML Diagram of related components of the `PlateComponent` for reference.

![image](https://github.com/user-attachments/assets/53c9d40a-4e74-4b05-b021-863c65b99d26)

## Usage summary
To spawn a PlateComponent, the ItemFactory method createPlate() can be used to create a plate with id of 0. In game, this is done as part of the [Dishwasher Component](https://github.com/UQcsse3200/2024-studio-3/wiki/Miscellaneous-Stations) functionality. 

![Screenshot from 2024-10-17 14-21-09](https://github.com/user-attachments/assets/8ac7a2db-cac4-404f-8191-938e2146bbb0)

![Screenshot from 2024-10-17 14-21-16](https://github.com/user-attachments/assets/6188e79c-ae0e-4011-89a2-ab7f7b3d2ae1)

## Coding Choices
`Entity Component System` is utilized for the code to be rendered on screen and also backend. The `PlateComponent` extends `ItemComponent` as it was added to an entity. They are able to be interacted with (pick up, put down on a bench, etc) as required by the Meal Creation cycle. 

## Inspiration and Theory

The design of the `PlateComponent` is inspired by the game Overcooked, where they are interactable items. 

As per picture below we can see plates are can be picked up and put on benches.

<img width="878" alt="image" src="https://github.com/user-attachments/assets/0985b3dd-ff89-465a-8712-0df0fee56d58">

The PlateComponent follows the ECS pattern, where behavior is defined by components attached to entities. This decouples functionality and allows for flexible and reusable game mechanics.

The plate’s state transitions between DIRTY and CLEAN, each state triggering different interactions and constraints.