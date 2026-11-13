# Week 1

Chapters: About Swift -> Strings and Characters

| Day | Topic | Hours | Issues / errors |
|-----|-------|-------|-----------------|
| 1 | About Swift | 0.5 | none |
| 2 | Version Compatibility | 0.5 | none |
| 3 | A Swift Tour | 2 | none |
| 4 | The Basics | 2 | the difference between `let` and `var`, and type annotations, was confusing at first |
| 5 | Basic Operators | 1 | none |
| 6 | Strings and Characters | 1 | none |

Total hours: 7

Reflection: Most of the chapters were easy to follow, and I tried small examples while reading. The Basics took me the longest, because I had to understand when to use `let` and when to use `var`, and how types work. Strings and Characters was very useful for my playground, because I built every shape by adding emojis to a string one by one.

**homework01 (11/09/2026)**

week 1 playground -- emoji shapes

- I made three shapes out of emojis: a **triangle**, a **rhombus** and a hollow **box** with a ✨ frame.
- The triangle and rhombus use a list of emojis (🌸 🌿 🍀 🌺 ⭐️) and go back to the first one when the list runs out, using `%`.
- I wrote small functions like `makeLine`, `triangle`, `rhombus` and `box`, so I can change the size of every shape with one number.

- The most challenging part was the rhombus: working out how many spaces to put before each row so the shape stays centred. An emoji is about two characters wide, so I had to use two spaces for each step.
- Next I want to try more shapes and maybe choose the emojis at random.

# Week 2

Chapters: Collection Types -> Functions

| Day | Topic | Hours | Issues / errors |
|-----|-------|-------|-----------------|
| 1 | Collection Types | 1 | none |
| 2 | Control Flow | 1 | none |
| 3 | Functions | 2 | argument labels (like `saying text:`) were confusing at first |

Total hours: 4

Reflection: Collection Types and Control Flow were easy to follow, and I used arrays and `for` loops a lot in my playground this week. Functions took longer, because a parameter can have two names: one used when you call the function and one used inside it. After writing my own functions like `bubble(saying:)` it made sense, and the code became much easier to read.

**homework02 (18/09/2026)**

week 2 playground -- ASCII art conversation between a sun and an eagle

- I loaded two ASCII drawings (a sun and an eagle) from text files and split them into an array of lines.
- I wrote small functions to put two drawings side by side, add empty rows above a drawing, and make a speech bubble that fits the text.
- The sun says "hey. you are in my sky." and the eagle answers "i was here first, bird." At the end both are shown together.

- The most challenging part was lining up two drawings next to each other, because each line has a different length and needs extra spaces.
- Next I want to add more characters and maybe make the conversation random.

# Week 3

Chapters: Closures -> Methods

| Day | Topic | Hours | Issues / errors |
|-----|-------|-------|-----------------|
| 1 | Closures | 2 | the short closure syntax (`$0`, `$1`) was confusing at first |
| 2 | Enumerations | 1 | none |
| 3 | Structures and Classes | 1 | none |
| 4 | Properties | 1 | none |
| 5 | Methods | 1 | none |

Total hours: 6

Reflection: Closures were the hardest topic for me, because there are many ways to write the same closure. After writing a few small examples step by step it made more sense. Structures and Classes was the most useful chapter, because I learned that a struct is copied and a class is shared. I used a struct in my app this week to store each line of the pattern.

**homework03 (25/09/2026)**

week 3 app -- a "10 Print" random pattern app with 2 pages (tabs)

- **Pattern** – draws a grid of random lines, `\` or `/`, in random colors (red, green, yellow, blue, black) using a `Canvas`. Each line is saved as a `Slash` struct in an array. The "New Pattern" button makes a new random picture.
- **About** – a short text that explains how the pattern works.

- The most challenging part was calculating the start and end point of each line, so that every line fits exactly inside its cell.
- Next I want to try more shapes and colors, and maybe animate the pattern.

# Week 4

Chapters: Subscripts -> Optional Chaining

| Day | Topic | Hours | Issues / errors |
|-----|-------|-------|-----------------|
| 1 | Subscripts | 1 | none |
| 2 | Inheritance | 1 | none |
| 3 | Initialization | 2 | confused about when to use `super.init` |
| 4 | Deinitialization | 1 | none |
| 5 | Optional Chaining | 1 | none |

Total hours: 6

Reflection: Most topics were clear and I tried small examples for each one. Initialization was the longest chapter and the hardest for me, because a subclass has to set its own properties before calling `super.init`. After writing a few small classes it made more sense. Optional chaining was useful, because with `?.` I can safely get a value that might be `nil` without the app crashing.

**homework04 (02/10/2026)**

week 4 app -- my first SwiftUI app with 2 pages (tabs)

- **Clock** – shows the current time and updates every second using a `Timer`.
- **Timer** – a 10 second countdown with Start, Stop and Reset buttons. It shows "Time is up!" in red when it reaches 0.

- The most challenging part was making the countdown stop at 0 and only count down while it is running.
- Next I want to add more pages, try different fonts, and save data in the app.

# Week 5

Chapters: Error Handling -> Extensions

| Day | Topic | Hours | Issues / errors |
|-----|-------|-------|-----------------|
| 1 | Error Handling | 1 | none |
| 2 | Concurrency | 2 | hard to understand async / await at first |
| 3 | Macros | 1 | none |
| 4 | Type Casting | 1 | none |
| 5 | Nested Types | 1 | none |
| 6 | Extensions | 1 | none |

Total hours: 7

Reflection: Most topics were easy to follow and I tried small examples for each one. Concurrency was the hardest part, because the code does not always run in the order it is written. After trying a few `async` / `await` examples it made more sense. Extensions were the most useful for me, because I can add new features to types that already exist.

**homework05 (09/10/2026)**

week 5 app -- a SwiftUI app with 4 pages (tabs)

- **Clock** – shows the current time and updates every second using a `Timer`.
- **Timer** – a 10 second countdown with Start, Stop and Reset buttons.
- **Fonts** – shows different fonts: the system font, and a font I downloaded from Google Fonts (Pacifico). I loaded the font in code, so I did not need to change the Info.plist.
- **Score** – you log in with your name and change a score with + and − buttons. The page shows your best score and an emoji that changes with the score. I used `@AppStorage`, so the name and score are saved after the app is closed.

- The most challenging part was getting the custom font to work, because you have to use the font's exact PostScript name.
- Next I want to add more pages and try connecting them, for example using the score from one page in another page.

# Week 6

Chapters: Protocols -> Memory Safety

| Day | Topic | Hours | Issues / errors |
|-----|-------|-------|-----------------|
| 1 | Protocols | 1 | none |
| 2 | Generics | 1 | none |
| 3 | Opaque and Boxed Protocol Types | 1 | hard to understand `some` vs `any` |
| 4 | Automatic Reference Counting | 1 | none |
| 5 | Memory Safety | 1 | none |

Total hours: 5

Reflection: Protocols and Generics were clear after a few small examples. Opaque and Boxed Protocol Types was the hardest, because `some` and `any` look similar. I also noticed that SwiftUI uses `some View` everywhere, so this topic helped me understand my own code.

**homework06 (16/10/2026)**

week 6 app -- my week 5 app with a new **Layers** page (5 tabs in total)

- **Layers** – you pick a symbol, a color and a size, and each new layer is stacked on top of the others in a `ZStack`. The layers are saved as JSON, so they stay after the app is closed. I used the same idea as the 06-ImageEditDemoJSON demo: a `Codable` model that is saved to a file.
- The most challenging part was saving and loading the layers with `JSONEncoder` and `JSONDecoder`.
- Next I want to add an edit screen, so I can change a layer after I add it.

# Week 7

Chapters: Access Control -> Types

| Day | Topic | Hours | Issues / errors |
|-----|-------|-------|-----------------|
| 1 | Access Control | 1 | none |
| 2 | Advanced Operators | 1 | none |
| 3 | About the Language Reference | 0.5 | none |
| 4 | Lexical Structure | 1 | none |
| 5 | Types | 1.5 | hard to understand all the different kinds of types |

Total hours: 5

Reflection: Access Control and Advanced Operators were clear after a few small examples, for example using `private` to hide a property. The Language Reference was harder to read than the other chapters, because it describes the rules of the language in a very formal way. Types was the longest chapter and the hardest, because there are many kinds (function types, tuple types, optional types and more). I understood it better when I connected it to the code in my own app.

**homework07 (23/10/2026)**

week 7 app -- my week 6 app with a new **Stickers** page (6 tabs in total). It is based on the Instafilter example from class, with my own twist.

**Progress**
- You pick a photo with `PhotosPicker` and change it with a Core Image filter (Sepia, Pixellate, Blur and more) using an intensity slider.
- My twist: you can add emoji stickers on top of the photo and drag them around with a finger. This is the same idea as the layers in week 6.
- The Save button makes one picture of the photo and stickers together with `ImageRenderer` and saves it to the Photos app.

**Problems**
- The photo showed up turned 90 degrees. Core Image ignores the photo's orientation, so I redraw the photo upright before using the filter.
- Saving did nothing after I tapped "Don't Allow". Now the app asks for permission, and if it is denied it shows a message and a button to open Settings.
- The app crashed sometimes. Big photos were too large for the filters, so I shrink the photo when it is picked.

**Plans**
- Add text captions on the photo, using the custom font from week 5.
- Let stickers be resized and rotated, not only moved.
- Show a small preview of each filter before choosing it.
- Researching interesting stuff for final project.

# Week 8

Chapters: Expressions -> Patterns

| Day | Topic        | Hours | Issues / errors |
|-----|--------------|-------|-----------------|
| 1   | Expressions  | 1     | none |
| 2   | Statements   | 1     | none |
| 3   | Declarations | 1     | none |
| 4   | Attributes   | 1     | hard to understand what `@` attributes actually do behind the scenes |
| 5   | Patterns     | 1     | none |

Total hours: 5

Reflection: Expressions and Statements were mostly review, since I already use `if`, `switch` and `guard` in my apps. Attributes was the most interesting part, because my code is full of them: `@State`, `@Observable`, `@ObservationIgnored`, `@escaping` and `@main`. Now I understand they are not magic, they just add extra behavior to a declaration. Patterns helped me understand `switch` with enum cases and `if let` / `guard let`, which I use a lot in my camera code.

**homework08 (30/10/2026)**

week 8 app -- **Filter Cam**, based on the 08-CameraRecorder class example

- **Filter Cam** – live front camera video with Core Image filters (Noir, Comic, Pixel, Crystal, Thermal, Sepia, Twirl, Bloom). I can take a filtered photo or record a filtered video, and both are saved to the Photos library.
- On top of the example I added a **strength slider** for the filters, a **photo button**, a **recording timer**, new filters (Noir and Twirl), and I mirrored the saved video so it looks the same as the preview.
- The most challenging part was understanding how each camera frame goes through the filter and then gets written into the video file with `AVAssetWriter`. I also had to fix warnings: adding `import Combine` for the timer and changing `videoOrientation` to `videoRotationAngle`.
- Xcode still shows some deprecation warnings for `AVAssetWriter` in iOS 27, but the app works fine.
- Next I want to add a button to switch between the front and back camera.

# Week 9

**homework09 (06/11/2026)**

week 9 app -- **FireCards**, based on the 09-FireCards class example

- **FireCards** – flashcards saved in Firestore with anonymous sign-in. I connected the app to my own Firebase project, so the cards are saved in my own database.
- On top of the example I added a **card counter** ("12 cards, 5 learned"), a **shuffle button**, a **search bar** for questions, **favorites** saved in Firestore, and an **edit form** to change a card's text.
- The most challenging part was the setup, not the code. I hit Apple's App ID limit, so I reused an old bundle ID and registered it as a new iOS app in Firebase. I also had to free up disk space to build the Firebase packages.
- New fields like `favorite` and `learned` are optional (`Bool?`), because older cards don't have them and would fail to load otherwise.
- Shuffling kept resetting when Firestore sent updates, so I save the shuffled order and apply it again.
- Next I want to add sorting so favorite cards show first.

**Final project proposal (first draft)**

**Campus Secrets** – an iOS app for leaving short voice notes at real places around NYU.

- Each note appears as a locked pin on a map and only unlocks when someone is within about 30 meters of it. Walking through campus becomes a way to discover what other people thought and felt in the same spot.
- Users can record a note wherever they are, browse nearby pins, and tap an unlocked pin to listen.
- I plan to build it with SwiftUI, MapKit, Core Location, AVFoundation, and Firebase for storing notes and audio.
- The main challenges will be GPS accuracy around tall buildings and demoing it in class, so I will leave notes in the classroom ahead of time.
- If I have extra time, I will add a notification when you walk past a note.

Campus Secrets – Final Project Proposal
Project Overview
Campus Secrets is an iOS application designed for the NYU community to leave and discover short, location-based voice notes at real places around campus.

When users walk through campus, the app transforms physical spaces into an interactive audio map. Each note appears as a locked pin and only unlocks when someone is physically within approximately 30 meters of its location. This creates a spontaneous, location-aware storytelling experience where users can discover what other people thought, felt, or experienced in that exact spot.

Core Features
Voice Recording: Record a short voice note wherever you are on campus.

Interactive Map & Locked Pins: Browse nearby pins on a map interface. Pins remain locked until the user is within range.

Proximity Unlocking: Automatically unlocks notes when the user comes within ~30 meters of the pin's coordinates.

Audio Playback: Tap an unlocked pin to listen to the recorded memory or thought.

Tech Stack
UI Framework: SwiftUI

Mapping & Location: MapKit, Core Location

Audio: AVFoundation (for recording and playback)

Backend & Database: Firebase (Firestore for note metadata/coordinates, Firebase Storage for audio files)

Challenges & Mitigation Strategies
GPS Accuracy: Tall urban canyons and buildings around campus can cause GPS drift. Mitigation: Implement smooth location filtering and rely on generous proximity radiuses (~30 meters).

Live Class Demo: Guaranteeing a successful live demo when location-dependent features can be unpredictable indoors. Mitigation: Pre-record and plant notes directly inside the presentation classroom ahead of time.

Stretch Goals
Geofence Notifications: Push notifications or local alerts that trigger when a user walks past a hidden note without actively looking at the app.

Week-by-Week Work Plan
Week 1: Project Setup & Backend Architecture
Initialize the Xcode project and configure SwiftUI architecture.

Set up Firebase project (Firestore database schema for pins/notes and Firebase Storage bucket for audio files).

Design basic UI wireframes for the Map view, Recording view, and Listening view.

Week 2: Location Services & MapKit Integration
Request and handle Core Location permissions in SwiftUI.

Integrate MapKit to display the user's current location and render custom map annotations (pins).

Test basic coordinate tracking and map region updates around campus.

Week 3: Proximity Logic & Unlocking Mechanism
Implement distance calculation logic between the user's live coordinates and pin coordinates.

Build the state management system to transition pins from "locked" to "unlocked" when the user is within ~30 meters.

Test GPS tracking accuracy on the move.

Week 4: Audio Recording and Playback (AVFoundation)
Integrate AVAudioRecorder to allow users to record audio notes within the app.

Write functions to upload audio files to Firebase Storage and sync metadata (latitude, longitude, timestamp) to Firestore.

Integrate AVAudioPlayer to handle playback when an unlocked pin is tapped.

Week 5: UI/UX Refinement & Integration
Connect all SwiftUI views into a cohesive, polished user experience.

Design intuitive visual indicators for locked vs. unlocked pins.

Conduct field testing around campus to verify real-world usability and audio performance.

Week 6: Polish, Pre-Planting, & Demo Preparation
Fix bugs, optimize location polling battery usage, and clean up UI animations.

Pre-demo prep: Plant test voice notes inside the presentation classroom ahead of time to ensure a flawless live presentation.

Final code cleanup and documentation.