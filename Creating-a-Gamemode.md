In CryMono, all game modes should derive from the GameRules class. The following provides an example game mode, assuming you have an actor type MyPlayer.

	[GameRules(Default = true)]
	public class SinglePlayer : GameRules
	{
		//This is called, contrary to what you'd expect, just once, as the player persists between 	test sessions in the editor (ctrl+g)
		public override void OnClientConnect(int channelId, bool isReset = false, string playerName = "")
		{
			var player = Actor.Create<MyPlayer>(channelId, "Player");
		}

		public override void OnClientDisconnect(int channelId)
		{
			Actor.Remove(channelId);
		}

		public override void OnClientEnteredGame(int channelId, EntityId playerId, bool reset, bool loadingSaveGame)
		{
			var actor = Actor.Get(playerId);
			OnRevive(playerId, actor.Position, (Vec3)actor.Rotation, 0);
		}

		public override void OnRevive(EntityId actorId, Vec3 pos, Vec3 rot, int teamId)
		{
			var player = Actor.Get(actorId) as MyPlayer;
			if(player == null)
			{
				Debug.LogAlways("[SinglePlayer.OnRevive] Failed to get the player. Consult the log for errors.");
				return;
			}
 
			// Do any extra player setup here
		}
	}


## Callbacks

The different GameRules callbacks (excluding those inherited from CryScriptInstance) are called from the GameDll, if you have done a custom implementation you have to call these manually!

`OnClientConnect`

Called on the server when a player connects to the game.

`OnClientDisconnect`

Called on the server when a player disconnects from the game.

`OnClientEnteredGame`

Called on the server whenever a player enters the game and is part of the game world.

`OnDisconnect`

Called when the local player disconnects.

`OnRevive`

Called on the server when a player is revived.

## Accessing the currently active GameRules instance

The GameRules.Current property can be used to obtain an instance of the active GameRules class.