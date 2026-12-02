# WinMatch

WinMatch helps padel players in Taiwan book a court or find the players they need for a doubles match. A group of four can book directly. A player looking for a game can browse open matches and join an available spot.

**Role** Founder and product lead · **Platform** iOS · **Stage** Internal TestFlight

## The product

Doubles padel takes four players and a court. WinMatch gives players two ways to get a game on the calendar, depending on whether their group is already formed.

| Player need | How WinMatch handles it |
| --- | --- |
| We have four players | Pick a venue, court and time, then confirm the booking. |
| We need more players | Create an open match with a time and a player level range. |
| I want to join a game | Browse open matches, check the roster and join an available spot. |

## A match with one spot left

A player finds a doubles match with three of four spots filled. Their level falls outside the match range, so they request the last seat. The organizer approves the request, and the player pays their share. The roster shows all four players and the court is confirmed.

[Watch the 23-second iPhone demo (MP4)](assets/demo/winmatch-open-match.mp4)

| One spot left | Choose the open seat | Four players confirmed |
| --- | --- | --- |
| <img src="assets/demo/01-open-match.png" alt="The open match card shows one spot remaining" width="210"> | <img src="assets/demo/02-last-spot.png" alt="The roster shows three players and the selected open seat" width="210"> | <img src="assets/demo/03-confirmed-roster.png" alt="The full roster shows four players and the court confirmed" width="210"> |

Captured on an iPhone using a Staging match and test accounts.

## What I own

I define the product flows and acceptance criteria, direct AI-assisted changes, review the results and test releases on an iPhone. I also run the release steps and verify what reaches TestFlight.

The app uses React Native, Expo and TypeScript. PostgreSQL handles reservations and match state through Supabase.

[Read the product and engineering case study](docs/case-study.md)

The application source is private. [GitHub profile](https://github.com/hderp0425)
