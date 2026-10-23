GitHub: [lucastricanico](https://github.com/lucastricanico)
Classwork repo: [molab-2026-ima-lucastricanico](https://github.com/lucastricanico/molab-2026-ima-lucastricanico)

## Week 01

**Part 1 — Swift fundamentals**

100 Days of SwiftUI (https://www.hackingwithswift.com/100/swiftui), Days 1-7

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 1 | Variables, constants, strings, numbers | 2 | none |
| 2 | Operators, Booleans, string interpolation | 2 | none |
| 3 | Arrays, dictionaries, sets, enums | 2 | none |
| 4 | Type annotations, if/switch/ternary | 2 | none |
| 5 | Loops (for, while, repeat) | 2 | none |
| 6 | Functions, parameters, return values | 2 | none |
| 7 | Closures | 2 | none |

Total hours: 14

**Part 2 — Text art playground**

[Week01/MyPlayground.playground](https://github.com/lucastricanico/molab-2026-ima-lucastricanico/tree/main/Week01/MyPlayground.playground)
— the flag of Uruguay drawn with emoji squares: a function builds each of the 9 alternating blue/white stripes, a for-loop draws them in order, and the canton corner is packed with sun emojis.

Issues / errors: none

## Week 02

**Part 1 — Swift fundamentals**

100 Days of SwiftUI (https://www.hackingwithswift.com/100/swiftui), Days 8-15

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 8 | Default values, throwing functions, checkpoint 4 | 2 | none |
| 9 | Closures, passing functions into functions, checkpoint 5 | 2 | none |
| 10 | Structs, computed properties, property observers | 2 | none |
| 11 | Access control, static properties and methods, checkpoint 6 | 2 | none |
| 12 | Classes, inheritance, checkpoint 7 | 2 | none |
| 13 | Protocols, extensions, checkpoint 8 | 2 | none |
| 14 | Optionals, nil coalescing, checkpoint 9 | 2 | none |
| 15 | Swift review | 2 | none |

Total hours: 16

**Part 2 — Ascii art playground**

[Week02/AsciiArt.playground](https://github.com/lucastricanico/molab-2026-ima-lucastricanico/tree/main/Week02/AsciiArt.playground)
— loads two ascii pictures (a sun and a mate cup) from the playground's Resources folder, prints each one, then combines them side by side by padding each line of the sun art out to a fixed width and appending the matching mate line.

Issues / errors: none

## Week 03

**Part 1 — Swift fundamentals & starting SwiftUI**

100 Days of SwiftUI (https://www.hackingwithswift.com/100/swiftui), Days 16-18 — going with the "Hacking" path for the SwiftUI tutorials.

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 16 | Starting SwiftUI - Project 1 (We Split), part one | 2 | none |
| 17 | Project 1 (We Split), part two | 2 | none |
| 18 | Project 1 (We Split), part three | 2 | none |

Total hours: 6

**Part 2 — Multi-view SwiftUI app: random grid art**

[Week03/RandomArt](https://github.com/lucastricanico/molab-2026-ima-lucastricanico/tree/main/Week03/RandomArt)
— a TabView app with two screens: About and Art. The Art screen uses TimelineView + Canvas to fill a grid over time, one cell per frame, where each cell picks a random shape (slash, backslash, or dot) and a random color from an array — same idea as the 10print maze from class (03-Canvas-Explore), with an extra random shape choice on top of the color randomization. Built and run in the iOS Simulator.

Issues / errors: none

Questions: none

## Week 04

**Part 1 — Swift fundamentals & SwiftUI**

100 Days of SwiftUI (https://www.hackingwithswift.com/100/swiftui), Days 19-21

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 19 | Challenge day | 2 | none |
| 20 | Project 2, part one | 2 | none |
| 21 | Project 2, part two | 2 | none |

Total hours: 6

**Part 2 — Mate round timer with audio**

[Week04/MateTimer](https://github.com/lucastricanico/molab-2026-ima-lucastricanico/tree/main/Week04/MateTimer)
— a two-tab app (Timer, Rounds) sharing one `@Observable` model via `@Environment`, following the data modeling approach from class.

Issues / errors: none

Questions: none

## Week 05

**Part 1 — Swift fundamentals & SwiftUI**

100 Days of SwiftUI (https://www.hackingwithswift.com/100/swiftui), Days 22-24

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 22 | Project 2 (Guess the Flag), part three | 2 | none |
| 23 | Project 3 (Views and Modifiers), part one | 2 | none |
| 24 | Project 3 (Views and Modifiers), part two | 2 | none |

Total hours: 6

**Part 2 — Mate timer + AppStorage**

[Week05/MateTimer](https://github.com/lucastricanico/molab-2026-ima-lucastricanico/tree/main/Week05/MateTimer)
— took the Week 04 mate timer and added `@AppStorage` from 05-AppStorageDemo. The round count is saved now so it survives closing the app, and it goes back to 0 on a new day. Added a third Settings tab where the round length (stepper, 30s-10min) and the chime on/off toggle are saved the same way.

Problems: `@AppStorage` doesn't work inside an `@Observable` class, so the saved values moved out of the model and into the views. Views using the same key stay in sync with each other on their own. `Date` can't be stored with `@AppStorage`, so the day the rounds were counted on is saved as a string like "2026-10-09". The running countdown stays in the model on purpose so it doesn't come back running after a relaunch.

Plans: try the BubbleLevel and Seismometer sensor demos on my phone, and start researching the final project (something that only makes sense on a phone).

Questions: none

## Week 06

**Part 1 — Swift fundamentals & SwiftUI**

100 Days of SwiftUI (https://www.hackingwithswift.com/100/swiftui), Days 25-27

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 25 | Milestone: Projects 1-3 | 2 | none |
| 26 | Project 4 (BetterRest), part one | 2 | none |
| 27 | Project 4 (BetterRest), part two | 2 | none |

Total hours: 6

**Part 2 — Mate timer + JSON round log**

[Week06/MateTimer](https://github.com/lucastricanico/molab-2026-ima-lucastricanico/tree/main/Week06/MateTimer)
— replaced the saved round counter from Week 05 with a full log of rounds stored as JSON, using `Codable` and save/load helpers adapted from 06-ImageEditDemoJSON. Every finished round is saved with its date and how long it actually ran (including +30s taps) to `rounds.json` in the documents directory. The Rounds tab now shows today's count plus a history list with swipe to delete and a Clear button. Settings (round length, chime) stay in `@AppStorage`.

Problems: needed to decide what goes where — `@AppStorage` is fine for a couple of small settings, but a growing list of records belongs in a file. Dates need the same `.iso8601` strategy on both the encoder and the decoder or loading fails. Having real dates in the log also got rid of last week's "day as a string" workaround, since rounds today can be counted with `Calendar.isDateInToday`.

Plans: look at the Router model (06-Router) for navigation, and keep researching the final project.

Questions: none

## Week 07

**Part 1 — Midterm checklist & Swift fundamentals**

Added the midterm checklist to my [repo README](https://github.com/lucastricanico/molab-2026-ima-lucastricanico#readme) and added `node_modules` / `**/xcuserdata/` to `.gitignore` (nothing tracked needed removing). Still to do: MoGallery photo upload (waiting on access) and running an app on my own iPhone.

100 Days of SwiftUI (https://www.hackingwithswift.com/100/swiftui), Days 28-30

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 28 | Project 4 (BetterRest), part three | 2 | none |
| 29 | Project 5 (Word Scramble), part one | 2 | none |
| 30 | Project 5 (Word Scramble), part two | 2 | none |

Total hours: 6

**Part 2 — Photo Memory: memory game with your own photos**

[Week07/PhotoMemory](https://github.com/lucastricanico/molab-2026-ima-lucastricanico/tree/main/Week07/PhotoMemory)
— a memory game where the cards are photos from your camera roll. Pick 2-8 photos with `PhotosPicker` (multi-select version of what 07-Instafilter uses), each photo becomes a pair of cards, then match them in as few moves as possible. Based on my earlier [memorygame-ios-app](https://github.com/lucastricanico/memorygame-ios-app) (NYC landmarks loaded from Back4App), rebuilt the class way: one `@Observable` GameModel shared with `.environment` instead of `ObservableObject`/`@Published`, and local photos instead of an API. Cards flip with `rotation3DEffect`, and the best score is saved with `@AppStorage`. The picked photos are saved too, using the week 6 JSON technique (06-ImageEditDemoJSON): each photo is written as a `.jpg` in the documents directory, and `photos.json` lists the file names, so the photos are still there after relaunching.

Problems: `PhotosPicker` only gives back references to the photos, so each one has to be loaded with `loadTransferable` (async, since it may come from iCloud). Full-size camera photos are huge, so they get shrunk to thumbnails before going on the cards. Rotating the card 180° to flip it also mirrored the photo, so the face side gets flipped back with `scaleEffect(x: -1)`. Needed an `isChecking` flag so you can't flip a third card while two are being compared.

Plans: run it on my own iPhone, and keep researching the final project with WWDC videos/sample code — something that only works on a phone.

Questions: none
