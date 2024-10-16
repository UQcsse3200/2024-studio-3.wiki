# Introduction 

This wiki will breakdown the whole UI of the map and how it works.

## Timer
A simple if else statement controls the color of the time left before the day ends. The time has a white label at first, but as time passes by it becomes yellow when the time left is less than 150 seconds. Once the timer reaches less than a minute, it turns red.

![updateTimerColor_diagram](https://github.com/user-attachments/assets/868e2702-bcb7-455b-bfb5-5b5ffda0de8f)

## Flicking timer
A function that flicks timer every 0.5 seconds.
 
![flickertimer_diagram](https://github.com/user-attachments/assets/738961c3-4d6a-476c-abd3-ab620890e55f)

## Background of components
"TextureRegionDrawable" is used to set the background of the stats like Day and cash. Below is one of the examples.

```
TextureRegionDrawable goldBackground = new TextureRegionDrawable(
        new TextureRegion(ServiceLocator.getResourceService().getAsset("images/box_background.png", Texture.class))
    );
    goldLabelContainer.setBackground(goldBackground);
```

## Icons displayed near the stats
The icons/images present near the stats of the player are added to the table as images from the "Image" class.  Below is an example.

```
goldImage = new Image(ServiceLocator.getResourceService().getAsset("images/coin.png", Texture.class));
    goldContentsTable.add(goldImage).size(35).padRight(0).padLeft(10);
```
