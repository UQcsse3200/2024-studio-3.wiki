# Table of Contents

# Introduction

The Level System is mostly the combination of a 

# Coding Overview

## NOTE: The spawning stuff is temporary for now, until proper customer spawning code is provided

## Summary

So we got `LevelService`, which has some private variables and public methods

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


