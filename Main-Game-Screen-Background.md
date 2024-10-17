## Overview
The background of the main game screen should reflect some of the world outside the restaurant, and tie in with the outer game story. This background shows the front of _Beastly Bistro_ and the back area / gardens outside.

## Development
Original inspiration came from this image:

![](https://github.com/UQcsse3200/2024-studio-3/raw/main/source/core/assets/images/Cutscenes/Beastly_Bistro_Background.png)
https://github.com/UQcsse3200/2024-studio-3/wiki/Cutscenes

This gave a rough idea as to the design of the restaurant and mood, so that design would be consistent across the game

### First Pass
![First Render](https://github.com/user-attachments/assets/0e73b4e7-868a-49bd-b425-c8bbe4a2b2ec)

This was the first attempt at a concept for the game background, incorporating with the plans of the resized map and ticket line as worked on by Team 7 in Sprint 3

### Second Pass
Once the map resize had been completed, the background had to be resized to fit the final dimensions. This was decided as the final iteration of the piece.
![Second Render](https://github.com/user-attachments/assets/5d34e9f6-05ef-4303-89d3-067eeed95645)

### Background Implementation
The background acts as a UI component, and instead of rendering behind the game area, instead each background image involves a transparent window over where the game area sits and loads on top of it. This ensures that while resizing, the map will always load within the confines of the outside restaurant. The game area will always (within reasonable bounds) render the whole width of the restaurant area, however depending on the ratio of the game window, can render with black bars above and below the game area (between the edge of the game area and the edge of the transparent window). Although not perfect, his was the most effective way of mitigating the visual impact of the different resizing functions used by the background component and the game area itself.

![No Black Bars](https://github.com/user-attachments/assets/020bf7e1-4394-4e3e-9816-098012ae164a)
_Game window's ratio loads game area perfectly_

![Black Bars](https://github.com/user-attachments/assets/e8e3772f-435c-4529-8a2f-6b7362a5759e)
_Game window's ratio loads game area with added white space_

## Daylight Cycle
### Implementation
While the background alone was a major enhancement to the completeness of the game area, main game functionality revolves around the "day-night" cycle which drives much of the story. As such, we wanted the background to reflect this and visually transition the world from day to night - as would happen in a real restaurant.

This involved creating 36 different variations of the background at different stages of the day. Through doing this, implementing the background as a UI component meant:

1. The front wall of the shop loads with the background (rather than the back wall which loads as a part of the game area). This means that colour and shadow changes to the exterior wall could be easily updated as a part of the background

2. As a UI Component (and consequently a Component), the update() function could be overridden to accomodate this change (and didn't need to be exclusively called)

~~Based on the predetermined 5 minute day length, each image is set as the background for ≈8.3 seconds (300s/36) before updating to the next image in the sequence.~~

Edit (Sprint 4): Each image is now set as the background for 7.5 seconds (300s/40) before updating. This ensures the final frame is reached earlier and the restaurant is set at "night" for longer

```
@Override
    public void update() {
        if (!lastFrame) {
            long elapsedTime = TimeUtils.timeSinceMillis(timeSinceLastUpdate);
            long elapsedTimeSecs = elapsedTime/1000;
            //if time to update
            if (elapsedTimeSecs >= this.timePerFrame) {
                this.currentImageIndex++;
                this.currentImage = BACKGROUNDTEXTURES[currentImageIndex];
                this.timeSinceLastUpdate = TimeUtils.millis();
                table.clear(); //clears current background
                setBackground(); //sets background to new image
                System.out.println("Updated background to " + this.currentImage);
                if (currentImageIndex >= 35) {
                    this.lastFrame = true; //stops updating when hits last frame of cycle
                }
            }
        }
    }
```



### All Background Assets
All images used in the day->night effect:

![1 0](https://github.com/user-attachments/assets/4fef546e-fec7-4139-8fc7-3c0d79711b26)
![1 5](https://github.com/user-attachments/assets/83ee76fa-aafe-4793-b44b-a176954f9415)
![2 0](https://github.com/user-attachments/assets/a0d5aa75-8c3c-4719-9269-9505e24524b9)
![2 5](https://github.com/user-attachments/assets/a109feea-ca70-4027-9c3f-00ab781749e0)
![3 0](https://github.com/user-attachments/assets/707328f6-9418-4cf8-b02c-2a268276f90e)
![3 5](https://github.com/user-attachments/assets/d968a5c7-02db-46be-9317-f6d0c52ecca4)
![4 0](https://github.com/user-attachments/assets/361fc7f9-90e6-49b3-aacf-6e2c8814d54e)
![4 5](https://github.com/user-attachments/assets/1ecd5508-5bb1-4f3a-bce3-41c696240542)
![5 0](https://github.com/user-attachments/assets/676f4955-5442-427e-b5fd-3e3e82316afe)
![5 5](https://github.com/user-attachments/assets/88265b7f-66ed-4071-9bf9-5ca7139b5f05)
![6 0](https://github.com/user-attachments/assets/384f252f-d6b2-408a-9b3c-69d444dcefec)
![6 5](https://github.com/user-attachments/assets/9e02509a-5c08-49f3-abb2-c99271979937)
![7 0](https://github.com/user-attachments/assets/569f2120-7737-4f28-aa0a-d948616debcf)
![7 5](https://github.com/user-attachments/assets/f30a88b0-c568-4cf8-8976-3af7c5bef6d5)
![8 0](https://github.com/user-attachments/assets/6743ff15-b96e-4a69-8eaf-a570c9104bb8)
![8 5](https://github.com/user-attachments/assets/e7cdfe7b-7f05-434f-96f8-ae318a383207)
![9 0](https://github.com/user-attachments/assets/5a59d13e-fbc0-415a-ad44-85c074cc6948)
![9 5](https://github.com/user-attachments/assets/491c02c0-0f18-46e6-b819-903f3e94901b)
![10 0](https://github.com/user-attachments/assets/6965fcb5-f64e-4cbf-982a-00820ad6c2d8)
![10 5](https://github.com/user-attachments/assets/2dcf3af7-d543-493b-a64d-5ed6095052ef)
![11 0](https://github.com/user-attachments/assets/b293e7c2-fe91-47c6-b7dc-f58e35b49aea)
![11 5](https://github.com/user-attachments/assets/6b54365f-8892-435b-8c4b-327c5496de95)
![12 0](https://github.com/user-attachments/assets/e0c7b04e-1f7d-4718-ad57-d3e3d64bee1b)
![12 5](https://github.com/user-attachments/assets/1f46728d-9075-4fbf-9c80-a3f437926903)
![13 0](https://github.com/user-attachments/assets/9f4c4cf7-88e9-4b2a-a0f0-9e2bf5973f71)
![13 5](https://github.com/user-attachments/assets/9dbeb0e4-e037-4553-993f-a29ed0fca7a8)
![14 0](https://github.com/user-attachments/assets/c98518cd-6688-4bcd-8181-f90f7ca73897)
![14 5](https://github.com/user-attachments/assets/5cf9203b-c77d-4d14-9740-2899ec4856cc)
![15 0](https://github.com/user-attachments/assets/3c6bae67-110a-4273-b7e6-a5332fc6be4b)
![15 5](https://github.com/user-attachments/assets/a65a54ed-10d8-4fdb-95a0-cca424b8b845)
![16 0](https://github.com/user-attachments/assets/256514f5-f4ec-4121-87b3-db54962cdb2c)
![16 5](https://github.com/user-attachments/assets/b9d9b01a-1a57-4866-9e7a-ac3f3cf97aa1)
![17 0](https://github.com/user-attachments/assets/e42884ee-7cf1-4007-8c1d-41b05048dde5)
![17 5](https://github.com/user-attachments/assets/b8789771-c3ca-47b8-a00e-dbf44de0cf9b)
![18 0](https://github.com/user-attachments/assets/2cb7ef44-1f46-4a51-bd75-b16b116a0d08)
![18 5](https://github.com/user-attachments/assets/90f31479-e247-404b-a7d1-a213cd0352b1)
