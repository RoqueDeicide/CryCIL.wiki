What is a game without a player for the user to control.

## Basic Class Setup

In CryMono, your custom players need to derive from the Actor class. No actual custom logic is required for your custom player the function, therefore the bare minimum for your custom player to function is as follows:

`public class Player : Actor  {}`

**Note: Actor types deriving from CryEngine.Actor will use a custom IActor implementation contained in CryMono.dll, to utilize your own please derive from CryEngine.NativeActor. **

## Spawning the Player

To create (spawn) your player, make use of the Actor.Create function within your game mode OnClientConnect callback:

`Actor.Create<CameraProxy>(channelId, "Player");`

The engine requires an actor to be present after OnClientConnect being invoked.