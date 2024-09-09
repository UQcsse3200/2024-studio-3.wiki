# Table of Contents

>[Introduction](#Introduction)
>
>[Coding Overview](#Coding-Overview)
>
>&nbsp;&nbsp;&nbsp;[Summary](#summary)
>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Rationale](#rationale)
>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Implementation Summary](#implementation-summary)
>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Usage Summary](#usage-summary)
>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Accessing LevelService](#accessing-levelservice)
>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Accessing the EventHandler](#accessing-the-eventhandler)
>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Triggering a New Level](#triggering-a-new-level)

# Introduction

The Level System is what defines the number of customers spawning depending on the level, and how 'difficult' each level should be - with 'difficulty' being defined as the number of interactions required to successfully get through the day, meaning levels with a 'higher difficulty' require more interactions in order for the player to get complete the day.

The back-end of the Level System is comprised of two parts, a `LevelService` and a `LevelComponent`. The `LevelService` acts as a way of globally handling and tracking events related to levels - mainly for triggering them. The `LevelComponent` acts as sort of spawn controller which is added to an `Entity` in order to control when and what customers are spawned on screen.

[To Top](#table-of-contents)

# Coding Overview

## UML Diagrams

![Sequence Diagram drawio](https://github.com/user-attachments/assets/d18c979d-3ead-493c-b78c-f67a3415951c)

Sequence Diagram showcasing how customers are spawned. This diagram is very simplified, and does not showcase certain stages such as registering events and initialising classes.

![UML Diagram drawio](https://github.com/user-attachments/assets/d0de1820-7d8b-45fb-869d-e8d2d92f33b1)

UML Diagram showing the relations between all classes involved in the Level System (NOTE: Does not contain any implemented interfaces)

[To Top](#table-of-contents)

## Summary

The Level System as a whole consists of two separate classes, `LevelService` and `LevelComponent`. The `LevelService` acts as a globally accessible service which can be registered to the `ServiceLocator` and allows for the control - triggering a levels spawning pattern and other related events - and tracking of various level related variables - e.g. what the current level is. This is done by having `LevelService` store an `EventHandler` as well as several private variables and methods. The two most important events that the `EventHandler` has listeners for is the `startLevel` and `startSpawning` events. The `startLevel` event calls the `levelControl()` method in the registered `LevelService` object. When `levelControl()` is called, it calculates what the spawn cap of the level should be, and then triggers the `startSpawning` event, which is parsed the spawn cap variable. The `startSpawning` event is related heavily to the `LevelComponent` class. 

The `LevelComponent` when added to an `Entity` makes it (the `Entity`) act as a spawn controller, controlling when customers spawn on screen and which customer spawns on screen. When the `startSpawning` event is triggered, the method `initSpawning()` is called. When called, this method ensures that all private variables in the `LevelComponent` object are set to default values and then calls a method called `toggleNowSpawning()`. When this method is called, a check present in the `update()` method now passes, which then allows for customers to be spawned. When customer spawning is allowed, a check is done to see if it has been three seconds since the last customer spawned, if another customer can be spawned (the spawn cap has not been reached yet) and if another customer can join the line up. If all of these conditions are true, then another customer is spawned. When the spawn cap is reached, then `toggleNowSpawning()` is called again, preventing anymore customer spawning from occurring.

[To Top](#table-of-contents)

### Rationale

In order to make a spawn controller, it was decided the best course of action would be to create a class that extends `Component`, as the `update()` method could be overwritten, which, when an instance of `LevelComponent` is added to an `Entity`, allows for easy asynchronous checks due to the `EntityService`. To be completely honest, I also had no other ideas of what possibly I could do and I had no idea about scheduling events. Oh well. Additionally, using a `Component` allowed for a factory design pattern to be used to instantiate a "spawning controller `Entity`."

Creating a new type of service for use with the `ServiceLocator` was done because it is a very robust and preexisting method of global access, with several other services already being implemented for similar purposes.

[To Top](#table-of-contents)

### Implementation Summary

Below is the constructor for the LevelService, which initialise some private variables, and most importantly registers some listeners.

![image](https://github.com/user-attachments/assets/16bd87f3-b280-4a55-aae0-2bd6ce53fc78)

The `levelControl()` method called by the `startLevel` event currently takes one parameter. All it does for now is limit the number of customers that spawn.

![image](https://github.com/user-attachments/assets/bf96a1d0-da60-45b2-ba3f-e7559c24276c)

This is in the `MainGameScreen` class, at the bottom of the constructor. The first two statements become more relevant in later photos.

![image](https://github.com/user-attachments/assets/87ef186e-7de7-49d1-8270-9fc18f533bb8)

This is from the `LevelComponent` class. The event `startSpawning`, if you remember, is triggered in `LevelService` by `levelControl()`

![image](https://github.com/user-attachments/assets/e39b9f41-7373-4fea-b7e0-03803c69bae7)

This is what the event `startSpawning` calls. This method basically just ensures that all private variables are reset, but most importantly, enabled spawning through the `toggleNowSpawning()` method.

![image](https://github.com/user-attachments/assets/c1b221d4-ba1b-400f-af28-72e451535c72)

Speaking of, here is the `toggleNowSpawning()` method

![image](https://github.com/user-attachments/assets/7b902e3e-bddd-4f87-a75f-2e7c5fd68fbb)

Now the reason why I use a `Component` in the first place is because the `Entity` class has a very nice method which is `update()` for asynchronous code which can be called constantly (I didn't know about `scheduledEvents`)

![image](https://github.com/user-attachments/assets/d02e8d85-fc23-4d28-8e76-4f6c16274acc)

And finally, in the `create()` method in `ForestGameArea`, the event `spawnCustomer` is registered (the event triggered during the hijacked `update()` method).

![image](https://github.com/user-attachments/assets/a08d093b-757b-4722-9d0f-215dfaa63e0c)

And this is what the `spawnCustomer()` method looks like, again, in the `ForestGameArea` class (it was conveniently already here)

![image](https://github.com/user-attachments/assets/01b085c4-0449-4f55-ba02-4f603a43c279)

[To Top](#table-of-contents)

### Usage Summary

#### Accessing LevelService

In order to access the `LevelService` then `ServiceLocator.getLevelService();` must be used, which returns the `LevelService`.

<ins>Example:</ins>

```
LevelService levelService = ServiceLocator.getLevelService();
```

#### Accessing the EventHandler

In order to access the `EventHandler`, use `.getEvents();`, which returns the `EventHandler` stored in `LevelService`. When accessed, the `EventHandler` has the standard methods, most importantly, `trigger()` and `addListener()`.

<ins>Example:</ins>

```
EventHandler eventHandler = levelService.getEvents();
eventHandler.addListener("exampleEvent", this::exampleMethod);
eventHandler.trigger("exampleEvent");
```

#### Triggering a new level

As previously outlined, in order to go to a new level, the event `startLevel` must be triggered. To trigger this event, an integer between 0 and 10 (inclusive) must be parsed. This event requires the existence of an `Entity` with the `LevelComponent` added to it, otherwise, no event will be triggered.

<ins>Example:</ins>

```
Entity spawnController = LevelFactory.createSpawnControllerEntity();
eventHandler.trigger("startLevel", 1);
```

[To Top](#table-of-contents)