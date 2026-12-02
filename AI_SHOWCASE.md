# How AI built Flick 60

Flick 60 was built with an AI pair-programming assistant (an LLM agent) working inside WebStorm, directed by the entrant.

The process: the entrant set the goal (a booth mini game from the Cloud9 Category 3 brief), reviewed every version, and approved each change before it shipped.

What the AI did: proposed the two mechanics (a flick-shot aim trainer and a call-and-response reaction drill), scaffolded the whole game in a single dependency-free index.html, tuned the scoring (speed-scaled points, shrinking targets, a 2-second call window), added the localStorage leaderboard with a big-screen booth mode, and play-tested every build headlessly before each review.

What the entrant did: picked the direction, kept the build zero-dependency and fully offline, chose the MIT license, and reviewed and tested each version.

Tools: WebStorm (JetBrains IDE) for editing, local run and debugging, with AI coding assistance inside the IDE.

Result: two playable modes in one file, an offline leaderboard, idea to hosted playable game in about a day.
