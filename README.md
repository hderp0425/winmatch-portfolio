<h1><picture><source media="(max-width: 600px)" srcset="assets/brand/hero-mobile.png"><img src="assets/brand/hero.png" alt="WinMatch. Sports technology in Taiwan. Start with Padel. Build for Sports. Connect the Real World. Connecting digital intent with real-world opportunities. iOS-first, internal TestFlight, AI-assisted development. Book a court, connect with players, join a match."></picture></h1>

WinMatch is an iOS-first sports platform, starting with padel court bookings and open matches in Taiwan. Players can book a court together, find a fourth player or join a game that needs one. The app is designed for multiple venues and is currently in **internal TestFlight testing**.

## Product in action

**[Watch the 23-second iPhone demo](assets/demo/winmatch-open-match.mp4)** · [Download MP4](assets/demo/winmatch-open-match.mp4?raw=true)

A player finds a doubles match with one spot left. Their level is outside the organizer’s range, so they request the open spot. Once the organizer approves, the player pays their share. The match now shows four players and a confirmed court.

<p align="center">
  <a href="assets/demo/01-open-match.png?raw=true"><img src="assets/demo/01-open-match.png" width="216" alt="The open match listing shows three players and one spot left."></a>
  <a href="assets/demo/02-last-spot.png?raw=true"><img src="assets/demo/02-last-spot.png" width="216" alt="The player selects the open spot on Team B and can request to join."></a>
  <a href="assets/demo/03-confirmed-roster.png?raw=true"><img src="assets/demo/03-confirmed-roster.png" width="216" alt="All four roster spots are filled and the court is confirmed."></a>
</p>

The recording and screenshots use a Staging match and test accounts. Select a screenshot to see it at full size.

## The product

- **We have four players.** Choose a venue, court and time, then book together.
- **We need another player.** Create an open match with a time and a level range so other players can find it.
- **I’m looking for a game.** Browse open matches, check who’s playing and choose an available spot.

## Product & engineering highlights

- **Booking integrity.** PostgreSQL enforces the reservation rule. If another player books the same court and time first, the app shows a conflict so the player can choose another time.
- **Concurrent reservations.** We ran 5 rounds of 20 simultaneous requests in Staging. Of the 100 requests, 5 booked a court and 95 returned the expected booking conflict. Each round had one success. We saw zero duplicate successful reservations in this controlled test.
- **Real-device validation.** On an iPhone, I check what the player sees while waiting for approval, when payment becomes available and after the roster fills.
- **AI-assisted release work.** When an iOS build failed to queue, I worked with Codex to isolate the configuration issue, then verified that the submitted build reached internal testers in TestFlight.

[Read the full product and engineering case study](docs/case-study.md)

## My role as founder

As Founder and Product Lead, I decide which player problems to tackle and how a booking or match should work. I design the screens and write the acceptance criteria. For the last spot in a match, that means specifying what players see when they send a request, when they can pay and when their place is confirmed.

I coordinate AI-assisted implementation, review engineering decisions and test the results against those criteria on an iPhone. I manage the iOS release through submission and check which build internal testers can install.

## Technology

The iOS app uses React Native, Expo and TypeScript. Supabase provides the PostgreSQL database for court reservations and match rosters. Expo Application Services (EAS) handles iOS builds.

## The vision

Connecting digital intent with real-world opportunities.

Padel is our starting point. Over time, we want to make it easier across sports to find people and places to play, book time and pay for it. We’re exploring how booking and payment infrastructure could reduce the work between wanting to play and getting on court.

---

Application source code is private. [Founder on GitHub](https://github.com/hderp0425)
