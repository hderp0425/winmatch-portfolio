# WinMatch

WinMatch helps padel players in Taiwan book a court or find the players they need for a doubles match. A group of four can book directly. A player looking for a game can browse open matches and join a free spot.

**Role** Founder and product lead · **Platform** iOS · **Stage** Internal TestFlight

## The product

Doubles padel takes four players and a court. WinMatch gives players two ways to get a game on the calendar, depending on whether their group is already formed.

| Player need | How WinMatch handles it |
| --- | --- |
| We have four players | Pick a venue, court and time, then confirm the booking. |
| We need more players | Create an open match with a time and a player level range. |
| I want to join a game | Browse open matches, check the roster and join an available spot. |

## A match with one spot left

A player sees a doubles match with three of four spots filled. They open the roster, choose the remaining spot and confirm the join. Once the server accepts it, the roster shows all four players and the court is confirmed.

```mermaid
flowchart LR
    A["Browse open matches"] --> B["See 3 of 4 spots filled"]
    B --> C["Choose the last spot"]
    C --> D["See the confirmed roster"]
```

## What I own

I define the product flows and acceptance criteria, direct AI-assisted changes, review the results and test releases on an iPhone. I also run the release steps and verify what reaches TestFlight.

The app uses React Native, Expo and TypeScript. PostgreSQL handles reservations and match state through Supabase.

[Read the product and engineering case study](docs/case-study.md)

The application source is private. [GitHub profile](https://github.com/hderp0425)
