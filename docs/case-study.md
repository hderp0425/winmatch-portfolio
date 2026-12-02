# WinMatch product and engineering case study

[Back to the WinMatch overview](../README.md)

## Helping a group get on court

Padel is usually played as doubles. For a player who has three friends ready to play, the next decision is where and when to book. A player looking to fill a spot needs a different starting point. They need to see who is already playing, whether the match suits their level and whether there is still room.

I designed the booking and open-match flows around these two situations. The open-match list shows how many spots are filled, and the match page shows the roster before the player confirms. The confirmation screen shows the roster after the server records the join.

| Decision | Product reason |
| --- | --- |
| Show the number of filled spots on the list | Players can see which matches need one more person before opening each match. |
| Keep the roster visible before joining | Players can check the group and the match details before committing. |
| Show confirmation after the server accepts the join | The screen reflects the recorded outcome when multiple people are trying to join. |

## Handling two people booking the same court

I wanted to know what a player would see if someone else took the same court and time while they were booking. PostgreSQL enforces the reservation rule. The app uses the response to show a booking conflict so the player can choose another time.

We tested the same court and time in Staging with 20 concurrent requests per round. In each of five rounds, one request booked the court and 19 returned the expected conflict. This was a controlled court-booking test.

## Debugging an iOS release with AI

During an iOS release, the command exited before a new build appeared in EAS. The failure message pointed at Expo's local configuration step. I checked the build list to confirm no new job had queued and ran the configuration check separately to narrow down the failure.

I worked with Codex to check two different stages. Expo needed the production environment marker when it evaluated the project locally. The EAS production environment also needed that marker for the cloud build. The local configuration check passed first. A separate check then showed that EAS had the database URL and public key but was still missing the marker. After restoring it, I verified the iOS submission and checked that the new build was available to internal testers in TestFlight.

I use different evidence for each stage of a release. A local configuration check shows the project can be read. A build record shows EAS accepted the job. An installable TestFlight build shows testers can get the release.
