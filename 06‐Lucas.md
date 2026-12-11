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

Added the midterm checklist to my [repo README](https://github.com/lucastricanico/molab-2026-ima-lucastricanico#readme) and added `node_modules` / `**/xcuserdata/` to `.gitignore` (nothing tracked needed removing). Everything on the checklist is done.

100 Days of SwiftUI (https://www.hackingwithswift.com/100/swiftui), Days 28-30

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 28 | Project 4 (BetterRest), part three | 2 | none |
| 29 | Project 5 (Word Scramble), part one | 2 | none |
| 30 | Project 5 (Word Scramble), part two | 2 | none |

Total hours: 6

**Part 2 — Photo memory game**

[Week07/PhotoMemory](https://github.com/lucastricanico/molab-2026-ima-lucastricanico/tree/main/Week07/PhotoMemory)
— memory game using your own photos. You pick 2-8 photos with `PhotosPicker` (from 07-Instafilter) and each one becomes a pair of cards. Remade my old memory game with an `@Observable` model, and the photos are saved with the week 6 JSON approach so they stay after closing the app.

Problems: flipping the card with `rotation3DEffect` mirrored the photo, fixed it with `scaleEffect(x: -1)`. Also had to shrink the photos since full size ones are huge.

Plans: keep researching the final project.

Questions: none

## Week 08

This week I made a boomerang maker. You pick a video from your camera roll, choose 2 seconds of it, and the app turns it into a loop that plays forward and back. You can add a filter, change the speed and the number of bounces, then save it to Photos or share it. Every boomerang you make is saved in the app with the JSON approach from week 6: the JSON keeps a short record for each one and the videos are saved as separate .mov files. I also kept up with 100 Days of SwiftUI and started researching my final project.

**Part 1 — Swift fundamentals & SwiftUI**

100 Days of SwiftUI (https://www.hackingwithswift.com/100/swiftui), Days 31-33

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 31 | Project 5 (Word Scramble), part three | 2 | none |
| 32 | Project 6 (Animation), part one | 2 | none |
| 33 | Project 6 (Animation), part two | 2 | none |

Total hours: 6

Also checked off the new HOS-Lobby item on the midterm checklist.

**Part 2 — Boomerang maker**

[Week08/Boomerang](https://github.com/lucastricanico/molab-2026-ima-lucastricanico/tree/main/Week08/Boomerang)
— pick a video, choose 2 seconds of it and turn it into a boomerang that plays forward and back. You can add a filter (list from 08-CameraRecorder), pick the speed and how many times it bounces, then save it to Photos or share it. Every boomerang you make is kept in a My Boomerangs tab (saved as JSON like week 6).

Problems: phone videos are stored sideways, so the frames had to be rotated before filtering. Also had to shrink the frames so a whole clip fits in memory.

**Final project research**

Idea: Marmor, a journaling app powered by Apple Intelligence. It suggests what to write about based on your day, like songs you played, calendar events, photos and messages. Looking into Apple's JournalingSuggestions framework for the day's activity and the Foundation Models framework for the on-device AI.

Questions: none

## Week 09

This week I wrote the first draft of my final project proposal (Marmor) and added a Lobby Map to MoLobby, where everyone in the lobby shows up live on a map.

**Part 1: Final project proposal (first draft)**

**Marmor**: a journaling app powered by Apple Intelligence.

- **Problem:** I want to journal but by the end of the day I forget what happened, and a blank page is hard to start.
- **Idea:** Marmor looks at what you did during the day and suggests things to write about, like the songs you played, your calendar events, photos you took and people you talked to. You pick what to include and it helps you turn it into an entry.
- **Why only on a phone:** your phone already knows your day (music, photos, places, calendar), and Apple Intelligence can run on the phone itself so your journal stays private.
- **Apple frameworks to use:**
  - JournalingSuggestions — Apple's framework made for journaling apps, gives the day's music, photos, workouts, places and people (the user picks what to share)
  - EventKit — calendar events
  - Foundation Models — on-device Apple Intelligence model for writing prompts and summaries
  - SwiftData — saving entries on the device
- **First version:** daily suggestions screen, write an entry with suggestions attached, list of past entries.
- **If there's time:** AI summary of your week, mood tracking, a "this day last year" view.
- **Open questions:** apps can't read Messages directly, so "people you talked to" would come from JournalingSuggestions instead. JournalingSuggestions and Foundation Models only work on a real device (and Apple Intelligence needs a newer iPhone), so I'll need to test on my phone.

100 Days of SwiftUI (https://www.hackingwithswift.com/100/swiftui), Days 34-36

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 34 | Project 6 (Animation), part three | 2 | none |
| 35 | Milestone: Projects 4-6 | 2 | none |
| 36 | Project 7 (iExpense), part one | 2 | none |

Total hours: 6

**Part 2: MoLobby: Lobby Map (option 2)**

[Week09](https://github.com/lucastricanico/molab-2026-ima-lucastricanico/tree/main/Week09) — forked 98-MoGallery-Private and made my own branch. Added a Map tab to MoLobby: everyone in the lobby who shares their location shows up as a pin with their profile picture, and the pins move live as people move (saved in Firestore). There's a Share my location switch to take your pin off the map.

Problems: the first location came in before the user was loaded so it never got saved, fixed by sending it again once the user is ready. Tested it with two simulators signed in as two different users in a test lobby.

Questions: none

## Week 10

This week I wrote my final project proposal and work plan and made a private repo for the project ([lucastricanico/marmor](https://github.com/lucastricanico/marmor), shared with the professor).

**Final project proposal — Marmor**

A journaling app powered by Apple Intelligence.

- **Problem:** I want to journal but by the end of the day I forget what happened, and a blank page is hard to start.
- **Idea:** Marmor looks at what you did during the day and suggests things to write about, like the songs you played, your calendar events, photos you took, places you went and people you talked to. You pick what to include and it helps you turn it into an entry.
- **Why only on a phone:** your phone already knows your day, and Apple Intelligence runs on the phone itself so your journal stays private.
- **Frameworks:** JournalingSuggestions (the day's music, photos, workouts, places and people), EventKit (calendar), Foundation Models (on-device AI for prompts and a first draft), SwiftData (saving entries).
- **First version:** today screen with suggestions, write an entry with suggestions attached, AI writing prompts, list of past entries.
- **If there's time:** weekly AI summary, mood per entry, "this day last year".

**Work plan**

| Week | Dates | Plan |
| --- | --- | --- |
| 10 | Nov 6 - 12 | Proposal, work plan, repo |
| 11 | Nov 13 - 19 | Xcode project, SwiftData entry model, entries list + editor |
| 12 | Nov 20 - Dec 3 | JournalingSuggestions on my iPhone, attach suggestions to entries, calendar events with EventKit |
| 13 | Dec 4 - 10 | Foundation Models prompts and first draft, UI polish |
| 14 | Dec 11 | Bug fixes, app icon, demo video, presentation |

Problems: JournalingSuggestions and Foundation Models only work on a real device, so most testing will be on my iPhone. Apps can't read Messages directly, so "people you talked to" has to come from JournalingSuggestions.

Plans: start the Xcode project and the entries list/editor next week.

Questions: none

## Week 11

Started building Marmor, my final project ([repo, private](https://github.com/lucastricanico/marmor)). The basic journal works in the simulator: a Today screen with the date and today's entries, and a Journal tab with every entry grouped by month. You can write, edit and delete entries with a title, text, date and photos, and everything is saved on the phone with SwiftData. Gave it a warm paper look with serif type so it feels like a notebook.

Problems: entries disappeared if you closed the app right after saving, because SwiftData only autosaves every so often. Fixed it by saving right away after every save and delete.

Plans: week 12 is the part only a phone can do: JournalingSuggestions (songs, photos, places, people from your day) and today's calendar events with EventKit, tested on my iPhone.

Questions: none

## Week 12

Marmor now knows about your day ([repo, private](https://github.com/lucastricanico/marmor)). The Today screen shows today's calendar events (EventKit), and tapping one starts an entry about it with the event attached and a prompt like "How did Dinner go?". Entries can now hold "moments" from your day, like events, songs, places, people and workouts, shown as small chips. The editor has a From your day button that opens Apple's JournalingSuggestions picker, and whatever you pick gets added to the entry. I also redesigned the Today screen with a week view with a writing streak, a daily prompt and your recent entries.

Problems: JournalingSuggestions isn't available in the simulator at all, only on a real iPhone, so that part has to be tested on my phone. Calendar events worked in the simulator.

Plans: test the suggestions picker on my iPhone, then week 13: Apple Intelligence (Foundation Models) to write prompts from what you picked, and get ready for the presentation.

Questions: none

## Week 13

Marmor is ready for the presentation ([repo, private](https://github.com/lucastricanico/marmor), the README has build and test steps, sources, lessons learned and next steps). Each day you write becomes a 3D marble drawn with a Metal shader, colored by your mood and what happened that day. This week I added Apple Intelligence (Foundation Models, on the device): it writes a prompt from your calendar events and moments, helps you start an entry, and writes a weekly reflection. I also added voice memos (recorded the same way as the 06-Voice-Recorder class demo), a mood for each entry shown as a little marble, a profile page with streaks, a Face ID lock, a daily reminder, onboarding, an app icon and a cleaner design with Apple's system colors.

Problems: the on-device model invented details at first (a name, a walk that never happened), so I gave it much stricter instructions and only ask it when there's real calendar or moment data. Apple Intelligence didn't work in the iOS 26.4 simulator but worked in iOS 27.1 and on the phone. JournalingSuggestions only exists on a real iPhone.

Plans: present on Dec 11. After the class: widget, iCloud sync, search and "on this day".

Questions: none
