# Understanding MRF core classes structure
MRF uses custom classes in order to make our code work with yours. Whenever you are going to create a core class like for example **AGameMode class** it is **required ** that you base that class on top of ours.
Here's the table for all the core classes:

| Unreal base class | Class you need to extend  |
| ----------------- |-------------------------  |
| GameMode          | RacingGameMode            |
| PlayerController  | RacingPlayerController    |
| PlayerState       | RacingPlayerState         |
| GameState         | RacingGameState           |
| GameInstance      | RacingGameInstance        |
| Pawn              | RacingPawn                | 

**Example:** If i want to implement my own PlayerController i need to extend the class RacingPlayerController and **not** the Unreal default one (eg PlayerController)

# Specifying 

