# Lucy

github: [wl3512-lab](https://github.com/wl3512-lab) · repo: [molab-2026-ima-wl3512-lab](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab)

- **coded before:** mostly JS / p5.js, some Python, a bit of Arduino. swift is new
- **fav app:** instagram. i like the ui
- **final project:** [HabitaBull](https://github.com/wl3512-lab/habitabull-ios), the native iOS version of my lifting web app ([habitabull.vercel.app](https://habitabull.vercel.app)). one-handed, works offline in a basement gym. planning to put it on the App Store. research: [final-research.md](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/blob/main/Week07/final-research.md)

## tracker

| week | practice | hrs | project |
| --- | --- | --- | --- |
| 01 | 100 Days, days 1–7 | 6.5 | [text art playground](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week01/MyPlayground.playground) |
| 02 | 100 Days, days 8–14 | 7.5 | [image playground](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week02) |
| 03 | Unwrap + TRY + days 15–16 | 4.5 | [Canvas-Explore](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/week03/homework-week3) |
| 04 | AVAudioPlayer + Timer: 2-page music player with a seek slider | – | [SongPlayer](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week04) |
| 05 | BasicNav from the class notes (missed class) + @AppStorage, NavigationStack (AI-assisted setup) | 3 | [BasicNav](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week05) |
| 06 | iDine JSON save/load + Router example (AI-assisted) | 4.5 | [iDine + JSON](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week06) |
| 07 | Progress Pics photo app + HabitaBull WWDC research (AI-assisted) | 3 | [Progress Pics](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week07) |
| 08 | Ghost Cam on the class CameraRecorder (AI-assisted) | 5 | [Ghost Cam](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week08) |
| 09 | Swift fundamentals + MakeItSo Firebase setup + due dates (AI-assisted) | 2 | [MakeItSo](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week09) |
| 10 | HabitaBull: workout loop, Live Activity, planner, progress + final proposal (AI-assisted) | 6 | [HabitaBull](https://github.com/wl3512-lab/habitabull-ios/tree/feat/workout-loop) · [Week10](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week10) |
| 11 | HabitaBull: bug fixing from code reviews, skip rest from the Lock Screen, day kinds | – | [HabitaBull](https://github.com/wl3512-lab/habitabull-ios/tree/feat/workout-loop) |
| 12 | HabitaBull: cardio + planks, say your week in words, plank/run stopwatch (AI-assisted) | – | [HabitaBull](https://github.com/wl3512-lab/habitabull-ios) |
| 13 | HabitaBull: testing, home screen cut down, merged to main, final docs (AI-assisted) | – | [HabitaBull](https://github.com/wl3512-lab/habitabull-ios) · [Week13](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week13) |

42 hrs of practice so far, days 1–16 of [100 Days of SwiftUI](https://www.hackingwithswift.com/100/swiftui) done.
how I learn: ~1 hr a day, retype every example, checkpoints on paper first. coming from JS the syntax is fine, types + optionals are the hard part

## week 13: HabitaBull, tested, trimmed, merged

[habitabull-ios repo](https://github.com/wl3512-lab/habitabull-ios) (everything is on main now) · [Week13 folder](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week13) · [assignment](https://github.com/molab-itp/content-2026-ima/blob/main/weeks/13_workshop.md#homework-week13)

### progress

- **someone else tested it.** a 21 y/o who lifts and also plays basketball. two things:
  - **too many buttons on home.** he only opens the app to log a workout or check progress, and Today had about 6 things to tap
  - **he looked for a basketball part.** there isn't one, it's a lifting habit app. but nothing on the first screen said lifting, so that's on me
- **home screen cut down.** 3 layouts were built and compared side by side (just Start / Start + one progress card / keep everything but stop it being tappable). I picked the middle one: the orange Start, and one quiet card with the week + your goal that opens Progress. everything that left Today already lived somewhere else
- **first screen says what it is:** "A lifting log for the gym habit." under the name
- **merged to main.** the repo's front page is the real app now, not the old rest timer from week 5
- **docs:** test notes, lessons learned, next steps and sources are in the [repo README](https://github.com/wl3512-lab/habitabull-ios#readme) and the [Week13 folder](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week13)
- **checks:** 146 rule tests + the app + 11 UI suites all pass, and the archive builds with the Lock Screen widget in it

### problems

- **only gym people have tested it.** a habit app is for people who don't go yet. the 2023 interviews are still the only beginners in the research
- **no new features after dec 1** was my rule, so the Lock Screen "start rest" control didn't make it
- **free signing runs out after 7 days**, so the app stops opening on my phone. reinstalling from xcode before the presentation

### plans

- a friend who is just starting the gym tests the first run (3 questions → "your first workout" → a quick workout, no plan)
- present on the 11th, with the trailer
- after class: Apple Developer Program → TestFlight → App Store

### lessons learned

- log first, set up later. people will log a workout before they'll plan a week
- testers open the app for one or two things. fewer buttons > more features
- say what the app is on the first screen
- every fix needs a test that fails without it, or fixes make new bugs
- midnight broke saving, tests and "today" in 3 different ways
- a debug build isn't the app. the archive is what reaches someone else's phone

### questions

- for the presentation: demo on my phone, or the simulator on the projector?

sources / AI assistance:
- 100 Days of SwiftUI, the molab-itp class repos, the WWDC sessions in [final-research.md](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/blob/main/Week07/final-research.md), my 2023 UX Studio research for HabitaBull, Barlow font (OFL)
- Claude (Anthropic) wrote the Swift and helped write these notes. OpenAI Codex reviewed the code. my friend Braxton Hauw and his Claude built the 3 home screen options, I picked one. I chose what to build and fix, reviewed and tested it, and am learning how it works. AI-assisted work

## week 12: HabitaBull, planks, cardio, and saying your week

[habitabull-ios repo](https://github.com/wl3512-lab/habitabull-ios) · [assignment](https://github.com/molab-itp/content-2026-ima/blob/main/weeks/12_workshop.md#homework-week12)

**how I'm tracking it:** same as week 11, its own repo, one commit per change, FigJam board for the flows

### progress

- **cardio + planks are loggable.** before this they were kept out of the planner on purpose because there was no way to log them. now a hold is seconds and a run is minutes
- **a stopwatch for holds and runs.** "Time it" under the number. you press Start once you're down in the plank, it counts up to your target, buzzes when you hit it, and keeps going if you hold longer. Stop fills in the number
  - it survives the app closing. a run with the phone locked in your pocket is exactly when iOS kills the app, so the start time is saved with the workout and the clock picks back up
- **say your week in your own words.** type something like "mon wed fri, 45 min" and it shows you the days before taking them
- **counts carry set by set.** if you did 45, 30, 30 seconds last time, it comes back 45, 30, 30 instead of 45, 45, 45

### problems

- **the stopwatch was built in a cloud session with no mac**, so it was only checked on linux at first. it got merged once the full xcode tests passed on it
- **the "start rest" control (App Intents)** from my week 12 plan didn't happen. testing came first

### plans

- get other people to test it over break
- fix only what testing finds, no new features after dec 1
- docs + test notes for dec 4

sources / AI assistance:
- Claude (Anthropic) wrote the Swift code. I chose what to build, reviewed and tested it, and am learning how it works. AI-assisted work

## week 11: HabitaBull, fixing before adding

[habitabull-ios repo](https://github.com/wl3512-lab/habitabull-ios) (all of this week is on the [feat/workout-loop branch](https://github.com/wl3512-lab/habitabull-ios/tree/feat/workout-loop)) · [assignment](https://github.com/molab-itp/content-2026-ima/blob/main/weeks/11_proposal.md#homework-week11) · [proposal + plan, week 10](#week-10-final-project-proposal-habitabull)

**how I'm tracking it:** its own repo, [wl3512-lab/habitabull-ios](https://github.com/wl3512-lab/habitabull-ios), not a homework folder. every change is a commit that says what it fixes and why. the plan + status are the tables in week 10, and each flow is a sticky on my FigJam board (green = built, yellow = half built)

### progress

this week was mostly making what I already had trustworthy, not adding screens. 

- **code reviews, over and over.** I had AI (Codex) review the branch, fixed what it found, then reviewed again, about 13 rounds. every fix had to come with a test that fails on the old code first. some of what it caught:
  - type 100 over 45 and tap Log set with the keyboard still up → it saved 45. fixed, the number you typed is the number that's logged
  - a workout that runs past midnight stopped saving sets (it looked for "today's" workout)
  - if one save failed, every save after it silently failed too, so sets looked logged and were gone on relaunch
  - the Lock Screen kept showing the old weight after I changed it on the rest screen
  - a weight typed as 22,5 (decimal comma) got thrown away
  - undo on the plate loader took weight from the wrong set
  - assisted machines (assisted pull-up etc.) counted the help as work, so more help looked like more progress
- **comebacks make sense now.** the web app rule was "7+ days off = comeback", which calls someone who trains once a week, every week, a comeback every time. now it's "missed 2 or more of the workouts you planned", read against your own week
- **new:**
  - skip the rest from the Lock Screen: a button on the Live Activity (a `LiveActivityIntent`, so it's App Intents, which was the week 12 plan, started early)
  - take a lift out of today, with an undo
  - the last set of the workout says it's the last set
  - each workout day has a kind (push, pull, legs...) and can fill itself with lifts from that kind. if a day grows past its kind it offers a better name
  - training on a rest day asks which workout you want
- **it can be archived now.** the Xcode scheme couldn't make an archive at all, which is the step that gets a build onto someone else's phone. needed for the tester
- **bigger text:** UI tests at the largest accessibility text size, and a number VoiceOver wouldn't read out is fixed
- **tests:** 232 → 408 test functions
- **checked the build against my FigJam board:** 84 of ~180 flows built (83 with tests), 15 half built, 56 not started

### problems

- **it still hasn't been to the gym.** I said the gym test was first this week and then spent the week on bugs. the bugs were real (lost sets, wrong weights) so I'm glad they're gone before a real workout, but the gym test is now the very first thing next week
- **main is still behind.** everything is on feat/workout-loop, not merged yet
- **fixes made new bugs.** a few times the fix for one bug broke something nearby (the midnight fix made the planner forget last night's sets). the rule now: every fix gets a test that fails without it, and the review runs again after
- **tests that fail at midnight.** test data that started a workout "an hour ago" broke for an hour every night. fixed by pinning test data to the start of today
- **the code is still ahead of me.** Claude writes the Swift. I pick what it does, review it, test it, and go through it with the matching 100 Days lessons

### plans

- one full real workout in the gym, phone locked between sets, write down everything that goes wrong
- merge the branch so main is the real app
- the "start rest" Control Center / Lock Screen control (App Intents)
- timer for planks + cardio. right now cardio and holds are kept out of the day planner on purpose, because there's no screen to log them yet
- add my partner feedback from class

### questions

- is it ok to use a second AI to review the code the first one wrote? I'm crediting both below
- for the Dec 4 test: do they need to use it at the gym, or is a walkthrough in class ok?

sources / AI assistance:
- Claude (Anthropic) helped with coding assitance from old code. OpenAI Codex also reviewed code for bugs. I chose what to build and fix, reviewed and tested it, and am learning how it works. AI-assisted work

## week 10: final project proposal, HabitaBull

[habitabull-ios repo](https://github.com/wl3512-lab/habitabull-ios) (newest work is on the [feat/workout-loop branch](https://github.com/wl3512-lab/habitabull-ios/tree/feat/workout-loop)) · [Week10 folder](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week10) · [assignment](https://github.com/molab-itp/content-2026-ima/blob/main/weeks/10_multi.md#homework-week10) · [research + WWDC links](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/blob/main/Week07/final-research.md) · [first draft, week 09](#week-09-makeitso--final-proposal-draft)

### the project

**HabitaBull:** a lifting log for iPhone, built for the gym floor. one hand, sweaty, phone face down between sets, no signal in a basement gym. you open it, it tells you if today is a workout day, you log one set at a time, and the rest timer runs on the Lock Screen while the phone is down

it's the native version of my web app ([habitabull.vercel.app](https://habitabull.vercel.app)). the web app is the design, the Swift is all new. I'm planning to put it on the App Store after the class

**who it's for:** people who are new to lifting or keep stopping and starting. so it counts the days you showed up and the times you came back after a week off. it never shows a missed day as a fail

**why it has to be a phone app:** a web app can't buzz on iPhone, can't put a countdown on the Lock Screen or the Dynamic Island, and can't be started from Control Center. those 3 things are the reason for the native version

### what the final is

| | what | status |
| --- | --- | --- |
| must | workout loop: today → log a set → rest → next lift → finished, saved on the phone with no account | built |
| must | rest countdown on the Lock Screen + Dynamic Island (Live Activity) | built, ran on my iPhone 15 |
| must | a full real workout in the gym with it, and the fixes from that | not yet |
| must | someone else tests it | not yet |
| should | "start rest" without opening the app: a Control Center / Lock Screen control (App Intents) | not started |
| should | a timer for planks + cardio. right now you type the seconds in | not started |
| stretch | progress pics with last time's photo as a ghost on the camera (week 07 + 08) | after the class, most likely |
| not in the final | accounts, sharing with friends, Apple Health, the App Store release itself | later |

### week by week

| week | plan |
| --- | --- |
| 10 · Nov 6–12 | done: the workout loop, the Live Activity, first run, home, week planner, progress, goal (list below) |
| 11 · Nov 13–19 | pair up for proposal feedback in class and add it here. merge the branch so main is the real app. do one full real workout with it, phone locked between sets, and write down everything that goes wrong. watch Meet ActivityKit |
| 12 · Nov 20–26 | fix the gym list. build the "start rest" control with App Intents. timer for planks + cardio if there's time. work on it in the class workshop |
| break · Nov 27–Dec 3 | 2 or 3 other people do a workout with it while I watch. write down where they get stuck, fix the worst ones. no new features after Dec 1. write the docs: screenshots, sources, lessons learned, next steps |
| 13 · Dec 4 | due: working build on my phone, docs, test notes. practice the demo |
| 14 · Dec 11 | present. live on my phone, with a screen recording as backup |

after the class: Apple Developer Program, TestFlight, privacy label, App Store. then progress pics, then Apple Health

### progress

the week 09 draft said "core loop" for this week and "Live Activity" for next week. both are in, plus more:

- **workout loop:** today → log a set with big one-thumb steppers → rest → pick the next lift → finished screen. 67 lifts or add your own, swap a lift, load the bar by plate
- **rest timer:** notification + buzz, and the countdown stays on the Lock Screen and Dynamic Island with the phone locked. ran it on my iPhone 15 over a cable
- **saves on the phone:** JSON + `Codable`, like my week 06 iDine saving. no account, no signal. a workout you left open offers to resume for 24 hours
- **the weight moves by itself:** hit every rep and the lift opens one step heavier next time. miss some and it stays. 3 hard sessions in a row and it backs off 10%. these rules are a Swift package checked against the web app's rules
- **first run:** 3 skippable questions (name, why you lift, how long you rest), then you lift
- **launch + home:** opens on workout day / rest day / done for today. home shows this week as 7 circles, today's lifts with the weight you'll use, and your goal
- **week planner:** tap the days you train, and it names them (3 days = push, pull, legs)
- **progress tab:** days this month, a month grid where you can open any day you trained, comebacks counted, and a line for each lift
- **tests:** 232 test functions in the repo (rules, saving, and UI tests that tap through a workout in the simulator)

### problems

- **my iPhone 15 has no Action button.** the draft plan was "start rest from the Action button". changing it to a Control Center / Lock Screen control. it's the same App Intent, so it'd still work from the Action button on phones that have one, I just can't test that part
- **it hasn't been to the gym yet.** a lot of screens got built before one real workout. that's backwards, so the gym test is first next week, before anything new
- **free signing runs out after 7 days,** so I have to reinstall from Xcode before every test + before the demo. and TestFlight needs the paid developer program
- **main is behind.** main only has the October rest timer. everything new is pushed, but it's on the feat/workout-loop branch and still has to be merged
- **the code is ahead of me.** Claude wrote the Swift. I picked what it does, reviewed it and tested it, but I couldn't write most of it myself yet. I'm going through it file by file with the 100 Days lessons that match
- the home screen was bland the first time (half the phone was empty). rebuilt it around "the day, then the proof"

### plans

- the table above. gym test first
- merge so main is the real app
- watch [Meet ActivityKit](https://developer.apple.com/videos/play/wwdc2023/10184/) and [Extend your app's controls across the system](https://developer.apple.com/videos/play/wwdc2024/10157/) before building the control
- screenshots + a short screen recording for the docs

### questions

- for "someone else testing it": does it have to be TestFlight, or is installing it on a classmate's phone with a cable ok?
- is JSON + `Codable` fine for workout history, or should I move to SwiftData before the App Store?
- best way to demo a Lock Screen timer in class? mirror the phone, or a screen recording?
- does a Control Center control work with free signing, or does it need the paid account?

### feedback from my partner

to add after we pair up in class on Nov 13

sources / AI assistance:
- behavior, wording, lift list and art come from my own [HabitaBull Lifting](https://github.com/wl3512-lab/habitabull-lifting) web app. [Barlow](https://github.com/jpt/barlow) fonts, SIL Open Font License
- Claude (Anthropic) helped with swift coding. I chose the features and the changes from the web version, reviewed and tested it, and am learning how it works. AI-assisted work

## week 09: MakeItSo + final proposal draft

[Week09 app + README](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week09) · [assignment](https://github.com/molab-itp/content-2026-ima/blob/main/weeks/09_multi.md#homework-week09) · [final project research](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/blob/main/Week07/final-research.md)

### final project proposal, first draft

**HabitaBull:** a lifting log for iPhone, built for the gym floor. one hand, sweaty, phone face down between sets, no signal in a basement gym. it's the native version of my web app ([habitabull.vercel.app](https://habitabull.vercel.app)) and I want to put it on the App Store. a web app can't buzz on iPhone, sit on the Lock Screen, or start from the Action button, so those are the parts worth building

**core, every version has this:** today screen → log a set → rest timer → history saved on the phone. the rest timer with a lock-screen notification + buzz already works ([habitabull-ios](https://github.com/wl3512-lab/habitabull-ios))

concepts:
- **A, gym floor (the plan):** rest countdown on the Lock Screen + Dynamic Island with a Live Activity, and "start rest" from the Action button / Control Center. the timer already stores an end time, so the countdown should fit. has to be tested on a real phone
- **B, progress tab (stretch):** progress pics in the app, with last time's photo as a see-through ghost on the camera so you stand in the same spot. reuses Progress Pics (week 07) + Ghost Cam (week 08)
- **C, rep counter (maybe later):** phone on the floor, the proximity sensor counts push-ups, different buzz for a new PR. easy for push-ups, hard if it needs Vision body pose
- **D, lift with a friend (probably not):** share sets or a rest timer through Firebase. it fits this unit, but accounts add privacy + account deletion work for App Review, and it fights "works offline"

work plan so far (full version next week):

| week | plan |
| --- | --- |
| 10 · Nov 6 | core loop: today → log a set → history in a JSON file |
| 11 · Nov 13 | proposal workshop, Live Activity rest countdown |
| 12 · Nov 20 | Action button / Control Center "start rest" (App Intents), build in class |
| 13 · Dec 4 | stretch: progress tab + ghost camera. TestFlight build so someone else can test. docs with sources, lessons learned, next steps |
| 14 · Dec 11 | present |

### app: MakeItSo

went with option 1, the class [09-MakeItSo](https://github.com/molab-itp/09-MakeItSo), a to-do list that saves to Cloud Firestore, running on my own Firebase project

progress:
- 2 hrs of Swift fundamentals practice
- made my own Firebase project + Firestore database (test mode), changed the team + bundle ID to `com.wl3512.MakeItSo`, swapped in my own `GoogleService-Info.plist`
- ran it on the iPhone 17 simulator and added a reminder. "Meal prep" is in my Firestore `reminders` collection, so it really saved to the cloud
- the repo is already the finished app, so I added due dates: a toggle + date picker on a reminder, the date shows under the title, and it turns red once it's late. saved to Firestore as an optional `dueDate`, so older reminders still load
- how it saves: `RemindersRepository` listens with `addSnapshotListener`, and `Reminder` is `Codable` like my week 06 JSON saving, it just goes to Firestore and not a file

problems:
- copied the wrong plist first. Downloads already had a `GoogleService-Info.plist` from another project, so the new one came down as `GoogleService-Info (1).plist`. caught it before running and fixed it
- removing a due date needed a change to how it saves: a nil date isn't in the encoded data, so `setData(merge: true)` would keep the old one. took out merge before testing, and clearing a date works
- Xcode said "Could not attach to pid" and told me to verify the code signature on the iPad simulator. signing was fine. the log shows the app got a normal stop signal (SIGTERM) about 11 seconds in, no crash report. most likely I switched to iPhone or hit Run again while it was still launching

plans:
- start the HabitaBull core loop (table above)
- still need to run HabitaBull + Ghost Cam on my real phone, since the Live Activity needs it
- week 10 proposal: full week-by-week plan on this page

questions:
- MakeItSo has no sign-in, so everyone shares one list. what does a safe rule setup look like before test mode expires?
- for HabitaBull: can Firestore be an optional backup while the app stays offline-first, or is that too much for this final?

sources / AI assistance:
- based on [molab-itp/09-MakeItSo](https://github.com/molab-itp/09-MakeItSo) and [Peter Friese's MakeItSo tutorial](https://peterfriese.github.io/MakeItSo/tutorials/makeitso/)
- I used Claude (Anthropic), November 5, 2026, to set up Firebase. AI-assisted work

## week 08: Ghost Cam

[Week08 app + README](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week08) · [assignment](https://github.com/molab-itp/content-2026-ima/blob/main/weeks/08_video.md#homework-week08) · [final project research](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/blob/main/Week07/final-research.md)

built on the class 08-CameraRecorder (Core Image filters on the live camera + record to Photos). my twist: a Ghost effect that leaves motion trails, like TouchDesigner's Feedback TOP but on the phone

progress:
- new Ghost effect: every frame gets mixed with the frame before it (`CIDissolveTransition`), so anything that moves leaves a fading trail. still things look normal
- pink slider for trail length (0 = no trail, 0.95 = long smeary trails), only shows while Ghost is on. bound straight to the `@Observable` model with `$model.trail`
- recording goes through the same filter function as the preview, so the trails end up in the saved video too
- part 1: Week01–Week07 folders are all in my repo already
- builds for the simulator with no errors. still need to run it on my phone and record a clip (the simulator has no camera)

problems:
- first idea for keeping the last frame was keeping the filter output. a `CIImage` is only a recipe, so every frame would contain every earlier frame's recipe and the app would choke. saving the rendered `CGImage` instead cuts the chain
- getting the class app to build at all: an Xcode build-service error that went away on retry, and the old `videoOrientation` API, now `videoRotationAngle` (notes in the CameraRecorder README)

plans:
- HabitaBull final: Live Activity rest timer first, then an Action button "start rest"
- new idea from this week: a form-check camera for a set, with the set timer burned into the video, using this same record-with-a-filter code

questions:
- is mixing full-size frames every frame OK for battery, or should the ghost run on a smaller image?
- for a form-check recorder, is AVAssetWriter (like the class app) or AVCaptureMovieFileOutput the better choice?

sources / AI assistance:
- based on [molab-itp/08-CameraRecorder](https://github.com/molab-itp/08-CameraRecorder), with FrameView from 08-FilterTheWorld


## week 07: Progress Pics

[Week07 app, screenshots, and checks](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week07) · [assignment](https://github.com/molab-itp/content-2026-ima/blob/main/weeks/07_photo.md#homework-week07) · [final project research](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/blob/main/Week07/final-research.md)

built on the class Instafilter demo, but with two photos: a before/after progress-pic compare, a test run of a progress feature for HabitaBull

progress:
- pick a before and an after (PhotosPicker, so the app only ever gets those 2 photos). it reads when each was taken from the EXIF data and says how many days apart they are. if the after is older, a Swap button shows up
- same Core Image look on both (Original / Mono / Noir / Sepia), plus "even out lighting" (Core Image auto-enhance on each photo)
- drag a line across to compare, or side by side. share button makes a 1080px side-by-side card with ImageRenderer
- 20 automated checks on the photo code (EXIF date, sideways photos turned upright, shrinking, day counting, every look, the lighting fix). builds with no warnings
- part 1: midterm checklist is in my repo README. part 3: WWDC research for HabitaBull, 7 phone-only ideas

problems:
- photos have more than one date in them. the EXIF "original" date is when it was taken, the TIFF date is when it was last edited. sips showed me the wrong one. the app uses DateTimeOriginal
- phone photos are often stored sideways with an orientation tag. CGImageSource with the "with transform" option turns them upright
- the before photo sits on top of the after, cut off with a mask at the line. both need the exact same frame or they don't line up
- opening a 12 MP photo froze the screen for a moment, so that moved off the main thread with Task.detached

plans:
- HabitaBull is the final. next: Live Activity rest timer on the lock screen (the timer already stores an end date, so it should fit), then an Action button / Control Center "start rest"
- add progress pics to HabitaBull as a tab, maybe with a camera ghost of the last pic so you stand in the same spot

questions:
- keep progress pics in the app's own storage (more private) or leave them in Photos?
- do some apps strip the EXIF date when a photo is shared (AirDrop, iCloud, chat apps)?
- anything to know about TestFlight before the final?

sources / AI assistance:
- based on [molab-itp/07-Instafilter](https://github.com/molab-itp/07-Instafilter) / Paul Hudson's Instafilter
- Claude (Anthropic), October 22, 2026, wrote the app code, checks, README, and research notes and made the simulator screenshots. AI-assisted work

## week 06: iDine + JSON order saving

[Week06 project, notes, and checks](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week06) · [assignment](https://github.com/molab-itp/content-2026-ima/blob/main/weeks/06_data.md#homework-week06)

progress:
- iDine now saves its order to `order.json` in the app's Documents directory and loads it when the app starts. Adding and deleting items both save, including an empty order. The total comes from the restored items.
- the class Router example is also in Week06. The README connects the examples to `@State`, `@Environment`, `@Observable`, `didSet`, `Codable`, and error handling.
- automated checks cover restoring orders and totals, duplicate food, deletion, first launch, and a damaged JSON file. Run instructions are in the README.
- the iPhone simulator build and all eight model checks passed. Screenshots in the README show the same five-item order before and after stopping and relaunching the app.

problems:
- the starter order lived only in memory, so it disappeared when the app exited. The new observer saves whenever the array changes, including direct deletion from the list.
- repeated menu items share a menu-item ID; the Order list now uses a separate row position for each occurrence.
- an unreadable file needs an explicit error message. Loading leaves the original file in place, and failed saves also show a message.

plans:
- review the save/load flow and apply the same idea to a small HabitaBull workout log.
- continue Swift fundamentals practice. This week’s 4.5 hours cover the Swift class work, persistence implementation, checks, and simulator verification.

questions:
- when should file saving move off the main thread?
- when would a growing workout log benefit from SwiftData instead of JSON?
- what is a good recovery flow for a damaged saved file?

sources / AI assistance:
- based on [molab-itp/06-iDine](https://github.com/molab-itp/06-iDine) / [Paul Hudson's iDine](https://github.com/twostraws/iDine), plus [06-Router](https://github.com/molab-itp/06-Router).

## week 05: BasicNav + AppStorage

[Week05](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week05): missed class so I put BasicNav together from the class notes (claude helped set up the project), then added @AppStorage to it

progress:
- home is a NavigationStack list linking to every page: the 8 shape pages from 03-ImageUiDemo, the UIGraphicsImageRenderer page, and PlayAudioView from 04-Audio-State-Demo
- part 2: page 8 saves the shape, size + fill with @AppStorage, and the audio page remembers which sound you picked. close the app, open it again, still there
- @AppStorage is basically @State that saves to UserDefaults, it's like a one word change

new stuff this week:
- NavigationStack + NavigationLink: the newer NavigationView. you only want 1, at the top. pages you push into don't get their own
- List + Section for the grouped home screen, ForEach over an array of SF Symbol names for the shape pages
- UserDefaults = a small key → value store on the phone, only for this app. @AppStorage("len") reads + writes it, and the view redraws when it changes. same key in 2 views = same value
- $len still works with @AppStorage like with @State, so the Slider / Toggle / Picker code didn't change at all
- a computed property instead of 2 variables you have to keep in sync (soundFile comes from soundIndex). % wraps back to the first sound
- bundled audio: Bundle.main.path(forResource:) finds the file inside the app, AVAudioPlayer plays it, TimelineView keeps the time display updating
- UIGraphicsImageRenderer (UIKit) draws a UIImage → Image(uiImage:) shows it in SwiftUI
- all the files in an app share 1 namespace, so 2 ContentViews = "invalid redeclaration". renamed the graphics one to GraphicsView

problems:
- missed class, so I had to work out from the bullet list what BasicNav was even supposed to be
- pages 5 + 6 had their own NavigationView inside the home one → 2 nav bars stacked. took them out
- the audio page had soundIndex and soundFile as 2 separate @States that had to stay in sync. made soundFile come from the index so only 1 thing gets saved

plans:
- Swift Language Fundamentals (need to find out which one, see questions)
- final project, "what can you only do on your phone?" → for the gym logger: haptics on the rest timer, works offline in a basement gym, maybe a push-up counter: phone on the floor under your face, the proximity sensor counts every time you go down
- watch Meet MapKit for SwiftUI + What's new in SwiftUI on wwdcnotes
- next week's JSON demo → save a whole workout log, not just a few settings

questions:
- which Swift Language Fundamentals are we supposed to do? couldn't find a link
- @AppStorage is only for simple stuff (Int, String, Bool...) right? a list of workouts would need JSON / a file?
- does UserDefaults get wiped if you delete the app?

## week 04: SongPlayer

[Week04](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week04): a music app with 2 pages

- **page 1:** playlist with 3 songs (Daft Punk, Young Thug, a free Pixabay track), song lengths + total time, and a mini player bar at the bottom
- **page 2:** now playing. cover, progress slider with elapsed / remaining time (drag to skip around), play/pause, back/next. the next song plays when one ends
- audio is AVAudioPlayer, time is a Timer ticking 4x a sec to move the slider
- the slider keeps its own value while you drag so the timer doesn't yank it back, then it seeks when you let go

questions:
- Timer vs TimelineView (used that last week) for a progress bar, which is better?
- is it ok to have real songs in a public class repo?

## week 03: Canvas-Explore

[week03](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/week03/homework-week3): built on [03-Canvas-Explore](https://github.com/molab-itp/03-Canvas-Explore). tab view with 4 screens: 10 print grid, random circles, animated 10 print (TimelineView), and the starter shapes

- TRY exercises on paper (~1.5 hr). messed up reversing words, I reversed the letters lol. fix: split(separator: " ").reversed().joined(separator: " ")
- Unwrap review: worst at closures + optionals, redid both
- first @State with the counter app in class, then WeSplit (days 15–16)
- random stuff made inside Canvas reshuffles on every redraw → keep it in @State
- Canvas has no size until layout → GeometryReader
- almost committed the build/ folder, oops

questions:
- does the Canvas closure rerun on every redraw? (pretty sure yes)
- Double vs CGFloat, does it matter in SwiftUI?

## week 02: image playground

[Week02](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week02): 2000×2000 UIGraphicsImageRenderer image, 8×8 grid of random pink/magenta circles, sparkles symbol in the middle, my name in text, saved as a png

- days 8–14. closures (day 9) were the hardest, sorted { $0 < $1 } clicked once I saw it's just a JS arrow function
- hit mutating, super.init order, and protocol { get } errors, all fixed
- symbol drew black → needed .alwaysOriginal for the tint to work
- hue is 0–1 not 0–360, so everything came out red at first

## week 01: text art playground

[Week01](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week01/MyPlayground.playground): sine-wave shading, a triangle, and a random band, all in text characters

- days 1–7 of 100 Days
- name[0] doesn't work on strings in swift, wrote a little charAt helper
- Int * Double won't compile, swift never converts number types for you
- 0...y vs 0..<y off-by-one on the triangle
- forgot to normalize the sine waves so everything was the darkest block
