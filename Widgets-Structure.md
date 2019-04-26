# Understanding core widgets used by MRF
MRF needs a number of widgets to work properly. We highly suggest to use our implementation or taking inspiration from our work. You can find all the widgets in our example project.

## Necessary widgets required by MRF

| Widget Name | Purpose |  
| ----------- | ------- |
| Lobby       | Display players inside the session (Highly suggest you look at ours) |
| Pause Menu  | Displayed when pressing escape key |
| Player List | Displayed when pressing the tab key during gameplay |
| Loading     | Displayed while all players are loading |
| Countdown   | Displayed at racing start point, before allowing players to move |
| HUD         | Displayed during gameplay as main UI (should display speed, gear etc.) |
| Spectate    | Displayed when race's finished or when a player joins an in-progress game. It should allow spectating |
| Finish      | Displayed when the player's race is over, should display just a message |
| End Game    | Displayed when the race is over for all players, should display a leaderboard |

# Telling MRF which widgets classes to use
`RacingPlayerController` is responsible for all the widget handling.
Navigate onto the `RacingPlayerController` class, select class defaults and onto the _Class_ category you will find all the targets.

### Important Note
We **highly recommend** taking a look at how our widgets are done before making yours. You can find them in the example project.