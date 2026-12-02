# WinMatch product and engineering case study

[Back to the portfolio](../README.md)

## Designing for a group that needs one more player

A group of four needs a court and a time. A player joining three people they may never have met needs more context. Is there room? Who’s playing? Does the match fit their level?

I gave complete groups a direct booking flow. For open matches, I put the number of filled spots in the listing and the roster on the match screen. A player can see the open position and the level range before asking to join. The app shows the updated roster after the server records the join.

**What the player sees.** In the iPhone recording, a player outside the level range requests the last spot. The request is acknowledged. Once approved, the player sees the option to pay their share. After that step, the roster shows all four players and the court is confirmed. The recording uses Staging and test accounts.

[Watch the 23-second match on iPhone (MP4)](../assets/demo/winmatch-open-match.mp4)

## When several players want the same court

Two players can choose the same time before either finishes booking. PostgreSQL enforces the reservation rule, and the app uses the database response to tell the player when the slot has been taken.

**Controlled Staging test.** In each of five rounds, 20 simultaneous requests targeted the same court and time. One reservation succeeded and the other 19 returned the expected booking conflict in every round.

| Across all five rounds | Result |
| --- | ---: |
| Reservation requests | 100 |
| Successful reservations | 5 |
| Expected booking conflicts | 95 |
| Duplicate successful reservations | 0 |

This result covers competing requests for one court and time within each round of this test.

## Debugging an iOS release with AI

An iOS build command exited before a new job appeared in Expo Application Services (EAS). I checked the build list, then ran Expo’s local configuration check on its own to see where the release had stopped.

**What we found.** I worked with Codex to check where Expo read the release configuration. It needed an environment marker both locally and in the cloud build environment. The local check passed once the marker was available there. Checking EAS separately showed it was still missing in the cloud.

**How I verified the release.** After the cloud configuration was corrected, I verified the iOS submission and checked that the new build was available to internal testers in TestFlight. A passing local check told me Expo could read the project. The EAS build record and the installable TestFlight build let me verify the rest of the release.
