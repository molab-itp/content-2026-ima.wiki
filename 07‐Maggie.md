Maggie Lu | [maggiesapplejuice](https://github.com/maggiesapplejuice)

**Course repository:** [https://github.com/maggiesapplejuice/molab-2026-ima-maggiesapplejuice](https://github.com/maggiesapplejuice/molab-2026-ima-maggiesapplejuice)

The weekly reports below are replicated from my [repository README](https://github.com/maggiesapplejuice/molab-2026-ima-maggiesapplejuice/blob/7afe0f9e90d8a772af4258d4ff43c17802cdde4d/README.md).

## week 01

**Part 1: 100 Days of SwiftUI (Days 1–7)**

- **Resource:** https://www.hackingwithswift.com/100/swiftui
- **Time spent:** 7 hours

**Issues/errors:** Rough learning curve with Swift fundamentals, but I think I'll get the hang of it over time.

**Part 2: Homework**

Homework was surprisingly easier than I expected. No troubles with it.

**Original Week 1 links**

maggiesapplejuice -- [week1 hw](https://github.com/maggiesapplejuice/molar-2026-ima-maggiesapplejuice)
maggiesapplejuice -- [week 1 playground](https://github.com/jht9629-nyu/molab-2026-ima-jht/tree/main/Week01/MyPlayground.playground)

---

## week 02

**Part 1: 100 Days of SwiftUI (Days 8–14)**

- **Resource:** https://www.hackingwithswift.com/100/swiftui
- **Time spent:** 7 hours

| Day | Topic |
| --- | --- |
| 8 | Default values, throwing functions, and checkpoint |
| 9 | Closures, passing functions into functions, and checkpoint |
| 10 | Structs, computed properties, and property observers |
| 11 | Access control, static properties and methods, and checkpoint |
| 12 | Classes, inheritance, and checkpoint |
| 13 | Protocols, extensions, and checkpoint |
| 14 | Optionals, nil coalescing, and checkpoint |

**Part 2: Text art playground**

**`Week02/week2.playground`**: apple ASCII art using variables, loops, and string manipulation.

**Project link:** https://github.com/maggiesapplejuice/molab-2026-ima-maggiesapplejuice/tree/main/week2.playground

**Issues/errors:** No major issues, mostly the normal learning curve of getting comfortable with newer Swift concepts like classes and protocols.

---

## week 03

**Part 1: 100 Days of SwiftUI (Days 15–21)**

- **Resource:** https://www.hackingwithswift.com/100/swiftui
- **Time spent:** 7 hours

**Part 2: Homework**

**Apple juice tabs**

**Issues/errors:** Nothing much, just getting used to SwiftUI.

**Time spent:** 6 hours

---

## week 04

**Part 1: 100 Days of SwiftUI (Days 22–28)**

- **Resource:** https://www.hackingwithswift.com/100/swiftui
- **Topics:** finished Guess the Flag, views and modifiers, the Rock Paper Scissors milestone, and started BetterRest
- **Time spent:** 10 hours

**Part 2: Homework**

**`week 4/ContentView.swift`**: a two-tab emergency app built in SwiftUI.

- **SOS tab:** a big red button you have to hold for 3 seconds. It counts down 3, 2, 1, and if you let go early it cancels. After 3 seconds it opens a red alert screen with buttons to call or text your emergency contact. The text opens Messages with your alert message already filled in. The screen also shows your blood type and allergies.
- **Profile tab:** a form for your name, photo, emergency contact, medical info (blood type, allergies, medications), and a custom alert message. Everything is saved on the phone with `@AppStorage`, so the SOS tab can use it right away.

**Concepts used:** TabView, `@AppStorage`, `@State`, DragGesture, Task for the countdown timer, PhotosPicker, Link with `tel:` and `sms:` URLs

**Issues/errors:**
- The hardest part was getting the hold-to-count-down button to work. `onLongPressGesture` didn't let me show a countdown, so I used `DragGesture` with `minimumDistance: 0` to tell when the finger went down and came up, and cancelled the timer Task if they let go early.
- I had to strip spaces and dashes out of the phone number and percent-encode the message so the call and text links would work.

**Time spent:** 8 hours

---

## week 05

**Part 1: 100 Days of SwiftUI (Days 29–35)**

- **Resource:** https://www.hackingwithswift.com/100/swiftui
- **Topics:** Word Scramble (List, loading files from the bundle, UITextChecker), animations
- **Time spent:** 10 hours

**Part 2: Homework**

**`week 5/ContentView.swift`**: updated my two-tab SOS app from Week 4.

- Added haptics: a small buzz on each count (3, 2, 1) and a strong warning buzz when the alert screen opens
- Added a "Call 911" button that always shows, even if no emergency contact is saved
- The text message is now signed with your name from the Profile tab
- Medications now show on the alert screen (they were saved before but never displayed)
- Made one `bigButton()` helper for the white buttons instead of copying the same styling three times
- Switched from a string (`screen = "home"/"alert"`) to a Bool (`showAlert`) to switch screens
- The profile photo is now shrunk to 300 px wide before saving

**Concepts used:** `.sensoryFeedback`, helper functions that return views, computed properties, CharacterSet / percent-encoding, UIGraphicsImageRenderer

**Issues/errors:**
- The text message was getting cut off if it had symbols like `&` or `?`, because those have special meanings in a URL. I fixed it by removing them from the allowed characters so they get encoded too.
- Xcode warned that `.cornerRadius` is deprecated, so I switched to `.clipShape(.rect(cornerRadius:))`.
- Saving a full-size photo in `@AppStorage` was a bad idea since it's meant for small data, so I resized it first.
- The call button could break if the phone number had no digits in it, so I made it check `phoneDigits` instead of `contactPhone`.

**Time spent:** 12 hours

---

## week 06

**Part 1: 100 Days of SwiftUI (Days 36–42)**

- **Resource:** https://www.hackingwithswift.com/100/swiftui
- **Topics:** iExpense (`@Observable`, sheets, deleting items with `onDelete`, saving with `UserDefaults` and `Codable`) and Moonshot (loading JSON, scroll views, composing smaller views)
- **Time spent:** 10 hours

**Part 2: Homework**

**`week 6/ContentView.swift`**: added a new way of saving data to my SOS app.

- You can now save **multiple emergency contacts** instead of just one. Before, I used `@AppStorage`, which can only hold single values like one name and one phone number, not a list.
- Each contact is a `Codable` struct, and the whole list is saved as a JSON file (`contacts.json`) in the app's Documents folder, like the 06-ImageEditDemoJSON demo from class
- Wrote generic `saveJSON` and `loadJSON` functions that work with any Codable type
- Made a `ContactStore` class with `@Observable` and shared it with both tabs using `.environment`, so a contact added in Profile shows up on the SOS tab right away
- Profile tab: add contacts with a button, swipe left to delete one
- Alert screen: a Call and a Text button for every contact, inside a ScrollView so a long list still fits
- The first time the new version runs, it moves the one contact saved by the old version into the new list, so nothing gets lost
- Everything else (name, photo, medical info, alert message) still uses `@AppStorage`, since those are single small values

**Concepts used:** `Codable`, `JSONEncoder` / `JSONDecoder`, generic functions, the Documents directory, `@Observable`, `.environment`, `ForEach` with `.onDelete`, ScrollView

**Issues/errors:**
- I was editing in VS Code at first, but it can't run iPhone apps, so I had to switch to Xcode to test.
- When I opened my Swift file by itself in Xcode, I got "No such module 'UIKit'". That's because a loose file gets built as Mac code. I fixed it by creating a real iOS App project and putting the code inside it.
- Then I got "Invalid redeclaration of 'ContentView'" because I pasted the code into `MyApp.swift` instead of `ContentView.swift`, so there were two ContentViews. I fixed it by putting the code in ContentView.swift and keeping MyApp.swift as just the small `@main` file that starts the app.

**Plans:** let users edit a contact after adding it, and maybe add the user's location to the text message.

**Time spent:** 12 hours

---

## week 07

**Part 1: 100 Days of SwiftUI (Days 43–49)**

- **Resource:** https://www.hackingwithswift.com/100/swiftui
- **Topics:** Drawing (shapes, paths, `Canvas`-style drawing)
- **Time spent:** 10 hours

**Part 2: Homework**

**`week 7/week 7/Evidence.swift`, `ContentView.swift`, `PhotoHelpers.swift`**: added photos to my SOS app and made the alert screen simpler.

- **Contact photos:** you can add a photo to your emergency contact with `PhotosPicker`, either when you add them or by tapping their circle later. When you're panicking, a face is faster to recognize than a name. Without a photo it shows their initials.
- Each contact photo is shrunk to 300 px and saved as its own JPEG in the Documents folder, and `contacts.json` only keeps the file name. Every new photo gets a new random file name, so SwiftUI notices the change and redraws. Older contacts without a photo still load because of `decodeIfPresent`.
- **Evidence photos:** the alert screen has a "Record what's happening" section where you can take a photo with the camera or choose up to 5 from your library.
- SwiftUI doesn't have a camera view, so I wrapped UIKit's `UIImagePickerController` with `UIViewControllerRepresentable`, like the 07-PhotoPickBlender demo. The Coordinator passes the photo back to SwiftUI.
- Every evidence photo gets the time and GPS location drawn onto it with `UIGraphicsImageRenderer` (a see-through black bar with white text), so whoever receives it can see when and where it was taken. Library photos say "Added to SOS" instead of "Taken" because they might be older.
- The location comes from `CLLocationUpdate.liveUpdates()` with a `CLServiceSession`. It starts when the alert opens and stops when it closes, so it isn't tracking you the rest of the time.
- "Send to [contact]" opens Messages (`MFMessageComposeViewController`) with my contact, my SOS message, an Apple Maps link to my location, and the photos already filled in. If the phone can't send texts, it shows the share sheet instead.
- Evidence photos are saved with `.completeFileProtection` so they're encrypted while the phone is locked. They stay in a new "Saved evidence" section in Safety kit after the alert ends, where you can long-press to share or delete them.
- Made a `resizedImage` helper that shrinks photos and fixes ones taken sideways. Both contact photos and evidence photos use it.
- **One emergency contact:** went back to just one contact so there's no decision to make in an emergency. The + button hides once you've added someone, and the ⋯ menu next to them removes them. This also replaces the Week 6 swipe-to-delete, which didn't actually work because `.onDelete` only works inside a `List`.
- **SOS button:** replaced the 3, 2, 1 countdown with a white ring that fills up while you hold (`Circle().trim(from:to:)`) and text that says "Activating SOS…", so you can tell it's working at a glance.
- **Alert screen:** it now slides up as a card (`.sheet`) that you swipe down to end, instead of an "I'm safe" button. I took off the warning icon, the "Get help now" title and the medical info, so it only has ways to get help.
- The alert screen is black, and only the most urgent buttons are red: a big Call 911 in the middle of the screen, and Call and Text for my contact. Everything else is dark gray, so your eye goes straight to the red.
- My first idea this week was a lock screen wallpaper with your medical info on it, made with Core Image filters like the 07-Instafilter demo. I built it, but then removed it because it would show your name, health details and a contact's number to anyone who sees your phone, all the time. Evidence photos only happen during a real emergency.

**Concepts used:** `PhotosPicker`, `UIViewControllerRepresentable` and Coordinators, `UIImagePickerController`, `MFMessageComposeViewController`, `ShareLink`, `UIGraphicsImageRenderer`, `CLLocationUpdate` / `CLServiceSession`, file protection, `.sheet`, `Circle().trim`

**Issues/errors:**
- The dark bar behind the time and location stamp came out solid gray and erased the bottom of the photo. That's because `context.fill(rect)` uses the `.copy` blend mode by default, which replaces the pixels instead of drawing over them. I fixed it with `blendMode: .normal`.
- `UIGraphicsImageRenderer` uses the screen's 3x scale by default, so a "1200 px" photo was really 3600 px and the colors came out wrong. I fixed it by setting `format.scale = 1` and `preferredRange = .standard`.
- In the lock screen version, darkening the photo with `colorControls` brightness turned dark green areas completely black, because it subtracts the same amount from every color. `exposureAdjust` fixed it because it darkens by a percentage instead.
- I first made Call 911 a big circle like the SOS button, but it looked like you had to hold it too. I changed it to a wide button, so the only circle is the SOS button you hold.
- The simulator's camera can't actually take a picture and the simulator can't send texts, so I still need to test those on my iPhone.

**Plans:** test the camera and texting on my iPhone, and maybe add a Live Activity so the alert shows on the lock screen while it's active.

**Time spent:** 12 hours

---

## week 08

**Part 1: 100 Days of SwiftUI (Days 50–56)**

- **Resource:** https://www.hackingwithswift.com/100/swiftui
- **Topics:** Cupcake Corner (`Codable`, `URLSession` networking, haptics) and Bookworm (SwiftData)
- **Time spent:** 9 hours
- Past assignments: Weeks 1–7 all have folders in this repo already.

**Part 2: Homework (video manipulation app)**

**Project:** [`week 8/`](https://github.com/maggiesapplejuice/molab-2026-ima-maggiesapplejuice/blob/7afe0f9e90d8a772af4258d4ff43c17802cdde4d/week%208): `VideoEvidence.swift` (new), `Evidence.swift`

I added evidence videos to my SOS app. My twist on the 08-CameraRecorder demo is that the "filter" isn't a look. It writes the time and GPS location onto every frame, so the video itself shows when and where it was filmed.

- **Record video:** the alert screen now has Photo, Video and Choose. Video opens a full screen camera (the back camera, since you want to film what's happening, not your face).
- Like 08-CameraRecorder, every camera frame goes through Core Image before it's shown and recorded (`AVCaptureVideoDataOutput` → `CIImage` → `AVAssetWriter`). The preview shows the processed frame, so what you see is exactly what gets saved.
- **Time and location stamp on every frame:** the same see-through black bar from my Week 7 photos, but drawn onto the video. The time updates every second while recording.
- To reuse the bar, I moved it into its own `stampBar` function. Photos draw it once, and videos turn it into a `CIImage` and put it on top of each frame with `composited(over:)`.
- Making the bar image is slow, and the text only changes once a second, so I keep the last one and reuse it for the ~30 frames in between (`StampCache`).
- **Night boost:** the moon button brightens dark scenes with `exposureAdjust` and `noiseReduction`. I used exposure instead of brightness because of what I learned in Week 7: it multiplies, so dark areas don't turn gray or black.
- **Sound:** records the microphone too (`AVCaptureAudioDataOutput`). If you say no to the microphone, it still records video without sound.
- **One minute max** so the video is small enough to text. The timer at the top counts up to 1:00 and it stops on its own. The screen also won't auto-lock while you're recording.
- **Closing the camera while recording still saves the video**, so evidence isn't lost by swiping the wrong way.
- **Library videos:** Choose now lets you pick videos too. They get the same "Added to SOS" stamp on every frame using `AVVideoComposition` with a Core Image handler, then get exported at 720p. A spinner says "Stamping video…" while it works.
- Videos are saved in Documents with the same `.completeFileProtection` as photos, and get a still-frame thumbnail with a ▶ and their length (like the Photos app).
- **Watch evidence:** tap any photo or video (on the alert screen or in Safety kit → Saved evidence) to view it full size. Videos play with `VideoPlayer`.
- The send button counts both now ("Send 1 photo and 1 video to Mom") and attaches the videos to the text.
- I kept my Week 7 design rule: the record button is a wide rectangle, not a round shutter, because in this app circles are held (SOS) and rectangles are tapped.

**Concepts used:** `AVCaptureSession`, `AVCaptureVideoDataOutput` / `AVCaptureAudioDataOutput`, `AVAssetWriter` and pixel buffer adaptors, `CIImage` compositing, Core Image filters (`exposureAdjust`, `noiseReduction`), `AVVideoComposition` with a Core Image handler, `AVAssetExportSession`, `AVAssetImageGenerator`, `Transferable` for picked videos, `VideoPlayer`, `nonisolated` and locks for background threads

**Issues/errors:**
- My project makes everything run on the main thread by default (`MainActor`), but camera frames arrive on a background thread about 30 times a second. I had to mark the recorder `nonisolated` and put the settings that both threads change (location, night boost) behind a lock.
- `AVMutableVideoComposition` is deprecated in iOS 26. The new replacement (`AVVideoComposition(applyingFiltersTo:)`) only exists in iOS 27, and my app supports iOS 26, so I used `AVVideoComposition.videoComposition(with:applyingCIFiltersWithHandler:)` instead.
- iPhone videos are often saved sideways with a "rotate me" flag. I made a test video like that to make sure the stamp still ends up on the bottom of the upright video, and it does.
- For the camera, I turned the frames upright first (`videoRotationAngle = 90`), so the stamp goes along the bottom instead of up the side.
- At first, closing the camera mid-recording could lose when the video started, because the screen was already gone when the file finished saving. Now the recorder remembers the start time itself.
- The new simulator shows a camera, so the Photo and Video buttons appear, but recording fails (error -12782) and the screen just showed a spinner forever. Now it says "The camera couldn't start" so you know to use something else.

**Plans:** test the live camera, microphone, night boost and texting a video on my iPhone, since the simulator can't record. Maybe add a Live Activity so the alert shows on the lock screen.

**Final project research:** I want to keep building this SOS safety app for my final project. Next I'm looking into a Live Activity so the alert shows on the lock screen, testing the camera and texting on my iPhone, and watching WWDC videos about AVFoundation for the video part.

**Time spent:** 9 hours

---

## week 09

**Part 1: Final project proposal (first draft)**

**Working title:** SOS (a personal safety app)

**The idea:** One big button you hold for 3 seconds when you feel unsafe. It gets you to the people who can help as fast as possible, and it keeps a record of what happened.

**Who it's for:** People walking home alone at night, people on a first date, anyone who has ever held their keys between their fingers. And the friend or parent on the other end who wants to know "are you ok, where are you?"

**What it does so far (Weeks 4–9):**
- Hold SOS for 3 seconds, then call 911 or call/text my emergency contact in one tap
- Safety kit: my name, photo, emergency contact, blood type, allergies, medications
- Evidence: photos and videos stamped with the time and GPS location on every frame (Weeks 7–8)
- **New this week:** Live alert. My contact can follow my location live on a map and tell me "I'm on my way" (Firebase)

**What I want to add for the final:**
1. **Lock screen Live Activity** so the alert (and "Mom is on the way") shows without opening the app
2. **Push notifications** so my contact gets the alert in the app, not only as a text with a code
3. **Check-in timer** ("walk me home"): if I don't tap "I'm safe" before the timer ends, SOS starts on its own
4. **Upload evidence to Firebase Storage** so it's safe even if someone takes my phone
5. **Test with real people** (friends on two phones) and fix what's confusing in a real emergency

**Other concept I'm considering:** Make the follower side its own small app (or an Apple Watch app) just for the person who gets the alert. That way a parent doesn't need the whole SOS app.

**Biggest risks / questions:**
- Background location: right now sharing stops if the app is closed. Live Activities and "Always" location permission might fix this, but Apple is strict about it.
- Privacy: location is only shared while the alert is open, and alerts can't be listed or searched, only opened with the code. Is a 6-letter code safe enough, or should only my saved contact be able to open it?
- Should texts use a link instead of a code? A link would need a website or Universal Links.

**Part 2: Homework (Firebase multi-user experience)**

**Project:** [`week 9/`](https://github.com/maggiesapplejuice/molab-2026-ima-maggiesapplejuice/blob/7afe0f9e90d8a772af4258d4ff43c17802cdde4d/week%209): `LiveAlert.swift` (new), `ContentView.swift`, `Evidence.swift`, `MyApp.swift`, [`firestore.rules`](https://github.com/maggiesapplejuice/molab-2026-ima-maggiesapplejuice/blob/7afe0f9e90d8a772af4258d4ff43c17802cdde4d/week%209/firestore.rules)

My multi-user twist: instead of my SOS alert being a text that just sits there, the person I text can **follow my alert live in the app**, and I can see that they're coming.

- **Live alert:** When SOS goes off, the app signs in anonymously and creates a Firestore document `alerts/{code}` with my name, message, status, and location. The code is 6 letters with no 0/O or 1/I/L, so you can't misread it if someone reads it out loud.
- **The code goes in every text.** The Call/Text buttons and the evidence "Send" message now end with "Follow my live location in the SOS app: Follow tab, code K7Q2XM".
- **Live location:** The alert screen keeps sending my location while it's open. To save battery and data, it only writes when I moved 15 m or 10 seconds passed.
- **New Follow tab:** My contact types the code and sees a map with my SOS pin, how accurate it is, "Location from 12 seconds ago", and a Directions button that opens Apple Maps.
- **They can answer:** "I'm on my way" or "I can't come". Opening the alert also marks it "saw your alert" automatically.
- **I see it right away:** The alert screen listens to the same document (`addSnapshotListener`) and shows "Mom is on the way · 30 sec ago" with a success buzz, so I know without reading.
- **Ending:** Swiping the alert away marks it "ended" and stops sending location. The follower's map turns gray and says ALERT ENDED.
- **Each responder only writes their own entry** (`responders.<their uid>`), so two people answering at once don't overwrite each other.
- **Security rules** ([`firestore.rules`](https://github.com/maggiesapplejuice/molab-2026-ima-maggiesapplejuice/blob/7afe0f9e90d8a772af4258d4ff43c17802cdde4d/week%209/firestore.rules)): you can only open an alert if you know the code (`get`, no `list`). Only the person who started it can move it or end it. Everyone else can only change their own answer.
- The location code moved up from the evidence section to the alert screen, so the evidence stamps and the live alert share one `LocationFetcher`.
- **Without Firebase the app still works.** If `GoogleService-Info.plist` is missing, the app skips Firebase instead of crashing, and the Live alert card says it's off. The plist is in `.gitignore` so my Firebase keys aren't in this public repo.

**Concepts used:** Firebase Auth (anonymous), Cloud Firestore (`setData`, `updateData` with dotted field paths, `FieldValue.serverTimestamp()`, `addSnapshotListener`), Firestore security rules (`diff().affectedKeys().hasOnly()`), Swift Package Manager, MapKit for SwiftUI (`Map`, `Annotation`, `MapCircle`, `UserAnnotation`), `MKMapItem.openInMaps`, `@Observable` models, `.task` / `.onChange` / `.onDisappear` lifecycle, `sensoryFeedback`

**Time spent:** 13 hours


---

## week 10

**Repo folder:** [week 10](https://github.com/maggiesapplejuice/molab-2026-ima-maggiesapplejuice/tree/main/week%2010)

**SOS: a personal safety app**

**The idea:** One big button you hold for 3 seconds when you feel unsafe. It gets you to the people who can help as fast as possible, lets them follow you live, and keeps a record of what happened.

**Who it's for:** People walking home alone at night, people on a first date, anyone who has ever held their keys between their fingers. And the friend or parent on the other end who wants to know "are you ok, where are you?"

**What already works (Weeks 4–9):**
- Hold SOS for 3 seconds, then call 911 or call/text my emergency contact in one tap
- Safety kit: name, photo, emergency contact, blood type, allergies, medications
- Evidence: photos and videos stamped with the time and GPS location on every frame
- Live alert (Firebase): my contact types a 6-letter code, follows my location on a map, and taps "I'm on my way". I see "Mom is on the way" on my screen.

**What I'm adding for the final:**

| | Feature | Why |
|---|---|---|
| Must | **Background location** | Right now sharing stops when the app is closed or the phone locks. In a real emergency the phone is in your pocket. |
| Must | **Check-in timer ("walk me home")** | Set 15 min for your walk. If you don't tap "I'm safe" in time, SOS starts by itself. Helps when you can't press anything. |
| Must | **Lock screen Live Activity** | Shows the alert status, the timer, and "Mom is on the way" without unlocking the phone. |
| Must | **Test with real people** | Friends on two phones, walking a real route, then fix what's confusing. |
| Should | **Upload evidence to Firebase Storage** | So photos/videos are safe even if someone takes or breaks my phone. |
| Stretch | **Push notifications to my contact** | So they get the alert in the app, not only as a text with a code. Needs Cloud Functions + APNs. |

**Not doing (cut on purpose):** a separate follower app or Apple Watch app. The Follow tab inside the same app is enough for the demo.

---

**Week-by-week plan**

**Week 10: Proposal + background location**
- Write this proposal, make the `week 10` folder, move my Week 9 code in
- Pair up for feedback on the proposal
- Turn on background location (`allowsBackgroundLocationUpdates`, "Always" permission, the blue location bar). Test: start an alert, lock the phone, walk around the block. Does the follower's map keep moving?

**Week 11: Check-in timer**
- "Walk me home" screen: pick a time, start, big "I'm safe" button
- Local notification 1 minute before it runs out ("Are you ok?")
- If time runs out: start the live alert and text my contact automatically
- Decide on privacy: keep the 6-letter code, or let only my saved contact open the alert

**Week 12: Live Activity**
- Add a widget extension with ActivityKit
- Lock screen + Dynamic Island show: timer left, alert on/off, who is coming
- The app updates the Live Activity itself while it runs in the background (no server push needed)

**Week 13: Evidence upload + user testing**
- Upload photos/videos to Firebase Storage under the alert, show them on the follower's screen
- Test with 2–3 friends on two phones on a real walk. Write down every moment they hesitate.
- Stretch: push notifications with Firebase Cloud Messaging

**Week 14: Polish + present**
- Fix what came up in testing
- Make sure the app still works with no internet or no Firebase (calls and texts must never depend on it)
- Record a demo video, make the slides, present

---

**Biggest risks / questions**
- **Background location:** Apple is strict about "Always" location. If it doesn't work well, the fallback is "While Using" + a Live Activity, which keeps the app alive in the background.
- **Privacy:** Is a 6-letter code enough, or should only my saved contact be able to open the alert?
- **Push notifications** need a paid Apple developer account and Firebase Cloud Functions (Blaze plan). That's why it's a stretch goal.
- **Code vs link in the text:** a tappable link is easier for a parent, but needs Universal Links and a website.

**Feedback from my pair**
- Partner: Siksaka
- What they liked:
- What was confusing:
- What I'm changing:

---

**Progress | Problems | Plans | Questions**

- **Progress:** Wrote the final proposal and week-by-week plan. Week 9 live alert works between two phones.
- **Problems:** Location sharing stops when the phone locks, which is exactly when it matters most.
- **Plans:** Background location this week, then the check-in timer in Week 11.
- **Questions:** Is "Always" location worth it, or is a Live Activity enough to keep sharing going? Can a free Apple developer account do Live Activities?

---

## week 11

**Pivot: from SOS to Chud (a subway leave-time app)**

I'm changing my final project. SOS (Weeks 4–10) stays in this repo as my homework, but my final is now **Chud**, an app that tells you the exact second to walk out the door to catch your train.

**Why I switched:** I take the subway every day. I leave too early and wait on the platform, or leave too late and watch the doors close. SOS is something I hope nobody needs, so it's hard to test with real people. Chud I can test on myself every morning, and so can my friends.

**How I'm tracking it**

- **New repo:** [maggiesapplejuice/chud](https://github.com/maggiesapplejuice/chud) (private; jht9629-nyu is added as a collaborator). It's a new repo instead of a homework folder because it has two parts, the SwiftUI app and a Python server, and it already had its own commit history.
- Each week I'll add a section here with progress, problems, plans, and questions, and link to the commits from that week.

**What Chud does**

1. **Reads your calendar** (Google Calendar or the iPhone calendar). Every event with an address becomes a trip.
2. **Finds the subway routes** between home and the event, including transfers (e.g. L at 1 Av → Union Sq → 4/5/6).
3. **Watches the MTA's live train times** every 10 seconds, picks the latest train that still gets you there on time, and counts back your walk to the station.
4. **Sends a Time Sensitive "Leave now" push** at that exact second. If the train gets earlier it says "Hurry", if it's cancelled it sends a new plan, and at the transfer it tells you which train to take.
5. **Lock Screen Live Activity:** about 20 minutes before, the Lock Screen and Dynamic Island show a countdown.
6. **Learns your walk:** after 5 trips, your real walking times replace the default guesses.

**Progress**

- Working app + server ([commits](https://github.com/maggiesapplejuice/chud/commits/main)): onboarding, home address search, Today screen with the countdown, map of places, Lock Screen countdown.
- Redesigned it as **Chud**: hand-drawn, graph-paper look with Permanent Marker and Patrick Hand fonts. Onboarding says "welcome to chudnation".
- "I'm leaving" is now hard to tap by accident, and you can undo it.
- The notification wording changes with the event (dinner vs. class vs. interview), using Claude with a keyword fallback if that's unavailable.
- Server runs on a free Google Cloud VM. 13 backend tests pass.
- Public homepage and privacy policy pages (needed for Google sign-in).

**Problems**

- **MTA live data is messy:** trains disappear from the feed, transfers can be tight, and underground there's no signal to get the update.
- **Google Calendar sign-in** needs Google to approve the app before people outside my test list can use it.
- The server has to be running for alerts to work. If the VM goes down, nobody gets told to leave.

**Plans**

| Week | Plan |
|---|---|
| 12 | Put it on my own phone and use it every day for a week. Write down every time it's wrong (too early, too late, wrong train). |
| 13 | Give it to 2–3 friends who take the subway. Fix the walk-time guesses and the onboarding where they get stuck. |
| 14 | Polish, record a demo of a real trip from push to platform, present. |

---

## week 12

**Progress**

- No new commits this week ([last commits Nov 12](https://github.com/maggiesapplejuice/chud/commits/main)). The plan was to use Chud for my own subway trips instead of adding features.

**Problems**

- Only I could test it. Installing it straight from Xcode works for my phone, but friends can't install it that way, so testing with other people had to wait.
- The Lock Screen Live Activity wasn't always updating correctly (fixed in week 13).

**Plans**

- Get Chud ready for the App Store so friends can install it without Xcode.

---

## week 13

**Repo:** [maggiesapplejuice/chud](https://github.com/maggiesapplejuice/chud) (private) · [commits](https://github.com/maggiesapplejuice/chud/commits/main)

**Progress**

**Chud is live on the App Store.** Builds 3–18 (Dec 1–2) got it through review:

- **App Store prep:** app icon, support and privacy contact, privacy manifest, privacy policy links, a neutral permission button (Apple doesn't allow "Allow" buttons that push you to accept).
- **Account deletion** that removes everything on the server, plus clear errors if it fails.
- **Calendar:** iPhone calendar now syncs in near real time, and events that are moved or deleted are cleaned up. Google sign-in is hidden until Google verifies the app.
- **Fixed changing your home address:** old routes are dropped when a place moves.
- **Final Chud look:** briefly renamed it "Five More Minutes", then went back to Chud with crayon fonts, a cobalt / orange-red palette, a new blueberry chud icon and logo animation. Subway line letters stay uppercase.
- **Onboarding:** shorter, more honest calendar step. Events without a location get a note. The pace step starts with "Maps says 7 minutes, how long does it really take you?"
- **"Go now" is red** so it stands out.
- **Server:** each user's work runs in isolation, and inputs have limits. 23 backend tests (engine, routing, calendar, worker).
- Lock Screen Live Activity fix.

**Problems**

- Google Calendar still needs Google's verification before people outside my test list can sign in, so for now it's iPhone calendar only.
- Alerts depend on my server (a free Google Cloud VM) staying up.
- Underground there's often no signal, so a late change to the train can't always reach the phone.

**Plans (week 14)**

- Now that anyone can download it, give Chud to 2–3 friends who take the subway and write down where they get stuck
- Fix what comes up in friend testing
- Record a demo of a real trip, from the "Leave now" push to the platform
- Final presentation

**Final presentation checklist**

- **App buildable:** iOS app in `ios/`, FastAPI server in `backend/`, setup steps in the repo README
- **Testable by another person:** anyone can download Chud from the App Store (jht9629-nyu is also a collaborator on the repo)
- **Sources:**
  - [MTA real-time GTFS feeds](https://api.mta.info/) for live train times
  - Apple docs: ActivityKit (Live Activities), EventKit (calendar), Time Sensitive notifications / APNs, MapKit
  - [Google Calendar API](https://developers.google.com/calendar)
  - [FastAPI](https://fastapi.tiangolo.com/), Google Cloud (free VM)
  - Claude (Anthropic) for event-aware notification wording, and AI coding help
  - [Hacking with Swift: 100 Days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)
  - Fonts: Permanent Marker, Patrick Hand (Google Fonts)
- **Lessons learned:**
  - Pick a project you can test on yourself every day. That's why I switched from SOS to Chud.
  - Live transit data is messy (trains vanish from the feed, no signal underground), so the app has to plan for missing data.
  - Getting through App Store review takes a lot besides features: privacy manifest, account deletion, permission wording, support pages.
- **Possible next steps:** Google verification so anyone can connect Google Calendar, learn each person's walk time from real trips, handle no-signal stations better, buses and LIRR / Metro-North, Apple Watch.

**Questions**

- Is it worth going through Google's verification before the final, or is iPhone calendar enough for the demo?
- When there's no signal underground, is it better to warn people before they go down, or to just trust the last plan?
- For a real app, should the server move off the free VM, and what would you use?

---

## week 14

**Repo:** [maggiesapplejuice/chud](https://github.com/maggiesapplejuice/chud) (private) · [commits](https://github.com/maggiesapplejuice/chud/commits/main) · [App Store](https://apps.apple.com/us/app/chud-five-more-minutes/id6841809224)

**Progress**

- **Chud 2.0 (build 19):** "ways to go" lets you tap any train, later train, other route or walking to take it instead, with "back to chud's pick" to undo. Chud notices when you walk out of Home and marks you as left (with Undo). You can pick your chud from 18 fruit mascots.
- **Build 20:** onboarding asks you to pick your chud right after sign-in.
- **Google Calendar:** set up getchud.vercel.app so Google can verify the domain, and Google sign-in now shows for a list of chosen test users while verification is pending.
- **Documentation is complete:** the [README](https://github.com/maggiesapplejuice/chud#readme) now covers how to try it, how it works, sources, lessons learned and possible next steps, and [PROMPTS.md](https://github.com/maggiesapplejuice/chud/blob/main/PROMPTS.md) maps each AI prompt to the code it produced.
- **Buildable:** the iOS app builds in Xcode, and all 24 backend tests pass.
- **Testable by another person:** download it from the App Store, or open `ios/LeaveNow.xcodeproj` and run the simulator with `-demo` (no server or sign-in needed).
- **Friend testing:** 2–3 friends who take the subway installed Chud from the App Store and used it for real trips. Their feedback, and what I changed:
  - **More ways to customize the character** instead of only the blueberry → Chud 2.0 has 18 fruit chuds to pick from (Settings → your chud), and build 20 asks you to pick yours right after sign-in.
  - **The app should know when you leave the house** instead of you tapping "I'm leaving" → Chud 2.0 notices when you walk out of Home (location "Always") and marks you as left, with an Undo. The button only shows up if you don't allow location.

**Problems**

- Google's verification still isn't finished, so most people use the iPhone calendar (which already includes Google accounts added on the phone).
- Alerts still depend on one free Google Cloud VM.
- No signal underground means late changes can't always reach the phone.

**Plans**

- Final presentation: demo video, live App Store app, how the leave-time engine works.
- After the class: finish Google verification, then anywhere-to-anywhere routing and buses (full list in the README's next steps).

**Questions**

- For the presentation, is a recorded demo enough, or should I show a live trip on the phone?
- Would it be better to move more of the planning onto the phone so it works without my server?

**Sources** (also in the [README](https://github.com/maggiesapplejuice/chud#sources))

- Data: [MTA real-time GTFS feeds](https://api.mta.info/), [MTA static subway GTFS](https://rrgtfsfeeds.s3.amazonaws.com/gtfs_subway.zip)
- Apple: [SwiftUI](https://developer.apple.com/documentation/swiftui), [ActivityKit](https://developer.apple.com/documentation/activitykit), [WidgetKit](https://developer.apple.com/documentation/widgetkit), [EventKit](https://developer.apple.com/documentation/eventkit), [Core Location](https://developer.apple.com/documentation/corelocation), [MapKit](https://developer.apple.com/documentation/mapkit), [User Notifications](https://developer.apple.com/documentation/usernotifications), [APNs](https://developer.apple.com/documentation/usernotifications/sending-notification-requests-to-apns), [Sign in with Apple](https://developer.apple.com/sign-in-with-apple/), [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/), [privacy manifest](https://developer.apple.com/documentation/bundleresources/privacy-manifest-files)
- Server: [FastAPI](https://fastapi.tiangolo.com/), [Uvicorn](https://www.uvicorn.org/), [SQLAlchemy](https://www.sqlalchemy.org/), [HTTPX](https://www.python-httpx.org/), [PyJWT](https://pyjwt.readthedocs.io/), [gtfs-realtime-bindings](https://github.com/MobilityData/gtfs-realtime-bindings), [icalendar](https://github.com/collective/icalendar), [recurring-ical-events](https://github.com/niccokunzmann/python-recurring-ical-events), [pytest](https://pytest.org/), [Google Cloud free tier](https://cloud.google.com/free), [sslip.io](https://sslip.io/), [Vercel](https://vercel.com/), [Google Calendar API](https://developers.google.com/calendar), [Claude API](https://docs.anthropic.com/)
- Fonts ([Google Fonts](https://fonts.google.com/), [SIL Open Font License](https://openfontlicense.org/)): [Permanent Marker](https://fonts.google.com/specimen/Permanent+Marker), [Patrick Hand](https://fonts.google.com/specimen/Patrick+Hand), [Gochi Hand](https://fonts.google.com/specimen/Gochi+Hand), [Mynerve](https://fonts.google.com/specimen/Mynerve)
- Learning and help: [Hacking with Swift: 100 Days of SwiftUI](https://www.hackingwithswift.com/100/swiftui), [molab-itp/content-2026-ima](https://github.com/molab-itp/content-2026-ima), [Claude](https://claude.ai/) and [Claude Code](https://claude.com/claude-code) as a coding assistant
- **AI prompts → code:** [PROMPTS.md](https://github.com/maggiesapplejuice/chud/blob/main/PROMPTS.md) lists every prompt I gave Claude, the commit it led to and the files it changed

**Lessons learned and next steps:** see the [README](https://github.com/maggiesapplejuice/chud#lessons-learned).
