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
