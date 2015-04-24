# Getting started with the framework
## The Case-o-Matic matchmaking framework is easy to use, fast and scalable to every project.

At first grab the binaries (client + server) from here: <http://google.de/>

Add the CaseoMaticMatchmakingClient.dll to your project and add its namespace.
`
using CaseoMaticMatchmakingClient
`

Then define some fields for you main class.
`
private MatchmakingSearchSettings searchSettings;
private MatchmakingPresence me;
`

Now initialize your matchmaking presence and the manager in the main-method.
`
searchSettings = new MatchmakingSearchSettings(new List<MatchmakingSearchSettingsCondition>()
{
   new MatchmakingSearchSettingsCondition("deathmatch"), // First condition, the play mode
   new MatchmakingSearchSettingsCondition(12) // Second condition, the max player count
});
me = new MatchmakingPresence(searchSettings); // This is you in the matchmaking process

MatchmakingManager.Start(31501, me, // You personal data
   new IPEndPoint(IPAddress.Loopback, 31500)); // The CaseoMaticMatchmakingServer endpoint
MatchmakingManager.OnMatchFound += OnMatchFound; // Subscribe this event to directly start a game
`

The OnMatchFound-method can look like this way.
`
private void OnMatchFound(MatchmakingFoundInfo info)
{
   foreach(var user in info.allUsers)
      Console.WriteLine(user.externalEndPoint + " with the ID \"" + user.playerId + "\" is in your match!");
   
   Console.WriteLine("Connecting to the game server " + info.gameServerEndPoint);
}
`

By starting the CaseoMaticMatchmakingServer.exe, initializing it with the port 31501 and starting this client you can easily test out this framework.