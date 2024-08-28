Customers created by Team 8

# **Description**
Sprites from: https://deepdivegamestudio.itch.io/animalassetpack



# **Customer.JSON**
Each customer will contain information rooted from a Customer.JSON file, within core/assets/images. Each customer contains several characteristics such as patience/wait time, food preferences (i.e. what the player will need to cook up to satisfy them), and a reputation meter. An example of one such customer file is seen below

`"Gorilla": {
    "name": "Hank",
    "countDown": 20,
    "patience": 100,
    "spawnTimer": 100,
    "preference": 0,
    "reputation": 100,
    "texture": "images/animal_images/gorilla.png"
  },`

We chose to use JSON files to represent the customer data as it is a future-proof method of data containment, so that if any drastic changes throughout development occur, this data will not have to be rebuilt from the ground up.

# **Sprites**
The sprites for the customers were downloaded from DeepDiveStudio's [Animal Asset Pack](https://deepdivegamestudio.itch.io/animalassetpack). For example, the sprite sheet of the Gorilla (Hank) is seen below:
![HulkingGorillaIdleSide](https://github.com/user-attachments/assets/5f55fb9a-4201-4600-9d60-6aa77050bc37)

The following customer types have been implemented: Gorilla, Goose, Wolf, Monkey, Goat