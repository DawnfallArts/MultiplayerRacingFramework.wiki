# Understanding how MRF uses levels
## The Pre-Master level
The PreMaster level only purpose is for checks and one important thing: **Loading the master level with the listen flag**
### Loading the Master level with the ?Listen flag
Just use the Open Level node and in the `options` parameter specify `?Listen`
You can always check our pre-master example in the example project.
### Important Note
Your game **must always start** (in or outside editor) the premaster as first level, without it the Master level will be loaded without the Listen flag, resulting in impossibility to connect to lobby.

## The Master level
The master level contains no assets but it's just a "container" for holding all sublevels. All levels should be sublevels of the master level.
### Why is this necessary ?
Having all levels as sublevel of the master level allows quick and async loading times. Also it will allow more control via code.

## Level list
You can specify which levels are available in the master level by going onto your `RacingGameInstance` , class defaults and _Maps_ category