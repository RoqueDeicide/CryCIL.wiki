What is a game without a player for the user to control.

Basic Class Setup
In CryMono, your custom players need to derive from the Actor class. No actual custom logic is required for your custom player the function, therefore the bare minimum for your custom player to function is as follows:

public class Player : Actor 
{
}
Spawning the Player
To properly spawn your player, make use of the Actor.Create function within your game mode OnClientConnect callback:

var player = Actor.Create<CameraProxy>(channelId, "Player");
if(player == null)
	Debug.LogAlways("[OnClientConnect] Failed to spawn the player. Check the log for errors.");
