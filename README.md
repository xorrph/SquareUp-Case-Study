# Square Up

### Multiplayer Board Game (Unity, C#)

Square Up is a territory-control board game for mobile, built in Unity and C# by a team of four. It's in alpha with 25+ external testers, and I'm getting it ready for a Google Play launch.

I'm the founder and lead developer. I set the product vision and the core architecture, and I run the team's work in Notion. I built the rules system, the multiplayer modes, the onboarding and the C# game logic, and I did the ASP.NET back-end integration and the CI test pipeline.

**Stack:** Unity, C#, ASP.NET, Docker, Raspberry Pi (back-end server), Git and GitHub

> **Note:** This is a short write-up, not a full case study. It covers how the game has been made so far and where it stands today. The game is still in alpha, so details will change.

---

## The idea

Square Up started as Splatoon crossed with a chessboard and Tetris pieces. You place pieces on a grid, fight for territory, and score from what you hold at the end.

## Scoring

There are three scoring types. Squares counts every square you own, and it was the original model. Connected squares scores connected groups instead. Clearings is the one most people already know from games like Block Blast.

I playtested all three. Connected squares became the default because collecting connected groups rewarded planning, and the first player had a smaller head start than with single squares.

Clearings took the longest to settle. It looked the best, and new players got it fastest. I argued against making it the default because it had less depth than the other two. The team went with connected squares anyway.

That decision has a real downside. Connected squares is hard for a new player to take in, especially someone used to Tetris or Block Blast, where clearing is how you win. Here you have to flip that around. You're trying not to get cleared yourself while clearing your opponent's pieces, and that takes a while to click. The mode a first-timer understands instantly isn't the one with the most strategy in it, so onboarding became the next problem.

## Configurable rules

Players can change how a match plays without touching the code. The rules system has 3 scoring types, 3 limitation types, configurable board sizes and 4 on/off options, one of which is tied to the limitations.

## Onboarding

We started with a help menu and expected players to want to read it. They didn't. First-time players couldn't learn the game from written instructions, and one failure kept coming back: nobody realised you rotate a piece by tapping it in the hotbar.

So I stopped trying to improve the text and made a tutorial the priority. It shows the player what to do visually, with as little reading as possible. When the basics are done, they play a match against the easy bot.

The tutorial runs on first load and can be reopened at any time. Players who skipped a step wanted to go back to it, and in split-screen one person has to explain the game to the other. The help page is still there too, with the extra features and settings for people who are curious. The help text itself was fine. Nobody was reading it at the moment they needed it.

## Multiplayer

Square Up has local split-screen for two players on one device, bot play, and friend room codes for online games. There's no public matchmaking yet.

## Engineering

- The core game logic is plain C#, separate from Unity, so I can unit test it without running the engine and keep the code modular.
- Unit tests run automatically on GitHub, and a pull request isn't accepted until they pass.
- The Unity client talks to an ASP.NET back-end through C# services for online play.
- The back-end runs on a Raspberry Pi in Docker. I help maintain it (restarts, logs, deployments) for online testing.

## Where it is now

- In alpha with 25+ external testers
- A larger online test is planned next
- Preparing for a Google Play launch (not released yet)

## What I took from it

- Players don't like reading, especially long blocks of text
- Testing changed the default scoring mode.
- The most strategic mode wasn't the easiest to learn, so I had to put the effort into teaching it.