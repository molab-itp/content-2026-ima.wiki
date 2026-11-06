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