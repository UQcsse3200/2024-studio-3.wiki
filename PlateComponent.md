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
The PlateComponent is a core game component designed to manage the behavior of plates within the game environment, inspired by mechanics from games like Overcooked. This component allows plates to be picked up, washed, and used to hold items, mimicking Overcook plates behavior. The PlateComponent is interactable.

Key functionalities include:

	•	Handling the state of the plate (clean, dirty, in use, being washed).
	•	Managing the addition and removal of items on the plate.
	•	Integrating time-based actions like washing with the game’s GameTime service.

Here and there will update soon

# Coding

## UML
Below is Rough UML Diagram of related components of the PlateComponent for reference.
![UML DIagramPlateComponent](https://github.com/user-attachments/assets/fa3dce70-ab06-41dc-af74-1b2150c46329)

## Usage summary

Here and there will update soon

## Description

Here and there will update soon

## Coding Choices

Here and there will update soon

## Inspiration and Theory

The design of the PlateComponent is inspired by the game Overcooked, where players must wash, serve and work around the limit of the plates. Plates are interactable in Overcooked.

The PlateComponent follows the ECS pattern, where behavior is defined by components attached to entities. This decouples functionality and allows for flexible and reusable game mechanics.

The plate’s state transitions between DIRTY, CLEAN, IN_USE, and BEING_WASHED, each state triggering different interactions and constraints.

The PlateComponent also uses GameTime via ServiceLocator for some tasks such as washing duration;

Here and there will update soon
- Papas Pizzeria && Overcooked