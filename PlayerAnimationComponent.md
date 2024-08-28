# Introduction
The PlayerAnimationComponent class handles the player's animations in the game, allowing the player character to display different animations based on movement direction. This component is essential for providing visual feedback to the player, making the game feel more dynamic and responsive.

## Key Features 
* **Animation Handling**: The component manages animations for different directions (up, down, left, right).
* **State-Based Animation**: Animations change based on the player's movement state (e.g., standing still, walking).
* **Rendering**: The component is responsible for rendering the current animation frame based on the player's movement.
* **Resource Management**: Proper disposal of resources like the SpriteBatch to prevent memory leaks.

## Code Breakdown

The PlayerAnimationComponent class extends the Component class and is part of the com.csse3200.game.components.player package. It leverages LibGDX classes like Animation, Texture, SpriteBatch, and TextureRegion to handle and render animations.

### Constructor

```java
public PlayerAnimationComponent() {
    batch = new SpriteBatch();
    // Load your frames as textures
    Texture walkDownSheet = new Texture("images/player/boy_down_1.png");
    Texture walkUpSheet = new Texture("images/player/boy_up_1.png");
    Texture walkLeftSheet = new Texture("images/player/boy_left_1.png");
    Texture walkRightSheet = new Texture("images/player/boy_right_1.png");

    // Create arrays of frames for each direction
    Array<TextureRegion> walkDownFrames = new Array<>();
    walkDownFrames.add(new TextureRegion(walkDownSheet));
    walkDownFrames.add(new TextureRegion(new Texture("images/player/boy_down_1.png")));
    walkDownFrames.add(new TextureRegion(new Texture("images/player/boy_down_2.png")));

    Array<TextureRegion> walkUpFrames = new Array<>();
    walkUpFrames.add(new TextureRegion(walkUpSheet));
    walkUpFrames.add(new TextureRegion(new Texture("images/player/boy_up_1.png")));
    walkUpFrames.add(new TextureRegion(new Texture("images/player/boy_up_2.png")));

    Array<TextureRegion> walkLeftFrames = new Array<>();
    walkLeftFrames.add(new TextureRegion(walkLeftSheet));
    walkLeftFrames.add(new TextureRegion(new Texture("images/player/boy_left_1.png")));
    walkLeftFrames.add(new TextureRegion(new Texture("images/player/boy_left_2.png")));

    Array<TextureRegion> walkRightFrames = new Array<>();
    walkRightFrames.add(new TextureRegion(walkRightSheet));
    walkRightFrames.add(new TextureRegion(new Texture("images/player/boy_right_1.png")));
    walkRightFrames.add(new TextureRegion(new Texture("images/player/boy_right_2.png")));

    // Create animations for each direction
    walkDownAnimation = new Animation<>(0.1f, walkDownFrames, Animation.PlayMode.LOOP);
    walkUpAnimation = new Animation<>(0.1f, walkUpFrames, Animation.PlayMode.LOOP);
    walkLeftAnimation = new Animation<>(0.1f, walkLeftFrames, Animation.PlayMode.LOOP);
    walkRightAnimation = new Animation<>(0.1f, walkRightFrames, Animation.PlayMode.LOOP);

    // Set the standing frame (when the player is not moving)
    standingFrame = walkDownFrames.get(0);
}

```

### Animation Update 

The update() method determines the player's current movement direction based on the velocity provided by the PhysicsComponent. It selects the appropriate animation frame or the standing frame if the player is not moving.

```java
@Override
public void update() {
    stateTime += Gdx.graphics.getDeltaTime();

    Vector2 velocity = entity.getComponent(PhysicsComponent.class).getBody().getLinearVelocity();

    TextureRegion currentFrame;
    if (velocity.y > 0) {
        currentFrame = walkUpAnimation.getKeyFrame(stateTime);
    } else if (velocity.y < 0) {
        currentFrame = walkDownAnimation.getKeyFrame(stateTime);
    } else if (velocity.x < 0) {
        currentFrame = walkLeftAnimation.getKeyFrame(stateTime);
    } else if (velocity.x > 0) {
        currentFrame = walkRightAnimation.getKeyFrame(stateTime);
    } else {
        currentFrame = standingFrame;
    }

    render(currentFrame);
}

```
### Rendering 

The render() method is called to draw the current frame on the screen. It uses a SpriteBatch to batch and draw the textures efficiently.

```java
public void render(TextureRegion currentFrame) {
    batch.begin();

    Vector2 position = entity.getPosition();
    Vector2 scale = entity.getScale();
    batch.draw(currentFrame, position.x, position.y, scale.x, scale.y);

    batch.end();
}


```
