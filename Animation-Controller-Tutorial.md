Prerequisite for this tutorial: [[Controllers|controller-tutorial]]

- Switch the interface on `PlayerTest` from `IHasControllers` to `IHasAnimationControllers`. This creates a new property called `ControllerSprite`. This is the Sprite instance that the animation controller will take control of, so you can just make this a passthrough to the Sprite on your entity:

![image](https://user-images.githubusercontent.com/6179393/233790856-d6afda0f-bd63-451c-84e9-f4b3c8b61c24.png)

- Then switch `PlayerTestController` to extend `AnimationController` instead. Now that we've done that, we can override some new properties:
  - ChainList: The `AnimationChainList` that the `AnimationController` is gonna pull animations from. You can override this on a per-controller basis if you need to, but usually you'll want it on your base controller. Make sure whatever animation chain you're using has `HasPublicProperty = true` in glue so you can access it.
  - DefaultStateAfterTimeout: The default state that the state machine will return to after the current state's animation finishes. Usually this is some sort of idle animation or ready state. We'll use `Idle` for ours.
  - AnimationDirection: If you have directional animation chains like "IdleLeft" vs "IdleRight" then you'll use this to tell the controller which one to use. In this tutorial, I'm using the X velocity to determine which way my animation should face, but you could use something like `MovementInput`. You can tell the controller to not append directions to your chain names by overriding the `UseDirectionInChainName` property.

![image](https://user-images.githubusercontent.com/6179393/233792669-f843813c-e006-43e4-8b5a-203785d8ec29.png)

- Now you can go back to `Idle` and `Run` to implement the abstract class, which gives you the `ChainName` property. Fill that in with the name of the animation chain associated with this state, so probably "Idle" or "Run" depending on how you named your chains.
- Lastly, we need to remove the dummy overrides we implemented in `Idle` and `Run` (so all the methods except for `EvaluateExitConditions`) since `AnimationController` has base functionality for all of those. Later when you inevitably want to extend the functionality of those lifecycle methods, make sure to remember to call the `base` method too.

Here's my final `Idle` class:

![image](https://user-images.githubusercontent.com/6179393/233805538-15e7412d-3f43-444f-bff6-46fc317a7484.png)
