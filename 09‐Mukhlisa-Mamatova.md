# week 1
resource: https://www.hackingwithswift.com/100/swiftui

progress: covered days 1-7 of swiftUI, practiced the basics 

time spent: 13 hours

project: https://github.com/Mukhlisa09/molar-2026-ima-mm13942/tree/main/MyPlayground.playground/playground.xcworkspace

issues: the hardst part about it was the learning, as i was new to this programming language and it took me a while to learn the features and get used to them

# week 2
resource: https://www.hackingwithswift.com/100/swiftui , claudeAI, [https://www.w3schools.com](https://www.w3schools.com/cpp/)

progress: covered days  8-14 of swiftUI, practiced the basics, asked Claude to explain the code provided by Professor

time spent: 5 hours

project: https://github.com/Mukhlisa09/molar-2026-ima-mm13942/tree/main/weeek2%20copy.playground

issues: i ran into a problem where i could not upload my work on github which was solved after realizing tahat i was saving it as a repository

# week 3

resource: https://www.hackingwithswift.com/quick-start/swiftui

progress: watched video lessons about animation

time spent: 5 hours

project: https://github.com/Mukhlisa09/molar-2026-ima-mm13942/blob/main/week%203/week%203/week%203/ContentView.swift

issues: it was pretty confusing to figure out how to make the circles appear randomly and give them direction. I watched a YouTube video in Noah Does Coding channel where he was creating infinite circles which gave me inspiration and direction of what to do next. I tried recreating what he did but it was more challenging than I expected and I stuck to my initial idea of circles appearing from one point and going different ways

# week 4

resource: https://www.hackingwithswift.com/quick-start/swiftui

time spent: 6 hours

project: https://github.com/Mukhlisa09/molar-2026-ima-mm13942/tree/main/week%204

progress and issues: I created a study timer app that let's users choose sounds and set a timer for 25 minutes, which is why it's called pomodoro. some of the issues I ran into was that I couldn't transfer the sounds to the other screen, so when you exit sound view, the sounds just stop. another issue that I couldn't fix is that sounds overlap, and don't automatically stop when the next sound plays. 

# week 5

resource: https://www.hackingwithswift.com/quick-start/swiftui

time spent: 4 hours

project: https://github.com/Mukhlisa09/molar-2026-ima-mm13942/tree/main/week%205

progress and issues: this week I continued working with last week's project to expand it with the class examples. I added App storage so it remembers the sound picked last time. furthermore, I added motion detection on phone, so when you shake your phone the timer resets. some of the issues I ran into was figuring out all the class materials because I skipped the previous classing it took me some time to cover all the examples. 

# week 7

Progress: I started from my diary app code and rebuilt it into a photo editing app. The app now lets me pick a photo from my library with PhotosPicker, apply four Core Image filters (Sepia, Blur, Pixelate, Noir), and change the filter strength with a slider. I also added a caption feature that draws small text onto the bottom of the photo, and a share button that saves or shares the finished picture with the caption included.

Time spent: 3 hours 

Project: https://github.com/Mukhlisa09/molar-2026-ima-mm13942/blob/main/week%207/week%207/week%207/ContentView.swift
Photo Filters is a simple iPhone app built with SwiftUI. You pick a photo, choose a filter, adjust its strength, add a short caption, and share the result. It uses PhotosPicker (from PhotosUI) to access photos and Core Image (CIFilter, CIContext) to edit them. The app keeps three versions of the image: the original, the filtered one, and the final one with the caption, so each change can be updated without redoing everything.

Issues: I got the error “Cannot find type ‘UIImage’ in scope” because Xcode was set to run on a Mac. I fixed it by switching the run destination to an iPhone simulator. The Xcode preview can’t open the real photo library, so I had to test in the Simulator instead. Very long captions run off the edge of the photo. A future improvement would be to make the text wrap or shrink to fit.


# week 9

Resource: Class Firebase materials: the FireCards and MakeItSo tutorials and the official Cloud Firestore documentation, and Claude.

Progress: I built FireHabits, an iPhone habit tracker that saves its data in the cloud. I created my own Firebase project, connected it to my Xcode app with the Firebase package, and set up a Firestore database. The app has a Habit model, a HabitStore class with a snapshot listener that updates the screen live and handles adding, updating and deleting, and a single ContentView screen. I followed the class tutorials and added my own features: a weekly goal for each habit, a progress bar that turns green when the goal is reached, a +1 button, and a “Reset week” option. I tested it by checking that the data in the simulator matched the data in the Firebase console.

Time spent: 4 hours

Project: [project](https://github.com/Mukhlisa09/molar-2026-ima-mm13942/tree/main/week%209/FireHabitsApp)

Issues: The hardest part was the setup. The Firebase console menu was laid out differently than I expected, and Xcode showed errors about missing modules and a missing import Combine. I fixed them by relinking the package to my app, cleaning the build and adding the import. I also had to learn new ideas like the snapshot listener and @Published, but now I can explain how data flows from the screen to Firestore and back.


# Week 10 

**Footprints: Final Project Description**

**Overview**
Footprints is an app that lets users save their memories on a map as a visual diary. Instead of showing every photo automatically the way the iPhone Photos map does, Footprints lets the user choose which photos to attach, write their own story, and decorate each memory.

**How It Works**
Each memory is created at a chosen location and can include:
- Selected photos
- A title and a personal note
- A background color for the memory card
- Stickers
- A short voice clip
- A category tag (Home, Uni, Fun or Trips)

**Screens**
The app has three screens:
1. **Map (home):** A full-screen map where each memory appears as a round photo pin with a colored ring. Zoomed out, pins shrink into small dots. Zoomed in, they turn into photo thumbnails. A filter bar at the top shows one category at a time, and tapping a pin opens a preview card.
2. **Memory editor:** A single sheet, opened with the "+" button, where the user picks a place, adds photos, writes text, chooses a color, places stickers, records sound and sets a category.
3. **Memory detail:** A diary-style page with a photo carousel, the user's text, stickers placed on top, and a play button for the sound clip.

**Technology**
- **SwiftUI** for the interface
- **MapKit** for the map and place search
- **SwiftData** to store memories on the device
- **PhotosUI** to choose photos
- **CoreLocation** for the current location
- **AVFoundation** to record and play audio

**Week-by-Week Work Plan**
**Week 1: Foundations and map.** Set up the Xcode project and a Git repository, create the Memory data model, and show sample photo pins on the map. Goal: a map that launches without errors.

**Week 2: Core loop.** Build the editor sheet, choosing a place by current location, search or tapping the map, picking photos, and entering a title and note. Save to SwiftData. Goal: a real memory shows on the map and is still there after the app is closed and reopened.

**Week 3: Detail and customization.** Build the detail screen with a photo carousel, editing and deleting, the background color picker, category tags with the filter bar, and the date field. Goal: all essential features work.

**Week 4: Creative features.** Add stickers that can be added, dragged and resized, voice recording and playback, and the zoom behavior that switches between dots and photo thumbnails. Stretch goals (search, sharing a memory as an image) only if I am ahead of schedule. Goal: a memory with a sticker and a voice clip that survive a relaunch.

**Week 5: Polish and delivery.** Design the app icon and launch screen, add small animations and an empty-state message, test on a real iPhone, fix bugs, and prepare sample data, screenshots and a short demo. Goal: a demo that runs start to finish without a crash.

**Alternative Plan**
If I fall behind, I will cut features in this order: the zoom switch, the voice clip, sticker resizing, and the category filter. I will never cut the map, saving memories, the detail view or card colors, since those make up the core of the app.
<img width="800" height="512" alt="Screenshot 2026-11-13 at 07 08 25" src="https://github.com/user-attachments/assets/e7a16347-40a2-4f9f-8f43-a9ea7307a9e3" />

# Week 11

Progress
I started with a diary app called Little Moments that had an animated floating-circles background, title and text fields, and a Save button that stored entries in a JSON file. I then added the ability to pick photos from the phone's gallery using SwiftUI's PhotosPicker, so a page can hold both text and pictures, like the iPhone Notes app. To keep the app simple, I removed the JSON saving and the memory list, so it is now a single page. I also fixed a "cannot find UIImage in scope" error by switching to SwiftUI's built-in Image type, which works on iPhone, iPad and Mac. this will be used for the second page of my final project app

App description
Little Moments is a one-page journaling app with a soft cream background and slowly drifting pastel circles. You write a title and your thoughts in the text fields, then tap "Add Photos" to choose pictures from your gallery. The photos appear on the page with rounded corners, and the page scrolls as it grows.


# Week 12

Footprints is an iOS app, built in Xcode with SwiftUI, that works as a visual diary on a map. The user picks a place, then builds a memory card for it with photos, a title and note, a background color, draggable emoji stickers, a short voice recording, and a category tag (Home, Uni, Fun or Trips). Each memory appears on the map as a colored dot when zoomed out and as a round photo pin when zoomed in. A filter bar at the top shows one category at a time, and tapping a pin opens a diary-style detail page where the user can play the sound or delete the memory.

Progress so far: I have planned the project and built a working prototype. The planning includes a full feature list, a week-by-week schedule and screen mockups for the map, the memory editor and the memory detail page. The prototype is a single SwiftUI file that I installed and ran in Xcode. It includes the map with zoom-based pins, the category filter, place search and tap-to-pin, photo picking, text, card colors, draggable stickers, voice recording and playback, and viewing and deleting memories. Memories are not saved yet, so they disappear when the app closes. Next steps are saving memories on the device with SwiftData, letting the user edit memories, and improving the visual design.

# Week 13 

<head></head><h1 data-pm-slice="1 1 []" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>Footprints: Project Documentation</span></h1><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Mukhlisa · December 2026 · iPhone app built with SwiftUI (iOS 16 and later)</span></strong></p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>1. Overview</span></h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>Footprints is an iPhone app where every memory is a pinned page on a map. You choose a place, add photos, write a note, pick a page color, decorate the page with stickers and record a short voice clip. Later, your map becomes a scrapbook of where you have been, and a diary mode lets you flip through the same memories like the pages of a real book.</span></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>The idea: the iPhone Photos map shows everything automatically. Footprints shows only what matters to you, with your own words and decoration, so you remember how a place felt and not only that you were there.</span></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>The look is a leather diary lying on linen: wine and cream colors, lace trim, polaroid photos with tape, and silver details. The rule of the design kit is "no black anywhere, plum ink instead."</span></p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>2. What the app can do</span></h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Opening screen</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>A leather diary with stitching, an elastic band, a silver compass clasp and a hanging tag lies on a linen background.</span></p></li><li><p><span>Tap or swipe left and the cover swings open to the map.</span></p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Map</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>A calm, muted map so the photos stand out.</span></p></li><li><p><span>Zoomed out, each memory is a small dot. Zoomed in, it becomes a round photo pin with a lace ring.</span></p></li><li><p><span>Filter tabs: All, Home, Uni, Fun, Trips.</span></p></li><li><p><span>Tap a pin to see a preview card with the title, place, date and photo thumbnails, then tap Open.</span></p></li><li><p><span>A + button adds a new memory, and a book button opens the diary.</span></p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Adding and editing a memory</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>Choose the place by searching, tapping the map, or using the current location. The place name fills in automatically and can be changed.</span></p></li><li><p><span>Add up to 6 photos from the library, each with an optional caption.</span></p></li><li><p><span>Write a title and a note, and set the date.</span></p></li><li><p><span>Pick one of 6 page colors.</span></p></li><li><p><span>Decorate with about 20 stickers. Each sticker can be dragged, resized (pinch or corner handle), rotated, mirrored, brought to the front or deleted.</span></p></li><li><p><span>Record a voice clip of up to 60 seconds and play it back.</span></p></li><li><p><span>Choose a category (shelf).</span></p></li><li><p><span>Existing memories can be edited with the same screen.</span></p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Memory page</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>The finished card shows up to three stacked polaroids with washi tape and all the stickers.</span></p></li><li><p><span>Below it: category tag, place, date, title, note, a photo row with captions and a voice player.</span></p></li><li><p><span>Edit, or delete with a confirmation. Deleting also removes the photo and audio files from the phone.</span></p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Diary book</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>One memory per page, oldest first, with a leather cover and an end page.</span></p></li><li><p><span>Drag to turn a page around its left edge like real paper, with a soft shadow. Dragging the other way brings the previous page back. Releasing either finishes the turn or snaps the page back.</span></p></li><li><p><span>Tap a page to open that memory.</span></p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Saving</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>Everything is saved on the device. After closing and reopening the app, all memories, photos, stickers and sounds are still there.</span></p></li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>3. Design</span></h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Colors (design kit):</span></strong><span><span class="Apple-converted-space"> </span>Wine #5A1B2C, Mulberry #7A2A3B, Rose #C98A97, Blush #EBD3D0, Cream #F4EFE4, Parchment #E8DFCB, Lace #FBF8F2, Silver #BDB6A8, Plum ink #3A1A22.</span></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Type:</span></strong><span><span class="Apple-converted-space"> </span>Cormorant Garamond for notes, labels and buttons. Pinyon Script for titles only.</span></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Real image assets instead of drawn shapes:</span></strong><span><span class="Apple-converted-space"> </span>lace strip and lace circle, washi tape, paper grain, about 20 stickers, leather cover, linen background and the shell seal.</span></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Design decisions after the first mockups:</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>My first mockups felt too soft, so I made the interface stricter: small corner radius (3 pt), thin 1 pt plum borders, straight rectangular cards and aligned layouts.</span></p></li><li><p><span>I kept the lace, stickers, tape and the color scheme, because they give the app its personality.</span></p></li><li><p><span>I removed the decorative flowers that were scattered on the screens.</span></p></li><li><p><span>The polaroid frame is drawn in code as a white rectangle slightly larger than the photo. A PNG frame would have been hard to fit to photos of different sizes.</span></p></li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>4. How I built it</span></h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Planning.</span></strong><span><span class="Apple-converted-space"> </span>I started with a written plan: three screens (map, memory editor, memory detail), a list of must-have, should-have and stretch features, and a week-by-week schedule. The "Places" page was replaced by a simple category tag and a filter bar. Later I added a fourth screen, the diary book.</span></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Tools and frameworks</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>Xcode and Swift, with SwiftUI for the screens.</span></p></li><li><p><span>MapKit for the map and place search.</span></p></li><li><p><span>PhotosUI (PhotosPicker) to choose photos without a permission prompt.</span></p></li><li><p><span>AVFoundation to record and play voice clips.</span></p></li><li><p><span>CoreLocation for the current location.</span></p></li><li><p><span>Minimum version: iOS 16.</span></p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Project structure</span></strong></p>
File | What it does
-- | --
FootprintsApp.swift | App start, opening cover
DiaryCoverView.swift | Cover design, linen background, shared with the book
MapScreen.swift | Map screen, filter tabs, preview card
MapViews.swift | MapKit map wrapped for SwiftUI, photo pins, place picker map
EditorView.swift | Add and edit a memory
CardView.swift | Memory card, polaroids, resizable stickers
DetailView.swift | Finished memory page
BookView.swift | Diary book and page turning
Model.swift | Data model and saving
Services.swift | Audio recording, audio player, location
Theme.swift | Colors, fonts, lace, buttons, page-turn effect

<p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Improvements after feedback and design iteration</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>Made the interface stricter by reducing corner radii to 3 pt and using thin 1 pt plum borders.</span></p></li><li><p><span>Removed decorative flowers that made the screens feel too soft.</span></p></li><li><p><span>Kept lace, stickers, washi tape and the color palette to maintain the app's visual identity.</span></p></li><li><p><span>Changed the polaroid frame to a rectangle drawn in code so it could adapt to photos of different sizes.</span></p></li><li><p><span>Added photo captions to make individual memories more personal.</span></p></li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>6. How I used AI</span></h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>I used Claude, an AI assistant made by Anthropic, as a coding partner during this project. I want to be clear about what it did and what I did.</span></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>What I did</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>Came up with the concept, the three-screen scope and the feature list.</span></p></li><li><p><span>Designed the visual identity: design kit, mockups for the cover, map, editor and memory page, the color palette, fonts and textures.</span></p></li><li><p><span>Made the product decisions: a stricter interface, removing the decorative flowers, keeping the lace, drawing polaroid frames in code, adding a caption field, supporting iOS 16, and the exact behavior of the page flip.</span></p></li><li><p><span>Prepared the images (lace, stickers, tape, leather, linen) and set up the Xcode project, fonts and assets.</span></p></li><li><p><span>Ran the app, fixed project problems, tested it with people and decided what to change.</span></p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>What Claude did</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>Helped plan the scope and the schedule.</span></p></li><li><p><span>Generated most of the SwiftUI code from my design and requirements, including the hardest parts: the page-flipping diary, the sticker gestures (drag, pinch, rotate, corner handle), the MapKit map with zoom-based pins, and saving to files.</span></p></li><li><p><span>Suggested technical solutions, such as storing sticker positions as fractions and saving photos as files instead of inside the database.</span></p></li><li><p><span>Helped me solve build errors (a missing bridging header and a wrong Info.plist path) and adapted a cover design to work on iOS 16.</span></p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>How I worked with it.</span></strong><span><span class="Apple-converted-space"> </span>I used Claude throughout the development process as a coding partner. Rather than accepting the generated code without checking it, I tested the app in Xcode, examined how the features behaved and returned with specific problems when something did not work as intended. I provided screenshots, described the expected behavior and asked for targeted corrections. I also requested explanations of technical issues so I could understand how different parts of the app worked. I made the final decisions about the design, functionality and user experience, while using Claude to help translate those decisions into working SwiftUI code.</span></p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>7. References and sources</span></h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Apple Developer</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>SwiftUI documentation:<span class="Apple-converted-space"> </span></span><a href="https://developer.apple.com/documentation/swiftui" data-rich-text-autolink=""><span>https://developer.apple.com/documentation/swiftui</span></a></p></li><li><p><span>SwiftUI tutorials:<span class="Apple-converted-space"> </span></span><a href="https://developer.apple.com/tutorials/swiftui" data-rich-text-autolink=""><span>https://developer.apple.com/tutorials/swiftui</span></a></p></li><li><p><span>MapKit:<span class="Apple-converted-space"> </span></span><a href="https://developer.apple.com/documentation/mapkit" data-rich-text-autolink=""><span>https://developer.apple.com/documentation/mapkit</span></a></p></li><li><p><span>PhotosPicker:<span class="Apple-converted-space"> </span></span><a href="https://developer.apple.com/documentation/photosui/photospicker" data-rich-text-autolink=""><span>https://developer.apple.com/documentation/photosui/photospicker</span></a></p></li><li><p><span>AVFoundation (recording and playback):<span class="Apple-converted-space"> </span></span><a href="https://developer.apple.com/documentation/avfoundation" data-rich-text-autolink=""><span>https://developer.apple.com/documentation/avfoundation</span></a></p></li><li><p><span>Human Interface Guidelines:<span class="Apple-converted-space"> </span></span><a href="https://developer.apple.com/design/human-interface-guidelines/" data-rich-text-autolink=""><span>https://developer.apple.com/design/human-interface-guidelines/</span></a></p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Hacking with Swift</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>Home:<span class="Apple-converted-space"> </span></span><a href="https://www.hackingwithswift.com/" data-rich-text-autolink=""><span>https://www.hackingwithswift.com</span></a></p></li><li><p><span>SwiftUI by Example:<span class="Apple-converted-space"> </span></span><a href="https://www.hackingwithswift.com/quick-start/swiftui" data-rich-text-autolink=""><span>https://www.hackingwithswift.com/quick-start/swiftui</span></a></p></li><li><p><span>100 Days of SwiftUI:<span class="Apple-converted-space"> </span></span><a href="https://www.hackingwithswift.com/100/swiftui" data-rich-text-autolink=""><span>https://www.hackingwithswift.com/100/swiftui</span></a></p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Pinterest</span></strong></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>No Pinterest board URL is included in this documentation.</span></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>YouTube</span></strong></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>No specific YouTube tutorials are cited in this documentation.</span></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Fonts</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>Cormorant Garamond:<span class="Apple-converted-space"> </span></span><a href="https://fonts.google.com/specimen/Cormorant+Garamond" data-rich-text-autolink=""><span>https://fonts.google.com/specimen/Cormorant+Garamond</span></a></p></li><li><p><span>Pinyon Script:<span class="Apple-converted-space"> </span></span><a href="https://fonts.google.com/specimen/Pinyon+Script" data-rich-text-autolink=""><span>https://fonts.google.com/specimen/Pinyon+Script</span></a></p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong><span>Other</span></strong></p><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>Course materials and example repositories from class, including SwiftUI examples and project exercises.</span></p></li><li><p><span>Claude (Anthropic), used as described in section 6.</span></p></li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>8. Challenges</span></h2><ol data-spread="true" start="1" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><strong><span>Supporting iOS 16.</span></strong><span><span class="Apple-converted-space"> </span>The database I planned to use (SwiftData) and SwiftUI's newer map need iOS 17. I switched to saving a JSON file and wrapped the older UIKit map for SwiftUI.</span></p></li><li><p><strong><span>The page flip.</span></strong><span><span class="Apple-converted-space"> </span>Making the page turn look like paper, hide at the right moment, and work in both directions needed careful planning of the angles, the shadow and what shows underneath.</span></p></li><li><p><strong><span>Stickers inside a scrolling screen.</span></strong><span><span class="Apple-converted-space"> </span>A drag on a sticker can be taken over by the scroll view. I solved it by pausing scrolling while a sticker is selected, with a Done button to continue, and by adding a corner handle for one-finger resizing.</span></p></li><li><p><strong><span>Saving media correctly.</span></strong><span><span class="Apple-converted-space"> </span>A first version kept voice clips in a temporary folder where iOS can delete them. Clips are now copied to the Documents folder, photos are shrunk to about 1200 px, and deleting a memory also deletes its files.</span></p></li><li><p><strong><span>Turning mockups into real code.</span></strong><span><span class="Apple-converted-space"> </span>The mockups were soft and illustrated. Matching them with real images needed tiling the lace, fallbacks when an image is missing, and a decision about what to draw in code (the polaroid) and what to use as a picture.</span></p></li><li><p><strong><span>Project errors in Xcode.</span></strong><span><span class="Apple-converted-space"> </span>The project showed build errors about a missing bridging header and Info.plist path, left over from a copied project. I fixed them in the build settings.</span></p></li><li><p><strong><span>Making the interface stricter without making it plain.</span></strong><span><span class="Apple-converted-space"> </span>I kept the lace, tape and stickers while using sharper corners, thin lines and aligned layouts.</span></p></li></ol><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>9. Future improvements</span></h2><ul data-spread="false" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><span>Share a memory as an image.</span></p></li><li><p><span>Search through memories.</span></p></li><li><p><span>Further polish the app icon and launch screen.</span></p></li><li><p><span>Add sample memories or a short first-time guide so new users see a full map right away.</span></p></li><li><p><span>Add undo and redo for stickers, and reordering photos.</span></p></li><li><p><span>Auto-fill the place from a photo's location data.</span></p></li><li><p><span>Add iCloud sync so memories survive a new phone.</span></p></li><li><p><span>Export the whole diary as a PDF.</span></p></li><li><p><span>Add sound and haptic feedback when a page turns.</span></p></li><li><p><span>Implement dark mode, VoiceOver support and an iPad layout.</span></p></li><li><p><span>Create a fully custom illustrated map style that matches the design kit.</span></p></li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>10. Reflection</span></h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>This project was one of the most challenging projects I have worked on because I had to turn an idea that I had in my head into a functioning application. At the beginning, I had a very specific visual direction and many features I wanted to include, but I quickly realized that making something look good in a mockup and making it work in a real application are two very different things.</span></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>One of the biggest things I learned was the importance of prioritizing. I initially wanted to include many different screens and features, but I had to reconsider the scope and focus on the elements that would make the application useful. For example, I replaced the separate Places page with category tags and filters, which simplified the navigation without removing the functionality I wanted.</span></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>I also learned much more about SwiftUI, app structure, data storage, gestures and working with different iOS frameworks. Since I was still relatively new to Swift, understanding the code generated with AI was sometimes difficult. I learned that simply getting code that compiles is not enough. I had to run the application, identify problems, understand why certain interactions were not working and repeatedly make adjustments.</span></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>My favorite part of the project was developing the diary book and its page-turning interaction. It was particularly rewarding to see the application become something that felt like a physical object rather than just another digital diary. I also enjoyed developing the visual identity and bringing together the textures, photographs, stickers and typography to create a consistent experience.</span></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><span>Overall, this project taught me that building an application requires much more than programming. It involves planning, visual design, problem-solving, testing and making decisions about the user's experience. If I were to develop Footprints further, I would focus on testing with more people earlier in the process and improving accessibility and usability. I would also like to implement features such as iCloud synchronization and exporting memories as a PDF.</span></p>Footprints: Project Documentation

Mukhlisa · December 2026 · iPhone app built with SwiftUI (iOS 16 and later)

1. Overview

Footprints is an iPhone app where every memory is a pinned page on a map. You choose a place, add photos, write a note, pick a page color, decorate the page with stickers and record a short voice clip. Later, your map becomes a scrapbook of where you have been, and a diary mode lets you flip through the same memories like the pages of a real book.

The idea: the iPhone Photos map shows everything automatically. Footprints shows only what matters to you, with your own words and decoration, so you remember how a place felt and not only that you were there.

The look is a leather diary lying on linen: wine and cream colors, lace trim, polaroid photos with tape, and silver details. The rule of the design kit is "no black anywhere, plum ink instead."

2. What the app can do

Opening screen

A leather diary with stitching, an elastic band, a silver compass clasp and a hanging tag lies on a linen background.

Tap or swipe left and the cover swings open to the map.

Map

A calm, muted map so the photos stand out.

Zoomed out, each memory is a small dot. Zoomed in, it becomes a round photo pin with a lace ring.

Filter tabs: All, Home, Uni, Fun, Trips.

Tap a pin to see a preview card with the title, place, date and photo thumbnails, then tap Open.

A + button adds a new memory, and a book button opens the diary.

Adding and editing a memory

Choose the place by searching, tapping the map, or using the current location. The place name fills in automatically and can be changed.

Add up to 6 photos from the library, each with an optional caption.

Write a title and a note, and set the date.

Pick one of 6 page colors.

Decorate with about 20 stickers. Each sticker can be dragged, resized (pinch or corner handle), rotated, mirrored, brought to the front or deleted.

Record a voice clip of up to 60 seconds and play it back.

Choose a category (shelf).

Existing memories can be edited with the same screen.

Memory page

The finished card shows up to three stacked polaroids with washi tape and all the stickers.

Below it: category tag, place, date, title, note, a photo row with captions and a voice player.

Edit, or delete with a confirmation. Deleting also removes the photo and audio files from the phone.

Diary book

One memory per page, oldest first, with a leather cover and an end page.

Drag to turn a page around its left edge like real paper, with a soft shadow. Dragging the other way brings the previous page back. Releasing either finishes the turn or snaps the page back.

Tap a page to open that memory.

Saving

Everything is saved on the device. After closing and reopening the app, all memories, photos, stickers and sounds are still there.

3. Design

Colors (design kit): Wine #5A1B2C, Mulberry #7A2A3B, Rose #C98A97, Blush #EBD3D0, Cream #F4EFE4, Parchment #E8DFCB, Lace #FBF8F2, Silver #BDB6A8, Plum ink #3A1A22.

Type: Cormorant Garamond for notes, labels and buttons. Pinyon Script for titles only.

Real image assets instead of drawn shapes: lace strip and lace circle, washi tape, paper grain, about 20 stickers, leather cover, linen background and the shell seal.

Design decisions after the first mockups:

My first mockups felt too soft, so I made the interface stricter: small corner radius (3 pt), thin 1 pt plum borders, straight rectangular cards and aligned layouts.

I kept the lace, stickers, tape and the color scheme, because they give the app its personality.

I removed the decorative flowers that were scattered on the screens.

The polaroid frame is drawn in code as a white rectangle slightly larger than the photo. A PNG frame would have been hard to fit to photos of different sizes.

4. How I built it

Planning. I started with a written plan: three screens (map, memory editor, memory detail), a list of must-have, should-have and stretch features, and a week-by-week schedule. The "Places" page was replaced by a simple category tag and a filter bar. Later I added a fourth screen, the diary book.

Tools and frameworks

Xcode and Swift, with SwiftUI for the screens.

MapKit for the map and place search.

PhotosUI (PhotosPicker) to choose photos without a permission prompt.

AVFoundation to record and play voice clips.

CoreLocation for the current location.

Minimum version: iOS 16.

Project structure

File

What it does

FootprintsApp.swift

App start, opening cover

DiaryCoverView.swift

Cover design, linen background, shared with the book

MapScreen.swift

Map screen, filter tabs, preview card

MapViews.swift

MapKit map wrapped for SwiftUI, photo pins, place picker map

EditorView.swift

Add and edit a memory

CardView.swift

Memory card, polaroids, resizable stickers

DetailView.swift

Finished memory page

BookView.swift

Diary book and page turning

Model.swift

Data model and saving

Services.swift

Audio recording, audio player, location

Theme.swift

Colors, fonts, lace, buttons, page-turn effect

Saving data. Memories are saved as one JSON file in the app's Documents folder. Each photo is shrunk to about 1200 px and saved as a .jpg, and each voice clip is copied into Documents. The JSON keeps only file names, so it stays small and fast. Sticker positions are stored as fractions of the card, so they look the same on every screen size.

Page turning. Each page is rotated around its left edge with rotation3DEffect from 0 to -180 degrees. The next page waits underneath. A drag gesture controls how far the top page turns. When the page passes -90 degrees it is hidden. When the finger lifts, the turn either finishes or snaps back. One value (how far the finger has pulled) and one index (which page is on top) decide the angle of every page, which makes turning in both directions work with the same code.

Stickers. Each sticker has its own drag, pinch and rotate gestures. A round handle on the corner of the selected sticker resizes and rotates it with one finger, because pinching a small sticker is difficult.

Why a UIKit map. SwiftUI's newer Map view needs iOS 17 and I wanted iOS 16. I wrapped Apple's MKMapView so I could still detect zoom level and draw my own pins.

5. User testing

I tested the app on an iPhone with three people: Nigina, Amina and Darmen. Each test took about 10 minutes. I gave no instructions beyond the task and watched where they hesitated.

Tasks: open the diary, add a memory with a place, photos and stickers, play the sound, and flip through the diary book.

Questions I asked after each test

What did you expect when you saw the cover? Was it clear how to open the app?

Could you add a memory without help? Where did you hesitate?

How did the stickers and the page flip feel to use?

What would you change or add?

Results

Participant

What they did and where they hesitated

What they said

What I changed

Nigina

Tested the main app tasks, including opening the diary and exploring its memory features. Specific points of hesitation were not recorded in the documentation.

Individual comments were not recorded.

No specific change can be attributed to her feedback.

Amina

Tested the main app tasks. Specific points of hesitation were not recorded in the documentation.

Individual comments were not recorded.

No specific change can be attributed to her feedback.

Darmen

Tested the main app tasks. Specific points of hesitation were not recorded in the documentation.

Individual comments were not recorded.

No specific change can be attributed to his feedback.

Improvements after feedback and design iteration

Made the interface stricter by reducing corner radii to 3 pt and using thin 1 pt plum borders.

Removed decorative flowers that made the screens feel too soft.

Kept lace, stickers, washi tape and the color palette to maintain the app's visual identity.

Changed the polaroid frame to a rectangle drawn in code so it could adapt to photos of different sizes.

Added photo captions to make individual memories more personal.

6. How I used AI

I used Claude, an AI assistant made by Anthropic, as a coding partner during this project. I want to be clear about what it did and what I did.

What I did

Came up with the concept, the three-screen scope and the feature list.

Designed the visual identity: design kit, mockups for the cover, map, editor and memory page, the color palette, fonts and textures.

Made the product decisions: a stricter interface, removing the decorative flowers, keeping the lace, drawing polaroid frames in code, adding a caption field, supporting iOS 16, and the exact behavior of the page flip.

Prepared the images (lace, stickers, tape, leather, linen) and set up the Xcode project, fonts and assets.

Ran the app, fixed project problems, tested it with people and decided what to change.

What Claude did

Helped plan the scope and the schedule.

Generated most of the SwiftUI code from my design and requirements, including the hardest parts: the page-flipping diary, the sticker gestures (drag, pinch, rotate, corner handle), the MapKit map with zoom-based pins, and saving to files.

Suggested technical solutions, such as storing sticker positions as fractions and saving photos as files instead of inside the database.

Helped me solve build errors (a missing bridging header and a wrong Info.plist path) and adapted a cover design to work on iOS 16.

How I worked with it. I used Claude throughout the development process as a coding partner. Rather than accepting the generated code without checking it, I tested the app in Xcode, examined how the features behaved and returned with specific problems when something did not work as intended. I provided screenshots, described the expected behavior and asked for targeted corrections. I also requested explanations of technical issues so I could understand how different parts of the app worked. I made the final decisions about the design, functionality and user experience, while using Claude to help translate those decisions into working SwiftUI code.

7. References and sources

Apple Developer

SwiftUI documentation: https://developer.apple.com/documentation/swiftui

SwiftUI tutorials: https://developer.apple.com/tutorials/swiftui

MapKit: https://developer.apple.com/documentation/mapkit

PhotosPicker: https://developer.apple.com/documentation/photosui/photospicker

AVFoundation (recording and playback): https://developer.apple.com/documentation/avfoundation

Human Interface Guidelines: https://developer.apple.com/design/human-interface-guidelines/

Hacking with Swift

Home: https://www.hackingwithswift.com/

SwiftUI by Example: https://www.hackingwithswift.com/quick-start/swiftui

100 Days of SwiftUI: https://www.hackingwithswift.com/100/swiftui

Pinterest

No Pinterest board URL is included in this documentation.

YouTube

No specific YouTube tutorials are cited in this documentation.

Fonts

Cormorant Garamond: https://fonts.google.com/specimen/Cormorant+Garamond

Pinyon Script: https://fonts.google.com/specimen/Pinyon+Script

Other

Course materials and example repositories from class, including SwiftUI examples and project exercises.

Claude (Anthropic), used as described in section 6.

8. Challenges

Supporting iOS 16. The database I planned to use (SwiftData) and SwiftUI's newer map need iOS 17. I switched to saving a JSON file and wrapped the older UIKit map for SwiftUI.

The page flip. Making the page turn look like paper, hide at the right moment, and work in both directions needed careful planning of the angles, the shadow and what shows underneath.

Stickers inside a scrolling screen. A drag on a sticker can be taken over by the scroll view. I solved it by pausing scrolling while a sticker is selected, with a Done button to continue, and by adding a corner handle for one-finger resizing.

Saving media correctly. A first version kept voice clips in a temporary folder where iOS can delete them. Clips are now copied to the Documents folder, photos are shrunk to about 1200 px, and deleting a memory also deletes its files.

Turning mockups into real code. The mockups were soft and illustrated. Matching them with real images needed tiling the lace, fallbacks when an image is missing, and a decision about what to draw in code (the polaroid) and what to use as a picture.

Project errors in Xcode. The project showed build errors about a missing bridging header and Info.plist path, left over from a copied project. I fixed them in the build settings.

Making the interface stricter without making it plain. I kept the lace, tape and stickers while using sharper corners, thin lines and aligned layouts.

9. Future improvements

Share a memory as an image.

Search through memories.

Further polish the app icon and launch screen.

Add sample memories or a short first-time guide so new users see a full map right away.

Add undo and redo for stickers, and reordering photos.

Auto-fill the place from a photo's location data.

Add iCloud sync so memories survive a new phone.

Export the whole diary as a PDF.

Add sound and haptic feedback when a page turns.

Implement dark mode, VoiceOver support and an iPad layout.

Create a fully custom illustrated map style that matches the design kit.

10. Reflection

This project was one of the most challenging projects I have worked on because I had to turn an idea that I had in my head into a functioning application. At the beginning, I had a very specific visual direction and many features I wanted to include, but I quickly realized that making something look good in a mockup and making it work in a real application are two very different things.

One of the biggest things I learned was the importance of prioritizing. I initially wanted to include many different screens and features, but I had to reconsider the scope and focus on the elements that would make the application useful. For example, I replaced the separate Places page with category tags and filters, which simplified the navigation without removing the functionality I wanted.

I also learned much more about SwiftUI, app structure, data storage, gestures and working with different iOS frameworks. Since I was still relatively new to Swift, understanding the code generated with AI was sometimes difficult. I learned that simply getting code that compiles is not enough. I had to run the application, identify problems, understand why certain interactions were not working and repeatedly make adjustments.

My favorite part of the project was developing the diary book and its page-turning interaction. It was particularly rewarding to see the application become something that felt like a physical object rather than just another digital diary. I also enjoyed developing the visual identity and bringing together the textures, photographs, stickers and typography to create a consistent experience.

Overall, this project taught me that building an application requires much more than programming. It involves planning, visual design, problem-solving, testing and making decisions about the user's experience. If I were to develop Footprints further, I would focus on testing with more people earlier in the process and improving accessibility and usability. I would also like to implement features such as iCloud synchronization and exporting memories as a PDF.