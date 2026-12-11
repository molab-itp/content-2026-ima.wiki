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

# Week 10

# Final Project Proposal

Project: **Campus Secrets**

| Week | Focus | Hours | Tasks / Deliverables | Issues / errors |
| --- | --- | --- | --- | --- |
| 1 | Project Setup & Backend Architecture | 5 | Initialize Xcode project with SwiftUI, configure Firebase project, set up Firestore collections for notes/pins, and set up Firebase Storage for audio files. | none |
| 2 | Map & Location Tracking | 5 | Request and manage Core Location permissions; integrate MapKit to display user's live location and render custom map pins across campus. | none |
| 3 | Proximity Calculation & Unlocking Logic | 5 | Implement distance calculation algorithms to track user proximity to pin coordinates and create state management for unlocking pins within a ~30-meter radius. | managing location polling frequency for battery efficiency |
| 4 | Audio Recording & Playback (AVFoundation) | 5 | Integrate AVAudioRecorder to capture voice notes, upload files to Firebase Storage, sync metadata to Firestore, and use AVAudioPlayer for playback on tapped unlocked pins. | handling audio session interruptions and file format compatibility |
| 5 | UI/UX Refinement & Campus Field Testing | 5 | Connect all SwiftUI views into a polished user experience, distinguish locked vs. unlocked visual states, and perform real-world testing around NYU buildings. | GPS drift and signal reflection in urban canyons |
| 6 | Demo Preparation, Polish & Stretch Goals | 5 | Fix final bugs, optimize performance, pre-record and plant notes inside the presentation classroom ahead of time, and implement push/local notifications for nearby hidden notes if time permits. | none |

Total hours: 30

**Campus Secrets** – an iOS app for leaving short voice notes at real places around NYU.

- Each note appears as a locked pin on a map and only unlocks when someone is within about 30 meters of it. Walking through campus becomes a way to discover what other people thought and felt in the same spot.
- Users can record a note wherever they are, browse nearby pins, and tap an unlocked pin to listen.
- I plan to build it with SwiftUI, MapKit, Core Location, AVFoundation, and Firebase for storing notes and audio.
- The main challenges will be GPS accuracy around tall buildings and demoing it in class, so I will leave notes in the classroom ahead of time.
- If I have extra time, I will add a notification when you walk past a note.

# week 11

**homework11 (20/11/2026)**

**final project - progress**

- This week I started my final project, **Renew**, an app that helps you keep track of your subscriptions (Spotify, Netflix, ChatGPT, etc.) so you don't get surprised by charges you forgot about.
- I set up the data model with SwiftData. Each subscription has a name, price, billing cycle (weekly, monthly or yearly), category, next payment date and a free trial toggle. The app saves everything on the phone, so the list stays after you close the app.
- The main screen shows how much you spend per month in big numbers, and how much that is per year. Weekly and yearly subscriptions are converted to a monthly amount, so everything can be added together fairly.
- Below the total there's a list of all subscriptions, sorted by the closest payment date. Each row shows the price, the billing cycle and a countdown like "Renews in 3 days" or "Renews tomorrow". Free trials are shown in orange, with "Trial ends" instead of "Renews".
- The + button opens a form where you can add a new subscription.
- I also created empty files for the reminders and the spending chart, which I plan to build next.
- Problems I noticed in this version: I made a typo in "Monthly", the form doesn't let you choose a category yet, and there's no way to edit or delete a subscription. These are the first things I will fix next week.

# week 12

**homework12 (04/12/2026)**

**final project - progress**

- This week I turned the prototype into a full working app. I fixed the "Monthly" typo and added the missing category picker. Fixing the typo taught me that changing how saved data looks is risky: old data no longer matched, and I had to delete the app and start fresh.
- I gave the app its own look: a dark theme with purple colors, all stored in one Theme file so I can change them in one place. I also added a mascot, a round purple character with a bell, which floats gently on the screen and is also the app icon.
- You can now tap a subscription to edit it, or swipe left to delete it. The app warns you if you try to add a subscription you already have, and you can't save one without a price.
- I added reminders. The app sends a notification a few days before something renews, and in Settings you can choose 1, 3 or 7 days before, or on the day. Free trials get an extra reminder one day before they end, since that's the last chance to cancel. To test this without waiting days, I temporarily set the reminder to show after 10 seconds.
- Payment dates now move forward by themselves. When a renewal date passes, the app jumps it to the next one (Dec 30 → Jan 30). I used Apple's Calendar for this, so it works with short months and leap years.
- The home screen now has a "Coming up this week" card that shows the real amount you'll be charged in the next 7 days, and a donut chart showing which categories cost the most.
- The biggest feature this week is **screenshot scanning**. You pick a screenshot of a subscription page, and the app reads the text with Apple's Vision framework, all on the phone, with nothing uploaded. Then it fills in the name, price, billing and date.
- Scanning was the hardest part. I tested it with my real Spotify and Claude screenshots, and both had problems at first. Spotify never writes "Spotify" on the page, only the logo, so I added clue words like "Premium Student". The Claude page says "usage every week", so the app thought it was a weekly subscription. It also picked up "$100 in API credits" as the price. I changed the app to only trust exact billing phrases like "/month", and to skip lines about credits. If the app can't find something, it leaves the field empty instead of guessing.
- Next steps: grouping the list into "This week / This month / Later", a home screen widget, and a way to mark subscriptions as cancelled and see how much money you saved.

# week 13

**homework13 (DD/MM/2026)**

**final project - final version**

- This week I finished **Renew** and wrote the full documentation for it (README in the `renew` folder: features, how the app works, the main files, how scanning and reminders work, and how to run it).
- The final app can:
  - track subscriptions,
  - show monthly and yearly spending,
  - show what's due in the next 7 days,
  - show a tappable spending chart by category,
  - read subscription details from a screenshot,
  - send reminders before things renew,
  - move payment dates forward by itself after each renewal.
- Tapping the big purple spending card opens an **All Subscriptions** page, where subscriptions are grouped into **This week**, **Within a month** and **Later**.
- Everything works offline and stays on the phone. There are no accounts, no internet and no bank connection.

**User testing**

I asked my friends **Amina** and **Mukhlisa** to try the app on my iPhone. I didn't explain anything first. I gave them tasks like "add a subscription", "add one from a screenshot", "change a price" and "delete one", and watched where they got stuck. I also kept testing it myself with my real subscriptions.

| Found by | What happened | What I changed |
|---|---|---|
| Amina | Scanning a Spotify screenshot left the name empty. The page only shows the Spotify logo, never the word "Spotify", and the scanner can only read text. | Added "clue words". If the screen says "Premium Student" or "Your Library", the app knows it's Spotify. |
| Mukhlisa | Scanning a Claude billing page said the subscription was **weekly**, because the page says "usage every week". | The app now only trusts exact billing phrases like "/month", "per year" or "weekly". |
| Mukhlisa | The same Claude page made the app pick **$100** as the price. That was "$100 in API credits", not the real price. | The scanner now skips lines about "credits" or "balance". |
| Mukhlisa | The Claude page doesn't show the real price, so the subscription could be saved for $0. | Save stays disabled until a price is entered, with an orange hint "Enter a price to save". |
| Mukhlisa | She wanted to tap the big purple card with the total ($103/month, $1,200/year) to see all her subscriptions, instead of scrolling past everything on the home screen. | The purple card now opens an **All Subscriptions** page. The home screen became a clean dashboard (total, this week, chart), and the full list is grouped into This week / Within a month / Later. |
| Mukhlisa | She wanted to tap the chart to see what percentage of her spending is AI, Streaming, etc. | The chart is now **tappable**. The selected slice pops out, the others fade, and the middle shows the category, its % and its monthly cost. The categories under the chart can be tapped too. |
| Mukhlisa | She suggested a **calendar view** of renewals, for when nothing is coming up in the next 7 days. | Good idea, but bigger than the time I had left, so I moved it to Next steps. |
| me | The price field started with "0", which had to be deleted every time. | The field now starts empty, with a gray placeholder. |
| me | It was easy to add the same subscription twice, for example by scanning the same screenshot again. | The app now asks "You already have Spotify. Add anyway?" |
| me | After a payment date passed, the row said "date has passed" and the reminder stopped. | Dates now move forward by themselves (Dec 30 → Jan 30), and reminders follow. |
| me | Reminders always came 3 days before, which didn't fit everyone. | Added Settings: on the day, 1, 3 or 7 days before. Free trials also get a reminder 1 day before they end. |

The main thing I learned from testing is that **every app shows its billing page differently**, so the scanner can't be perfect. That's why it only fills in what it's sure about and leaves the rest empty, instead of guessing wrong. Mukhlisa's feedback also showed me that the home screen was trying to do too much, and splitting it into a dashboard plus a separate list made the app feel cleaner.

**How I built it (and how I used AI)**

I used AI tools as a **tutor and helper**, mainly **Claude**, plus **ChatGPT** for the early plan and the mascot. For each feature, Claude gave me code in small pieces with explanations. I put each piece into the right files in Xcode myself, built the app, and tested it on my iPhone. I used Apple's documentation and tutorials to understand how the code works and why it's written that way.

- **Planning:** ChatGPT helped me write a big feature list at the start. It was way too much for one project, so I cut it down to the features that were actually useful and built them one small step at a time.
- **Mascot and app icon:** the mascot, a round purple character with a notification bell, was **inspired by Grokbot**. I made the image using **ChatGPT**, removed the background on my Mac for the in-app version, and used the original as the app icon.
  - [Apple Docs: Configuring your app icon](https://developer.apple.com/documentation/xcode/configuring-your-app-icon)
- **Saving subscriptions:** subscriptions are saved on the phone with **SwiftData**, so they stay after closing the app.
  - [WWDC23: Meet SwiftData](https://developer.apple.com/videos/play/wwdc2023/10187/)
  - [Hacking with Swift: SwiftData by Example](https://www.hackingwithswift.com/quick-start/swiftdata)
- **All Subscriptions page:** the purple card is wrapped in a **NavigationLink**, so tapping it opens a new page. That page splits subscriptions into three groups using one small function that finds "subscriptions renewing between X and Y days from now". Tap a row to edit it, swipe left to delete it.
  - [Apple Docs: NavigationLink](https://developer.apple.com/documentation/swiftui/navigationlink)
  - [Apple Docs: onDelete](https://developer.apple.com/documentation/swiftui/dynamicviewcontent/ondelete(perform:))
- **Screenshot scanning:**
  1. **PhotosPicker** lets you choose a screenshot.
  2. Apple's **Vision** reads the text, on the phone itself.
  3. My parser finds the name (known services and clue words), the price (with **Regex**) and the date (with **NSDataDetector**).

  Claude helped write the parser, and after user testing I worked with it to fix the cases that went wrong.
  - [Apple Docs: Recognizing Text in Images](https://developer.apple.com/documentation/vision/recognizing-text-in-images)
  - [Apple Docs: PhotosPicker](https://developer.apple.com/documentation/photosui/photospicker)
  - [Apple Docs: NSDataDetector](https://developer.apple.com/documentation/foundation/nsdatadetector)
  - [Apple Docs: Regex](https://developer.apple.com/documentation/swift/regex)
- **Reminders:** the app schedules **local notifications** at 9:00 AM a few days before each payment. The "how many days before" setting is saved with **AppStorage**.
  - [Apple Docs: Scheduling a notification locally from your app](https://developer.apple.com/documentation/usernotifications/scheduling-a-notification-locally-from-your-app)
  - [Hacking with Swift: Scheduling local notifications](https://www.hackingwithswift.com/books/ios-swiftui/scheduling-local-notifications)
  - [Apple Docs: AppStorage](https://developer.apple.com/documentation/swiftui/appstorage)
- **Moving payment dates forward:** I used Apple's **Calendar** instead of just adding 30 days, so it works with short months and leap years.
  - [Apple Docs: Calendar](https://developer.apple.com/documentation/foundation/calendar)
- **Tappable spending chart:** a donut chart made with **Swift Charts** (`SectorMark`). **chartAngleSelection** tells the app *where* around the circle you tapped, as a number like "27 out of 45". A small loop adds up the slices one by one until it passes that number, and that's the slice under your finger. The selected slice pops out, the others fade, and the middle shows its percentage.
  - [WWDC23: Explore pie charts and interactivity in Swift Charts](https://developer.apple.com/videos/play/wwdc2023/10037/)
  - [Apple Docs: SectorMark](https://developer.apple.com/documentation/charts/sectormark)
  - [Apple Docs: chartAngleSelection](https://developer.apple.com/documentation/swiftui/view/chartangleselection(value:))
- **What I decided and did myself:**
  - chose which features to build and which to skip (for example, no loading screen, no calendar for now, and no online AI API for scanning, so it's free and private),
  - designed the look of the app (dark theme, purple colors) and came up with the mascot idea,
  - set up the project, assets and app icon in Xcode,
  - ran the user testing and decided what to change based on it.

**What was hard**

- **Screenshot scanning:** reading the text was easy with Vision, but understanding it was hard (see the testing table).
- **Curly braces:** pasting code in the wrong place moved a `}` and gave confusing errors like "Expected declaration". Once, a misplaced `}` even put one piece of my code *inside* another, which only broke later when a new page needed it. I used Claude to understand these errors, fixed them myself, and learned to double-click a `{` in Xcode to see where its block ends.
- **Replacing code carefully:** when I made the purple card tappable, I accidentally deleted the lines that painted it purple, and it turned black. I learned to check exactly where a block starts and ends before replacing it.
- **Changing saved data:** fixing a typo in how data was saved ("Montly" → "Monthly") made the old data unreadable, so I had to delete the app and start over.
- **Dates:** "one month after Jan 31" isn't simple, because months have different lengths.
- **Testing notifications:** I couldn't wait days for a reminder, so I temporarily made it fire after 10 seconds.

**Next steps**

1. **Calendar view** (Mukhlisa's idea): a month grid with dots on renewal days, and tapping a day shows what's due.
2. **Home screen widget** that shows the next renewal without opening the app.
3. **Mark as cancelled and track savings**, so the app shows how much money I saved by cancelling.
4. **"Manage subscription" button** that opens the service's cancel page.
5. **Other currencies** (€, £, ₸), not only dollars.
6. **Split cost** for shared plans like Spotify Duo, so only my share is counted.
7. **Scan several screenshots at once.**
8. **More user testing** with more people, and more services and clue words in the scanner.

**Reflection**

I started with a simple list of subscriptions and ended up with an app I actually want to use. The most useful features turned out to be the small ones: reminders, and dates that update themselves. User testing changed the app more than I expected. Amina and Mukhlisa found problems I would never have noticed alone, and Mukhlisa's ideas made the home screen much cleaner. Building the scanner taught me that the hard part of a "smart" feature isn't the technology, it's all the messy real-world cases. AI made it possible to build features I couldn't have written alone yet, but I still had to understand where the code goes, why it breaks, and how to test it on a real phone.