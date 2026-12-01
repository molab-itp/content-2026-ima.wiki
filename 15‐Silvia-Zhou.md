## Final Project Update — Week 12

Progress

This week I finished the last tab and started real accounts. All four tabs (Home, Health, Schedule, Pet) now work in SwiftUI, still using my puppy Lizzy as the demo pet.

Pet tab:
Lizzy's profile
a notes list with filters by category
care information: feeding, favorite treats with a daily limit and a "Give" button that logs the treat, foods to never feed, daily routine, comfort and behavior, and an emergency contact
the people who help care for her
Care summary for sitters: I can pick the sitter and the dates and get a one-page summary of vet info, vaccines, feeding, routine and medication. It can be shared as text or exported as a PDF. It only uses data saved in the app; anything missing says "Not added yet — ask Silvia".
Accounts: I decided on Supabase, a hosted database with sign-in.
I built the sign-in screen: Sign in with Apple, or a 6-digit email code with no passwords.
After signing in, you create your pet's "home" or join one with a 6-character invite code.
The Account screen has Sign Out and Delete Account. The App Store requires in-app account deletion for apps that create accounts.
Database: I wrote the schema with access rules. Owners can change everything; caregivers can see everything but only add daily care (notes, logs, routine check-offs).
Documentation: I wrote up the full project, and I keep a changelog after every work session (now at v0.15).

I'm on track with screens, and I've started the sharing feature early. Saving data is still behind.

Problems

I changed my plan for saving data. SwiftData can't share data between two people's iCloud accounts, so it can't handle caregiver sharing on its own. That's why I switched to Supabase. The sign-in code is finished and builds, but I still need to set up the Supabase project (bundle ID, the Sign in with Apple capability, the package and keys) before it actually works.

Even after setup, only the pet and its people will come from the server at first. Appointments, records, notes and logs still reset when the app closes.

Reminders still don't send notifications. I also haven't clicked carefully through the Pet tab in the simulator yet.

Lizzy's rabies vaccine was due Nov 18, and I need to confirm whether and when it was given. Her real food, routine and DHPP dates are still missing too.

Plans

Finish the Supabase setup and test sign-in on my iPhone.
Save appointments, health records, notes, logs, the routine and care info on the server, so Tim and I see the same Lizzy on two phones.
Test all four tabs and fix layout bugs.
Add Lizzy's real routine, food and vaccine dates.
If there's time: appointment reminders as real notifications, and photos on notes.

Questions

For the final demo, is it okay to show sharing with two test accounts, or does it need to work on two real phones?
Should I also keep a local copy of the data (SwiftData as an offline cache), or is saving to the server enough for this project?
Should the "Explore the Demo" mode with sample data stay in the app for the presentation, or should I show only the real signed-in flow?

This week I finished the Pet tab and the care summary, so all four tabs now work, and I started real accounts with Supabase so caregivers can share one pet. Next I'll set up the server and save all the data there, which is now my main task.


## Silvia Week 11 Final Project Update

Progress
This week I started turning the prototype into a working SwiftUI app. The app now has the four-tab structure (Home, Health, Schedule, Pet) and three of the tabs work in the simulator, using my puppy Lizzy as the demo pet.

Design system: I updated it to v3 to follow Apple’s design guidelines.
Lavender is the only button and selection color.
Body text is SF Pro, and Lilita One is used only for headings.
The tab bar is Apple’s standard tab bar, with all four tabs labeled.
Every color has light, dark and high-contrast versions.
Home: greeting, quick log (meals, walks, potty and more, with Undo), today’s checklist, the next appointment, and a “Write a note” bar.
Schedule: upcoming, calendar and past views, appointment details, and add/edit with a warning before unsaved changes are discarded. “Ask the vet” notes attach to the next vet visit as questions.
Health: an overview, a timeline grouped by year, record categories, record details, and an Add Health Record form. Records without a known date show as “Date to confirm” instead of a guessed date.
Code structure: I kept the data separate from the screens, so I can add SwiftData later without redoing the UI.

I’m ahead on screens (Health and Schedule were planned for Week 12) but behind on saving data.

Problems

Nothing is saved yet. All data lives in memory and resets when the app closes, so SwiftData is now my biggest technical task.
Appointment reminders are saved, but they don’t send notifications yet.
Some of Lizzy’s real information is still missing: her food and daily routine, and the exact dates of her three DHPP shots.
I still need to click through Health and Schedule carefully in the simulator to catch layout bugs.

Plans

Build the Pet tab: profile, care info, the notes list, and caregivers.
Add SwiftData so pets, records, appointments, notes and logs are saved between launches.
Test all four tabs in the simulator and fix bugs.
Fill in Lizzy’s real routine and confirm her vaccine dates from her vaccine card.

Questions

How should I organize health records in SwiftData? Should it be one model with a type field (what I have now), or a separate model for each type, like vaccine or medication?
For the final, do reminders need to send real notifications, or is saving them enough?
Can caregiver sharing be shown as a concept, or does it need real syncing with Firebase?

This week I built the app’s four-tab structure and got the Home, Schedule and Health tabs working in SwiftUI, following my updated Apple-aligned design system. Next I’ll build the Pet tab and add SwiftData so the data is saved, which is now the main challenge.

### Project Links
[Silvia Final Repository](https://github.com/SilviaZzz1/molab-2026-ima-FinalProject-Silvia/blob/main/README.md)


## Silvia Week 10 Final Project Proposal

### Project Description

For my final project, I am developing **PawHome**, an iOS pet-care app that helps pet owners organize their pet's health records, daily activities, appointments, and caregiving information in one place.

The idea came from my experience as a new dog owner and the challenges of keeping track of different types of pet-related information.

The app will have four main sections: **Home, Health, Schedule, and Pet**. I also want to explore how multiple caregivers can share information and stay updated on a pet's daily care.

I plan to build the app using SwiftUI and SwiftData, focusing on creating a functional prototype with essential features before exploring more advanced functions such as Firebase synchronization, document importing, and AI-assisted notes.

### Week-by-Week Work Plan

**Week 10 — Planning & Setup**
- Finalize the project proposal and design system.
- Review the interactive prototype.
- Set up and organize the Xcode project.
- Collect peer feedback.

**Week 11 — Core Development**
- Implement SwiftData models.
- Build the main navigation and pet profile.
- Develop the Home dashboard.

**Week 12 — Health & Schedule**
- Implement health records and vaccination tracking.
- Build appointment scheduling.
- Connect features to persistent data.

**Week 13 — Daily Care & Integration**
- Implement daily activity logging and notes.
- Connect and test the main features.
- Explore additional features if time allows.

**Week 14 — Final Testing & Presentation**
- Refine the UI and fix bugs.
- Test the complete user experience.
- Prepare the final demo and documentation.

### Progress
I have completed a clickable prototype with 64 screens, developed the visual design system, and set up the initial Xcode project with reusable SwiftUI components.

### Problems
My main challenge is translating the large design prototype into a functional app within the remaining time and deciding which features to prioritize.

### Plans
I will focus on implementing the core features first, starting with SwiftData, navigation, pet profiles, and the Home dashboard.

### Questions
- How should I prioritize features for the final prototype?
- What is the best way to organize different types of pet health records in SwiftData?
- Should I focus on completing the core app before exploring Firebase synchronization?

**Feedback:** my friend.

**Changes based on feedback:** To be added.

### Project Links
[Silvia Final Repository](https://github.com/SilviaZzz1/molab-2026-ima-FinalProject-Silvia/blob/main/README.md)


## Silvia Week09 HW Documentation

This week, I chose Option 1 and worked with the MakeItSo tutorial from the class repository.

I first downloaded and opened the MakeItSo Xcode project. The Firebase SDK was already included in the class project, so I used the existing SDK version instead of installing a new one.

Then I created my own Firebase project called week09 using my personal Google account. I registered the MakeItSo app in Firebase using my Xcode Bundle Identifier, After registering the app, I downloaded a new GoogleService-Info.plist file from Firebase.

The original MakeItSo project already contained a Firebase configuration file, so I removed the old GoogleService-Info.plist and replaced it with the new one connected to my own Firebase project. I made sure the new file was added to the MakeItSo target in Xcode.

I also created a Cloud Firestore database in test mode. After running the app, I added a reminder and confirmed that the reminder appeared in my Firestore database. This showed that the app was successfully reading and writing data through Firebase.

Problems

One issue I encountered was that the project initially tried to open ContentView, but there was no ContentView in the MakeItSo project. I changed the starting view to RemindersListView, which allowed the project to run.

I also had a problem with my Firebase configuration file. The new file I downloaded was automatically named:

GoogleService-Info 2.plist

Firebase could not recognize this file because it expects the configuration file to be named exactly:

GoogleService-Info.plist

I found that the old configuration file was still inside the project. I deleted the old file, renamed my new Firebase configuration file to GoogleService-Info.plist, and then cleaned and ran the project again.

After this change, Firebase initialized correctly and the app successfully connected to my Firestore database.

I also added:

**/GoogleService-Info.plist

to my .gitignore file so that my personal Firebase configuration would not be uploaded to GitHub.

Plans

For my final project, I am interested in using Firebase again for PawHome, a shared pet-care application.

I want to explore how multiple users could access the same pet profile and contribute updates such as feeding, walks, appointments, vaccinations, photos, and notes.

Questions

How should I organize Firestore collections when multiple users share access to the same data?

What is the best way to connect multiple users to one shared profile or space?

How should user permissions be handled when one person creates the shared space and invites other people?
- Silvia -- [week09](https://github.com/SilviaZzz1/molab-2026-ima-Silvia/tree/main/silvia-week09-hw),
[Final Project Proposal](https://github.com/SilviaZzz1/molab-2026-ima-FinalProject-Silvia/tree/main)


## Silvia Week08 HW Documentation
For this week’s video media assignment, I created Emotion Lens, a live camera app that explores how different emotions can change the way we visually experience the same environment.
The app uses the iPhone camera and allows the user to switch between different moods. Each mood applies a different visual effect to the live video:
* Normal — original camera view
* Happy — brighter, warmer, and more saturated
* Calm — cooler and softer
* Dreamy — slightly blurred and brighter
* Lonely — black and white
* Chaos — highly saturated with stronger contrast
I started by creating a new SwiftUI project and setting up a basic live camera using AVFoundation. After getting the camera working on my iPhone, I changed the camera setup so that I could access individual video frames.
I then used CoreImage to manipulate each frame before displaying it in the SwiftUI interface. I created several mood options and connected each button to a different combination of image filters.
The final app lets the user point the camera at their environment and change the visual mood of the live video in real time.

One of the first problems I encountered was getting CameraModel to conform to ObservableObject. I learned that I needed to import Combine so that the model could work with @StateObject and update the SwiftUI interface.
I also had a crash when I first tested the app on my iPhone because the project did not have a camera usage description. I fixed this by adding Privacy - Camera Usage Description in the project’s Info settings.
Another challenge was realizing that a normal AVCaptureVideoPreviewLayer only displays the original camera feed. To manipulate the live video, I needed to use AVCaptureVideoDataOutput to access the individual frames and apply Core Image filters before displaying them.

I would like to experiment with more customized combinations of filters instead of relying only on individual Core Image effects. I could also add controls for filter intensity so the user can decide how strongly each emotion affects the camera view.
In the future, I could add video recording so users can save their filtered videos.

- Silvia -- [week08](https://github.com/SilviaZzz1/molab-2026-ima-Silvia/tree/main/silvia-week08-hw)


## Silvia Week07 HW Documentation
For this week, I created a Photo Puzzle app using SwiftUI and PhotosPicker. Instead of applying filters to a photo, I wanted to make the selected image interactive by turning it into a small puzzle.

The app allows the user to choose a photo from their photo library. After the image is selected, it is divided into a 3×3 grid with nine individual pieces.The user can shuffle the puzzle and select two pieces to swap their positions. I also added a move counter, reset button, and a completion check that shows a message when all the pieces return to their original positions.Through this project, I learned how to use PhotosPicker to access images from the photo library and how to crop a single image into multiple smaller UIImage pieces.

The biggest challenge was figuring out how to divide one image into nine pieces while keeping each crop in the correct position.I also needed a way to remember where every piece originally belonged. I solved this by giving each puzzle piece an ID and checking whether the IDs returned to the correct order.Another challenge was deciding how the user should move the pieces. Instead of implementing drag-and-drop, I kept the interaction simple: the user selects one piece and then another piece to swap them.

I would like to experiment with different difficulty levels, such as 3×3 and 4×4 puzzles.I also want to add a Hold to Peek interaction that temporarily shows the original photo while the user is solving the puzzle.

- Silvia -- [week07](https://github.com/SilviaZzz1/molab-2026-ima-Silvia/tree/main/silvia-week07-hw/silvia-week07-hw)

## Silvia Week06 HW Documentation

This week, I continued developing my Coffee Test app from Week 05. The app was already using @AppStorage to save the user’s best time, so this week I explored another way of saving local data using JSON. I created a TestResult model using Codable and used JSONEncoder and JSONDecoder to save and load multiple test results. Each time the user spills the coffee, the survival time is added to the saved test history.
I also added a new Test History page. Users can access the history from the home page or directly after finishing a test. The saved results remain available after closing and reopening the app.

One challenge was understanding the difference between @AppStorage and saving data as JSON. @AppStorage worked well for a single value like bestTime, but I needed JSON to save a collection of previous test results.I also had some Xcode project and installation issues while testing the app on my iPhone, which I fixed before continuing to test the data-saving feature.
- Silvia -- [week06](https://github.com/SilviaZzz1/molab-2026-ima-Silvia/tree/main/silvia-week06-hw/week06/week06storage)

## Silvia Week05 HW Documentation
his week, I worked with NavigationStack, NavigationLink, AppStorage, and device motion in SwiftUI. I first created a basic navigation app with multiple views and used @AppStorage to save information even after the app is closed. I then explored Apple’s Bubble Level sample and used CoreMotion to read the phone’s X and Y tilt values.Instead of keeping the Bubble Level as a separate tool, I turned the project into a small game called “DON’T SPILL IT!” The idea is to keep the phone balanced for as long as possible without “spilling” the coffee. The app now has a Home screen, a How to Play screen, and the Coffee Test screen. The Coffee Test uses the phone’s motion data to move a circle based on the tilt of the device. It gives feedback such as “PERFECT” and “CAREFUL,” and if the phone tilts too far, the player spills the coffee and the timer stops. I also used @AppStorage to save the player’s best time.

One challenge I encountered was getting MotionManager to work with ObservableObject and @Published. I received errors because the project was missing Combine, so I added import Combine. I also had a signing issue when testing the app on my phone because the Bundle Identifier was still using a placeholder. After changing the Bundle Identifier and selecting my development team, I was able to install and test the app on my iPhone.Another challenge was adjusting the motion sensitivity. At first, the phone needed to tilt too far before anything happened, which made the game feel too easy. I increased the visual movement of the bubble, lowered the spill threshold, made the PERFECT range smaller, and increased the motion update rate. After testing these values on the phone, the interaction felt much more responsive and game-like. This week helped me understand how navigation, persistent data, and hardware sensors can work together as part of one app experience rather than as separate features.
- Silvia -- [week05](https://github.com/SilviaZzz1/molab-2026-ima-Silvia/tree/main/silvia-week05-hw/week05App)


## Silvia Week04 HW Documentation
* Built a SwiftUI app with multiple pages.
* Added local .mp3 audio using AVFoundation and AVAudioPlayer.
* At first, the sound did not work because the actual audio file had not been added to the Xcode project.
* After adding the file, playback worked.
* Challenge: when returning to the home page, the music originally continued playing. I added stopSound() so returning home also stops the audio.
* Added a time-based feature to the app.
* Encountered the error autoconnect() is not available due to missing import of defining module 'Combine' and learned that the timer functionality required import Combine.
- Silvia -- [week04](https://github.com/SilviaZzz1/molab-2026-ima-Silvia/tree/main/week04-silvia)

For this project, I wanted to experiment with both audio and time in SwiftUI.I started by creating a simple two-page app called **Sound of the Day**. On the home page, the user can choose between three moods: Rainy, Cozy, and Sleepy. Each option uses a `NavigationLink` to open the second page.On the second page, I used `AVAudioPlayer` to play a different audio file based on the mood selected. I also used `@State` to keep track of whether the sound is playing and to switch the button between Play and Stop.
During testing, I noticed that after I started playing a sound and pressed the back button to return to the home page, the sound would continue playing in the background. I didn't want the audio to keep playing after leaving the sound page, so I added `.onDisappear` to stop the audio and reset the playing state when the user returns to the home page. I also incorporated time into the app. The home page gets the current time using `Date()` and uses `Calendar` to check the current hour. Based on the time of day, an `if / else` statement changes the greeting and emoji between morning, afternoon, and evening.

## Silvia Week03 HW Documentation
**Course:100 Days of SwiftUI  catch up**

Hours Spent: 8h

- Silvia -- [Week3](https://github.com/SilviaZzz1/molab-2026-ima-Silvia/tree/main/silvia-week03-hw)
* Started working with SwiftUI and multiple views.
* Experimented with the professor’s Canvas / 10PRINT example.
* Used arrays, random values, colors, paths, and animation.
* Modified the example to generate random thoughts and visual elements.
* Challenge: the thoughts were refreshing too quickly, so I experimented with controlling their update speed separately from the visual animation.
* Also cleaned up the Git repository and updated .gitignore so files such as .DS_Store and xcuserdata would not be tracked.

## Silvia Week02 HW Documentation
[The night owl](https://github.com/SilviaZzz1/molab-2026-ima-Silvia/tree/main/week02-ascii.playground)

**Course:100 Days of SwiftUI Day6-14**

Hours Spent: 10h

* Continued Swift Language Fundamentals.
* Practiced arrays and Set.
* Learned how Sets remove duplicate values.
* Compared .count for the original array and a Set to find the number of unique items.
* Continued experimenting with random pattern generation.
* Challenge: understanding the difference between an Array and a Set and when each should be used.

## Silvia Week01 HW Documentation
**Part 1 - begin study of swift fundamentals**
**Course:100 Days of SwiftUI**
- Week1 Sep 5-11 Day1-5
- Week2 Sep 12-18 Day6-14 finish all intro part
- Week3 Sep 19-25 catch up

**Course:100 Days of SwiftUI Day1-5**

Hours Spent: 15h

**Part 2 - create a playground that produces text art**

- demonstrate use of variables, for-loops, and functions example: 01-Playground generative random,document issues/errors in comments,save source of any errors.\
[Visit Week1 Playground](https://github.com/SilviaZzz1/molab-2026-ima-Silvia/tree/main/week1.playground)
* Practiced Swift basics such as variables, constants, strings, arrays, and printing.
* Worked with for loops and functions.
* Created random patterns using strings and Int.random().
* Learned that Swift strings need special indexing rather than normal integer indexing.
* Challenge: understanding how functions and string indexing work together.