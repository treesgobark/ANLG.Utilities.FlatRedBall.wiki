- For this tutorial, the entity I'm going to use is called PlayerTest, so everything will be named based on that.
- I recommend making a new folder somewhere in your game solution to hold all your controllers since you'll be making a good amount of files over time.
- Make an `abstract PlayerTestController` class and extend `EntityController`. You'll need a couple type parameters: the entity that the controllers are acting on (`PlayerTest` in this case) and the base type of controller for the `ControllerCollection`. That type is the one we're making now, so you can use `PlayerTestController` for the second parameter. It should look something like this:

![image](https://user-images.githubusercontent.com/6179393/233761724-ded8f6a5-69ae-4f12-b2c8-1e59081523f6.png)

Don't worry about the error, we'll fix it in a bit.

- In PlayerTest, implement the IHasControllers interface using the same type parameters we just used, making sure to import PlayerTestController.

![image](https://user-images.githubusercontent.com/6179393/233761395-a916c861-972d-4223-a2dc-0f6058ae4007.png)

- Implement that interface with quick actions and make it a property with `{ get; private set; }`

![image](https://user-images.githubusercontent.com/6179393/233761552-a207f8a1-2501-43d7-85c4-eb9e9a7012cc.png)

- Now back to `PlayerTestController` to use a quick action to fill out the required constructor

![image](https://user-images.githubusercontent.com/6179393/233761781-97ca8918-d777-4881-aa9b-87ec86372cce.png)

- Now that all our compiler errors are gone, let's make our first controller. I'm gonna call mine `Idle` and extend `PlayerTestController`. Use quick actions to fulfill all the abstract members and you should get a constructor and several methods, some of which should have familiar names. You can get an explanation of each method's usage via the xml documentation on each method or if that isn't showing up, you can always go to the EntityController source file in your solution and check them out there.

![image](https://user-images.githubusercontent.com/6179393/233762134-098fbf03-6cf5-4417-bc21-623c822a93d2.png)

- You can replace these `NotImplementedException`s with whatever you want for now, like some `Debug.WriteLine` calls for testing ( `Debug.WriteLine("Idle State Initialize!")` ), or just leave them blank.
- Now that we have an actual state, we can add the code in `PlayerTest` that actually utilizes them.

![image](https://user-images.githubusercontent.com/6179393/233763147-f6e5a977-b9b3-491e-9f55-2d50ad9e187b.png)

- Now our entity will start in the `Idle` state and run its `CustomActivity` each frame. We don't have any other states or exit conditions, so it's just gonna stay in `Idle` forever. Let's change that.
- Make another controller. I'm gonna call mine `Run` and extend `PlayerTestController` again and add some `Debug.WriteLine`s so we can verify everything is working.
- Now that we have two controllers, we can actually do something with the `EvaluateExitConditions` method. I made my PlayerTest entity have top-down movement so we can actually have a difference between idling and running.
- In `Idle`, let's make an exit condition for "if the player starts moving, transition to the `Run` state, otherwise stay in `Idle`":

![image](https://user-images.githubusercontent.com/6179393/233763679-cd35cc3b-5d56-4ef6-bbbe-59c1c082030b.png)

- As the xml docs explain, returning `null` signals to just continue in the same state. The `Get<>` method here searches through the ControllerCollection on the parent to find the controller with the specified type.
- Let's make a similar exit condition on `Run`. "If the player stops moving, transition to the `Idle` state, otherwise stay in `Run`":

![image](https://user-images.githubusercontent.com/6179393/233763827-0e165a95-8ee5-4dd8-9470-d5b72c4bfd43.png)

- If everything went right, you should be able to start your game, move your character, and see your states changing in the `Debug` console if you made your states write to it.