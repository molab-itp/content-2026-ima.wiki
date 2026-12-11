# Week 1
Python background helps a lot, but new language is always a struggle. I did 100 days Swift from days 1 to 7. It was pretty straight forward. I spent around 30 minutes to an hour each day. 
https://github.com/M-Manda/molab-2026-ima-manda_/tree/main/week1/MyPlayground1.playground/Pages

# Week 2
Did 100 days Swift from 7 to 14.
I made a dino game animation. It prints out new frames every second. I the each individual items separately, and printed them next to each other. Each line is the first line of each item, then the second line of each item and so on working like a printer. The cactuses and birds show up randomly and they pass by one by one giving the illusion of dino walking. Dino jumps up and down on every frame. On odd frames it jumps down, and on even frames it jumps up.
https://github.com/M-Manda/molab-2026-ima-manda_/tree/main/week02

# Week 3
Did 100 days Swift 16, 17, 18. Made the WeSplit app. I think it's actually very useful to have it on my phone. Plus, I can brag about it to my friends when we have a dinner together. Here's a the link to [WeSplit](https://github.com/M-Manda/molab-2026-ima-manda_/tree/main/week3/WeSplit)

Completed two challenges from Grid Playground from the [00-molab-2026-jht](https://github.com/molab-itp/00-molab-2026-jht). I made a checkerboard and changed \[ [String] \] to [String]. Here's the link to [Grid](https://github.com/M-Manda/molab-2026-ima-manda_/tree/main/week3/grid.playground)

Made 2 10print images. One has \\ / pattern and the other one has - | pattern. The slider adjusts the thickness and the "Again" button redraws the picture. Canvas10print is based on https://github.com/molab-itp/03-Canvas-Explore and the sider was from Page7 of https://github.com/molab-itp/03-ImageUiDemo-1-symbols. Here's the link to [Patterns](https://github.com/M-Manda/molab-2026-ima-manda_/tree/main/week3/Pattern)

# Week 4
I made Vivaldi four seasons themed trees. When you play four seasons, the trees switch between seasons changing the music and their leaves color. The Autumn one playes a tree's leave falling animation. [week4](https://github.com/M-Manda/molab-2026-ima-manda_/tree/main/week4)

I used the random pattern from week3's homework. They have random placement, length and slope. It checks if the leaf is in the tree area and if it's not, it doesn't draw that leaf.

It was challenging to make the audios fade in and fade out.

# Week 5
I made a Simon Says game. I heavily relied on the class examples [05-TimerDemo](https://github.com/molab-itp/05-TimerDemo) and [05-Heart-Shapes](https://github.com/molab-itp/05-Heart-Shapes). I used Button for the game, but I think I should switch to .onTapGesture.

You play by clicking on the start button first, and the app will play a sequence of 5 color taps. You click them on reverse order to get it correct. I thought that would be more challenging.
For the final project, I also want to make a game.

# Week 6
I added a game history to my Simon Says game. Every round is saved to a file, so your past games are still there after you close and reopen the app. There’s a new History page that lists each game as Correct or Incorrect, with the newest one at the top. I followed the class example [06-ImageEditDemoJSON](https://github.com/molab-itp/06-ImageEditDemoJSON) step by step and changed it to save games instead of images. [week6](https://github.com/M-Manda/molab-2026-ima-manda_/tree/main/week6)

I also copied the saved file (history.json) into my week6 folder so you can see what the data looks like.

Problems: Xcode gave me two warnings. I fixed one by adding encoding: .utf8 and the other by using Text(verbatim:). I also learned that an iPhone app can only save files inside its own private folder.

Plans: Add levels, so each level has one more light than the last.

# Week 7

I made a “vocab a day” app where you add a picture for today’s word from your library, put a filter, text, time and location on it, and it all saves to JSON. I used [06-ImageEditDemoJSON](https://github.com/molab-itp/06-ImageEditDemoJSON), and [07-Instafilter](https://github.com/molab-itp/07-Instafilter), plus a few new things from outside class [onAppear](https://www.hackingwithswift.com/quick-start/swiftui/how-to-respond-to-view-lifecycle-events-onappear-and-ondisappear) and [formatted(date:time:)](https://developer.apple.com/documentation/foundation/date/formatted(date:time:)). [week7](https://github.com/M-Manda/molab-2026-ima-manda_/tree/main/week7)

Problems: Filters sometimes flip the photo, which I'm guessing also happens in Instafilter.

Plans: Build a real calendar that shows each day’s picture, and add a new word every day. Add a camera feature where you can take a picture and upload it inside the app. Add a voice recording so you can check if you're saying it correctly. Maybe a test with a step count so you can only test yourself after walking certain number of steps, because I heard walking is good for memory. I also wanna track the location of where the photo is uploaded so you cannot add too many photos from a same location, and forced to go out and explore to hunt for photos.

# Week 8

I added a camera and Instagram-style editing to my vocab-a-day app. You can take a picture inside the app with live camera effects, then draw on it with a marker in different colors and add text, shapes, stickers and a loupe. The time shows in the bottom-right corner, and the edited photo saves to JSON and shows up on the calendar page too. I used [08-CameraRecorder](https://github.com/molab-itp/08-CameraRecorder) for the camera, [07-Instafilter](https://github.com/molab-itp/07-Instafilter) (ImagePicker branch) for showing a UIKit screen in SwiftUI, and [Meet PaperKit (WWDC25)](https://developer.apple.com/videos/play/wwdc2025/285/) for the drawing tools. I also removed the Sepia and Black & White filters and the text and location fields to keep it simpler. [week8](https://github.com/M-Manda/molab-2026-ima-manda_/tree/main/week8/VocapAppWithCamera)

Problems: My drawings showed up small in the bottom-left corner and upside down in the saved photo. The canvas was screen-sized but the photo was much bigger, and Core Graphics measures from the bottom while UIKit measures from the top.

Plans: Build a real calendar that shows each day's picture, and add a new word every day. Add location back to the photo. For my final project, I want to expand on paperkit and continue with my DailyVocab app.

# Week 09

Progress: I started the MakeItSo Firebase tutorial and set up my own Firebase project with Firestore. The app now connects to Firebase.
https://github.com/M-Manda/molab-2026-ima-manda_/tree/main/week9

Problems: I cannot see a user on Firebase's real time analytics.

Plans: Finish the "Storing data in the cloud" chapter and implement it to my final project app. For my final project, I'm expanding my Vocab a Day app with a calendar, a map of photo locations, a step-unlocked vocab test, and multiple users who can share their entries.

Questions: Why don't any users show up in Firebase Analytics real-time view? How can I let users choose to share only some of their entries with others?

# Week 10

## Final Project Proposal Vocab a Day

**Description**
Vocab a Day teaches you one new word every day and ties it to a memory with a photo you take that day. You can draw on the photo with PaperKit (marker, text, shapes, stickers, loupe), and every entry saves with the date and the place it was taken. Your entries build up into a calendar and a map, so you can look back at your words and where you learned them. You can also record yourself saying the word, or just record your thoughts like a voice journal. To unlock a vocab test, you have to walk a certain number of steps first, because I heard walking is good for memory. Friends can sign in and choose which entries to share with each other.

**Core features**
- Daily word, photo (library or camera) with PaperKit drawing (done in weeks 7–8)
- Calendar that shows each day's photo
- Location saved with each photo, a map of all entries, won't be able to upload from same place again (50m radius)
- Voice recording for each word (based on [10-SpeakUp](https://github.com/molab-itp/10-SpeakUp))
- Step count that unlocks a vocab test
- Multiple users with opt-in sharing (Firebase, from week 9)

**Stretch goals**
- Home Screen widget that shows today's word
- Journaling Suggestions to help write about your day
- Notification when you walk past a place where you took a photo
- Traditional Mongolian script version of the words (if I have free time)

**Week-by-week plan**
- **Week 10:** Removed unused code, start researching the calendar
- **Week 11:** Finish the calendar (month grid with photo thumbnails), save photos as separate files, new word every day
- **Week 12:** Location, map view, voice recording
- **Week 13:** Step counter, vocab test, Firebase sign-in and sharing
- **Week 14:** Polish, test on my phone, stretch goals if there's time, final presentation

## Progress
[VocabADay](https://github.com/M-Manda/molab-2026-ima-manda_/tree/main/VocabADay) I removed the video recording code I got from 08-CameraRecorder, since I only need photos. Now the camera uses UIImagePickerController, which is about 50 lines instead of 450. Today's word, the photo library, the camera, and PaperKit drawing all work again, and everything saves to JSON.

## Problems
The project wouldn't build at first because I forgot to bring over PhotoEditorView from week 8. Getting confused with all the files.

## Plans
Build the calendar. Then add a new word every day instead of always "Halcyon".

## Questions
- Where should the daily word list come from?

## Useful links
[Widgets](https://developer.apple.com/documentation/appintents/widgets-live-activities-and-controls)
[Calendar](https://developer.apple.com/documentation/appintents/app-schema-domain-calendar)

# Week 11

## Progress
I finished the calendar. It's a month grid where each day shows that day's photo as a thumbnail, with the day number on top. You can go to the previous or next month with the arrows, and tapping a day shows its photo bigger below the calendar. I used [LazyVGrid](https://www.hackingwithswift.com/quick-start/swiftui/how-to-position-views-in-a-grid-using-lazyvgrid-and-lazyhgrid) for the grid and Apple's [Calendar](https://developer.apple.com/documentation/foundation/calendar) for the date math (how many days are in the month, and which weekday the 1st falls on, so I know how many blank squares to put before it). I tried the [graphical DatePicker](https://developer.apple.com/documentation/swiftui/datepicker) first because it's much simpler, but it can't show photos inside the days, so I made my own grid.

I also changed how photos are saved. Before, every photo was stored inside vocab.json as a long text string, so the file got huge and the whole thing was rewritten on every save. Now each photo is saved as its own .jpg file named after the date (like 2026-11-13.jpg, and 2026-11-13-edited.jpg after drawing), and the JSON only keeps the file name. This made the calendar possible, because it only opens the photos for the days it's showing.
[week10/VocabADay](https://github.com/M-Manda/molab-2026-ima-manda_/tree/main/week10/VocabADay)

## Problems
- After changing DayEntry from photo data to file names, I had to rename the properties everywhere (imageData → imageFile) and delete the app once, so the old JSON wouldn't load.

## Plans
- Add a new word every day instead of always "Halcyon"
- Save the location with each photo and show all entries on a map
- Add voice recording based on 10-SpeakUp

## Questions
- Where should the daily word list come from?
- Each calendar square loads the full-size photo. Should I save a small thumbnail too, or is that only needed when there are many photos?

## Week 12

### Progress
Every day now has its own word. I wrote a [words.json](https://github.com/M-Manda/molab-2026-ima-manda_/blob/main/FinalProject/VocabADay/VocabADay/VocabADay/words.json) file with 90 words, and each word has its part of speech, pronunciation, meaning, where it comes from, and a hint for what to photograph that day. The app loads it from the app bundle with a function based on `load()` from Apple's [Landmarks tutorial](https://developer.apple.com/tutorials/swiftui/building-lists-and-navigation), and picks the word by counting the days since November 1, so the same date always gets the same word. The story of where the word comes from is hidden in a [DisclosureGroup](https://developer.apple.com/documentation/swiftui/disclosuregroup) until you tap it.

I also added location. Photos from the library already have GPS stored inside the file, so I read it with [ImageIO](https://developer.apple.com/documentation/imageio). Camera photos don't, so for those I use where the phone is right now, with the LocationManager from [09-Location](https://github.com/molab-itp/09-Location). The place name (like "Shanghai, China") comes from [MKReverseGeocodingRequest](https://developer.apple.com/documentation/mapkit/mkreversegeocodingrequest) and shows small in the photo's corner. Today and the Calendar show a small map under the photo, and a new Map page shows all my photos where I took them. Last, I added a Past Days list from November 1 to today with each day's word, so I can add photos for days I missed, but not for future days. It reuses the Today screen with a different date instead of copying it. [FinalProject/VocabADay](https://github.com/M-Manda/molab-2026-ima-manda_/tree/main/FinalProject)

### Problems
- The old code was written for only Today, so to make it flexible for all the days including the past days, I had to change few stuff.
- The map code from 09-Location is from 2022, so `Map(coordinateRegion:)`, `MapMarker` and `MapAnnotation` show deprecation warnings. They still work though. I wonder if it will a problem in the future.

### Plans
- Add voice recording based on [10-SpeakUp](https://github.com/molab-itp/10-SpeakUp)
- Vocab test
- Firebase sign-in and sharing entries with friends
- Don't allow a new photo from the same place (50 m radius)

### Questions
- Should I switch to the newer MapKit to get rid of the warnings, or is it fine to keep the class sample's version?


## Week 13

### Progress
This week I finished most of the features from my list. Each day can now hold many photos instead of one, which my professor suggested doing with an array. The photos swipe left and right like an Instagram post (a [TabView with the .page style](https://developer.apple.com/documentation/swiftui/pagetabviewstyle)), and each one shows where and when it was taken in its corner. The time comes from the photo's EXIF metadata, read with [ImageIO](https://developer.apple.com/documentation/imageio), the same way as the GPS. The drawing editor opens right after you take or pick a photo, an X asks "Delete this photo?" before deleting ([confirmationDialog](https://developer.apple.com/documentation/swiftui/view/confirmationdialog(_:ispresented:titlevisibility:actions:))), and every day has a note. The calendar is now the home screen. It opens on today, greys out future days, and shows the selected day read-only, with an Edit button that opens the day view. For pronunciation, recording plays a real person saying the word. I downloaded 86 recordings from Wikimedia Commons with a Python script and credited them in [CREDITS.txt](https://github.com/M-Manda/molab-2026-ima-manda_/blob/main/FinalProject/CREDITS.txt). The 4 words without a recording use Apple's voice instead. You can also record yourself, based on [10-SpeakUp](https://github.com/molab-itp/10-SpeakUp).

I also added "More information" with an example sentence for every word, and a 10 m rule: if you take a photo within 10 m of an old one, the app says "Ah, visiting your favorite place again" and suggests trying somewhere new, but you can upload anyway. There's a vocab test where you pick the photo you took for a word. Right answers glow green and wrong ones glow red, using the glow from my week 6 Simon Says, and a wrong answer shows the meaning. My week 2 Dino Game now runs at the bottom of the calendar and the day view, and the app has an icon: the dino holding a camera. I cleaned up the project from 19 files to 9, and removed the parts of the 09-Location sample I didn't use. Finally, I wrote the [README](https://github.com/M-Manda/molab-2026-ima-manda_/blob/main/FinalProject/README.md) (how to build and test, sources, lessons learned) and an [AI usage log](https://github.com/M-Manda/molab-2026-ima-manda_/blob/main/FinalProject/AI_USAGE.md). [FinalProject](https://github.com/M-Manda/molab-2026-ima-manda_/tree/main/FinalProject)

### Problems
- Changing from one photo per day to an array meant changing every screen and deleting the app to start my saved data over. Next time I'd design the data first.
- Downloading the recordings took three versions of the script. The first site's audio links were broken (404), and Wikimedia said I was asking too fast (429), so the script now waits and tries again.
- A build error: Xcode still looking for a file I had moved.

### Plans
- Add widget
- Multiple users in the future if I add mongolian version so that I can use it with my mom (probably the only person who'll use the app regularly).
- Record the 4 missing words myself (sonder, murmuration, viridian, saudade)

### Questions
- The map code from 09-Location shows deprecation warnings. I'm leaving it there, but would it be a problem in the future? It probably would right?
- I decided to drop Firebase to finish the other features well. Is it OK if the final has no multi-user part, even though my proposal had it?