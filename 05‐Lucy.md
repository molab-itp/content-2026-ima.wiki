# Lucy

github: [wl3512-lab](https://github.com/wl3512-lab) · repo: [molab-2026-ima-wl3512-lab](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab)

- **coded before:** mostly JS / p5.js, some Python, a bit of Arduino. swift is new
- **fav app:** I Am Sober. on day one it asks why you're quitting and shows it back to you on bad days. stole that idea for a gym app
- **final project:** [HabitaBull](https://github.com/wl3512-lab/habitabull-ios), the native iOS version of my lifting web app ([habitabull.vercel.app](https://habitabull.vercel.app)). one-handed, works offline in a basement gym. planning to put it on the App Store. research: [final-research.md](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/blob/main/Week07/final-research.md)

## tracker

| week | practice | hrs | project |
| --- | --- | --- | --- |
| 01 | 100 Days, days 1–7 | 6.5 | [text art playground](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week01/MyPlayground.playground) |
| 02 | 100 Days, days 8–14 | 7.5 | [image playground](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week02) |
| 03 | Unwrap + TRY + days 15–16 | 4.5 | [Canvas-Explore](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/week03/homework-week3) |
| 04 | – | – | [SongPlayer](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week04) |
| 05 | – | 3 | [BasicNav](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week05) |
| 06 | iDine JSON save/load + Router example (AI-assisted) | 4.5 | [iDine + JSON](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week06) |
| 07 | Progress Pics photo app + HabitaBull WWDC research (AI-assisted) | 3 | [Progress Pics](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week07) |
| 08 | Ghost Cam on the class CameraRecorder (AI-assisted) | 5 | [Ghost Cam](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week08) |
| 09 | Swift fundamentals + MakeItSo Firebase setup + due dates (AI-assisted) | 2 | [MakeItSo](https://github.com/wl3512-lab/molab-2026-ima-wl3512-lab/tree/main/Week09) |

36 hrs of practice so far, days 1–16 of [100 Days of SwiftUI](https://www.hackingwithswift.com/100/swiftui) done.
how I learn: ~1 hr a day, retype every example, checkpoints on paper first. coming from JS the syntax is fine, types + optionals are the hard part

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
- is running the finished MakeItSo repo enough for "build one of the tutorial apps", or should I rebuild it from the tutorial steps?
- MakeItSo has no sign-in, so everyone shares one list. what does a safe rule setup look like before test mode expires?
- for HabitaBull: can Firestore be an optional backup while the app stays offline-first, or is that too much for this final?

sources / AI assistance:
- based on [molab-itp/09-MakeItSo](https://github.com/molab-itp/09-MakeItSo) and [Peter Friese's MakeItSo tutorial](https://peterfriese.github.io/MakeItSo/tutorials/makeitso/)
- I used Claude (Anthropic), November 5, 2026, to set up Firebase, add the due date feature, and update my wiki. AI-assisted work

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
- Claude (Anthropic), October 28, 2026, suggested the ghost effect, wrote the code changes and README, ran the simulator build, and drafted this wiki entry. AI-assisted work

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
- OpenAI Codex (ChatGPT), October 15, 2026, implemented the persistence extension, storage status, duplicate-row fix, checks, and documentation, and assisted with verification and the wiki update. This is AI-assisted work based on the class examples.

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
