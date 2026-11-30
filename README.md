# ManiaHub — Rhythm Game Score Comparison

ManiaHub brings plays from osu!mania, Quaver, and Etterna into one browser view. My goal is to host it on my server so players can compare scores at any time.

[Features](#features) · [How it works](#how-it-works) · [Current status](#current-status)

## Features

- Start a comparison with a username or profile link.
- Filter by game and switch between four-key and seven-key charts.
- Sort by osu!mania performance points, Quaver rating, or Etterna SSR.

## How it works

The Python backend fetches public score data on demand. Each game calculates ratings differently. For example, osu!mania uses hit judgement counts, while Quaver and Etterna use recorded accuracy. The comparison view keeps each play’s original rating visible alongside calculated ratings when the required inputs are available.

```mermaid
flowchart LR
    A[Public score data] --> B[Python comparison backend]
    B --> C[Browser results with filters and ratings]
```

*The backend processes score data and sends the comparison to the browser.*

## Current status

The comparison runs as a local browser preview. It can also open an Etterna save in the browser to display original scores. Matching local Etterna charts and replays for cross-game calculations is still in development. The next milestone is to deploy the browser app on my server for 24/7 access.
