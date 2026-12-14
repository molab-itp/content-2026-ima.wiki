# week 01

**practice01**

"The Swift Programming Language"

Chapters: A Swift Tour -> The Functions

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 1 | A Swift Tour | 2 | none |
| 2 | The Basics | 2 | none |
| 3 | Basic Operators | 1 | none |
| 4 | Strings and Characters | 1 | none |
| 5 | Collection Types | 1 | none |
| 6 | Control Flow | 1 | none |
| 7 | Functions | 1 | none |

Total hours: 9

Reflection: I did not run into any errors during these sessions and was able to complete most of the short experiments. I did have difficulties understanding how the type specification works in some cases (e.g. "let explicitDouble: Double = 70"), but I tried converting a few values into different types and it makes sense now.

**homework01 (11/09/2026)**

week 1 playground -- [text art inspired by Dmitriy Prigov's poetry](https://github.com/am13870/molab-2026-ima-amina/blob/main/week01/MyPlayground1.playground/Pages/test%20playground.xcplaygroundpage/Contents.swift)

* I tried to work with the shape of text, inspired by Dmitriy Prigov’s [visual poems.](https://www.xibtmagazine.com/2018/10/dmitri-prigov-riding-by-bike-on-the-edge-of-the-abyss/) Coming up with indent logic for the rhombus was the most challenging part.

* I would want to explore more shapes and effects further, potentially adding some randomness to the way the shape is generated.


# week 02

**practice02**

Chapters: Closures -> Inheritance

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 1 | Closures | 2 | none |
| 2 | Enumerations | 2 | none |
| 3 | Structures and Classes | 2 | none |
| 4 | Properties | 1 | none |
| 5 | Methods | 1 | none |
| 6 | Subscripts | 1 | none |
| 7 | Inheritance | 1 | none |

Total hours: 10

Reflection:


**homework02 (18/09/2026)**

week 2 playground -- [ascii character monologue](https://github.com/am13870/molab-2026-ima-amina/blob/main/week02/MyPlayground2.playground/Pages/homework_week02.xcplaygroundpage/Contents.swift)

* I have created the face myself in a separate text editor first, then imported it to Xcode and worked on adding the bubble.
* The trickiest part was to combine the head illustration and the text bubble line by line, so that nothing shifts.


# week 03

**practice03**

"SwiftUI by Example"

Chapters: Building a Complete Project

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 1 | SwiftUI tutorial, Building a menu using list| 0.5 | none |
| 2 | Composing views to create a list row | 0.5 | none |
| 3 | Polishing designs with fonts and colours | 1 | none |
| 4 | Displaying a detail screen with NavigationLink | 1 | none |
| 5 | Observable objects, environment objects, and @Publsihed | 0.5 | none |
| 6 | Adding items to an order with @EnvironmentObject | 0.5 | none |
| 7 | Adding TabView and tabItem() | 1 | none |

Total hours: 5

Reflection: This week I was exploring the video tutorials and researching more about the use of fonts and colours, e.g. gradients. I want to experiment with less classic Apple visual language designs going further, as now it seems that most UI solutions are very unified.

**homework03 (25/09/2026)**

week 3 app -- [random grid art](https://github.com/am13870/molab-2026-ima-amina/tree/main/week03/homework_week03/homework_week03)
* The app has two pages - one titled "Geometry Mash", a reference to the Geometry Dash game, in which you get a random grid of different coloured shapes - rectangle, ellipse, and capsule (Canvas-Explore class program was used as a reference). The second is "Weather Guesser", in which you get 7 random weather-related symbols of different colours and sizes. They work as a "prediction" for the week's forecast, one symbol for each day, and their size illustrates the probability of a certain weather condition. There is no link to the actual database, so the guess is totally random - it is a joke on how the actual Weather app seems to work the same way sometimes.
* One challenging part was to understand how to work with symbols if they were shapes, because I was placing them on a canvas, so they had to be converted into the format that draw function accepts. I found out how to do this on The SwiftUI Lab's page about Canvas(https://swiftui-lab.com/swiftui-animations-part5/), and I used the resolve(_): method to turn icons into drawable shapes. 
* Going back to the explicit conversion that I found challenging during the first week, I had to use it when turning a grid position into a screen position and multiplying a double (cell column) by an int (width of the cell). So turning an int into a double fixed the binary operator error.

# week 04

**practice04**

"SwiftUI by Example"

Chapters: Building a Complete Project

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 1 | Bindings and forms | 0.5 | none |
| 2 | Two-way bindings in SwiftUI | 1 | none |
| 3 | Formatting interpolated strings in SwiftUI | 0.5 | none |
| 4 | Presenting an alert | 1 | none |
| 5 | Adding swipe to delete and EditButton | 1 | none |

Total hours: 4

Reflection: This week I was interested in chapters that would add more layers of interaction with the user. I want to try implementing alerts in future exercises, and adding swipe to delete and EditButton was a more complex section to understand.

**homework04 (02/10/2026)**

week 4 app -- [Music to Sleep](https://github.com/am13870/molab-2026-ima-amina/tree/main/week04/homework_week04/homework_week4/homework_week04)
* One function that I use a lot on Spotify is Sleep Timer - I prefer to fall asleep to music, but I do not want it to play for the whole night. This exercise was a perfect opportunity to try replicating this feature in a simplified way.
* My app has two pages - music library with three songs (that I actually listen to when I fall asleep), and a sleep timer.
* Music Library allows user to switch between three tracks, pause/play them, and loop. Looping was a complex part as I had to figure out how to make the toggle change the isLooping in the whole app, not only the library page. This week I studied "Two-way binding in SwiftUI" from the SwiftUI by Example, which helped me to figure out binding for this specific case.
* One aspect I will pay more attention to in future apps is making their layout responsive - this time I struggled with spacing setup and ended up using padding with specific values for different pages.


# week 05

**practice05**

"SwiftUI by Example"

Chapters: Working with static text

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 1 | How to create static labels with a text view | 0.5 | none |
| 2 | How to style text views with fonts, colors, line spacing, and more | 0.5 | none |
| 3 | How to add advanced text styling using AttributedString | 0.5 | none |
| 4 | How to adjust text alignment using multilineTextAlignment() | 1 | none |
| 5 | How to format text inside text views, How to add spacing between letters in text, How to format dates inside text views | 1.5 | none |

Total hours: 4

Reflection: This chapter was very helpful for the week's project - I have already used text and text alignment in my apps before, but struggled to make the layout responsive, especially when longer paragraphs with explanations of features are added. Text formatting is one interesting feature to play with, as I am coming from a graphic design background, I want to explore custom fonts and typography moving forward with my final project.

**homework05 (09/10/2026)**

week 5 app -- [Music to Sleep Update](https://github.com/am13870/molab-2026-ima-amina/tree/main/week05/homework_week05)
* I extended last week's app by adding another page - sleep monitor. It uses motion detector sensor data for two new features: stillness timer, which turns the music off when the phone is untouched for a certain number of seconds, and shuffle, which is triggered by shaking the phone and switches to the next song in the queue.
* Seismometer class example was an important reference for my Motion Detector page. I added movement variable, which combines movements in all directions. Then I removed the orientation tracking block, since I am not tracking the phone tilt in my app. 
* Testing part was an important step here: first of all, I realised that the shuffle feature was a little unclear, since there was no visual proof that the song was switched. As such, I added a text that displays which song is on now and whether it is playing or was paused by the stillness counter.
* While testing I also noticed that the counter could go past the limit and the progress bar had nowhere left to fill. When no music was playing, the && was false, so nothing reset. When I got back to Xcode I got a warning (see screenshot). I ended up changing the if statement a little, so that the counter resets at the limit now and the music is stopped only if it is playing. 
<img width="507" height="96" alt="image" src="https://github.com/user-attachments/assets/c4042fe1-6067-4765-8f44-21685e7610a4" />

Warning screenshot

<img width="508" height="139" alt="image" src="https://github.com/user-attachments/assets/3b1f78e7-53bb-462b-8b2c-98c2a532c5c0" />

Updated if statement

**final project brainstorming**
* I want to keep working on this music app to see where I can go with it by adding more features. One thing I want to explore is adding live audio editing, like a pocket DJ station.
* Adding animations would be another important step - a DJ app would have to be very dependent on the user's input and interactions, so I will be delving deeper into the User Interface Controls and Animation chapters in SwiftUI by example.


# week 06

**practice06**

"SwiftUI by Example"

Chapters: Working with static text; Images, shapes, and media

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 1 | How to make TextField uppercase or lowercase using textCase(), How to show text and an icon side by side using Label, How to mark content as a placeholder using redacted()| 1 | none |
| 2 | How to mark content as private using privacySensitive(), How to render Markdown content in text | 1 | none |
| 3 | How to customize the way links are opened, How to let users select text, How to give label icons a fixed width| 1 | none |
| 4 | How to draw images using Image views, How to adjust the way an image is fitted to its space, How to tile an image | 1 | none |
| 5 | How to render images using SF Symbols, How to render a gradient, How to use images and other views as backgrounds| 1 | none |

Total hours: 5

Reflection: 
* Several of the things explained in these classes I have already used without knowing they had names - e.g. Label is how the Home Screen buttons in my app combine icon and text. 
* I tend to spend extra time on aligning elements properly, so a separate lesson on adjusting the image fit was very helpful - padding and responsiveness are challenging in SwiftUI, especially when it comes to icons of different width. I started noticing how in some of my classmates' projects arrows for audio play often get squashed, and I tried to fix this in my app.

**homework06 (16/10/2026)**

week 6 app -- [Music to Sleep Update](https://github.com/am13870/molab-2026-ima-amina/tree/main/week06/homework_week06)
* This iteration of the app includes a new page - "good night notes". It allows to record a voice note of your friends or family saying good night, and when the music stops playing after timer runs out you can choose a note to be played once. I imagine this to be a warm touch to the whole experience, especially useful for people who are far away from their loved ones.
* I used the sample code from class, 06-Voice-Recorder, and took most of the page's functionality from it - including AudioPlayer.swift, RecordingDataModel.swift, Helper.swift (with an added noteName function), and AudioRecorder.swift (with recordings saved under a person's name instead of a timestamp).
* One challenging step was to figure out the microphone permissions - see screenshot below.
<img width="831" height="320" alt="Screenshot 2026-10-22 at 17 21 05" src="https://github.com/user-attachments/assets/403192f0-eec9-4a8f-9ec0-ccc6eaf52b12" />

**final project brainstorming**
* I decided to keep working with sounds and audio libraries for the final project, but potentially abandoned the Music to Sleep app and go into something more challenging, closer to the PocketDJ idea - a synthesiser-inspired app.
* I will be exploring gadgets by Teenage Engineering for inspiration on the form and function, but I will limit the scope of actions so that the app is actually doable by the end of semester.


# week 07

**practice07**

"SwiftUI by Example"

Chapters: Images, shapes, and media

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 1 | How to display solid shapes, How to fill and stroke shapes at the same time | 1 | none |
| 2 | How to draw part of a solid shape using trim(), When should you use ContainerRelativeShape? | 0.5 | none |
| 3 | How to play movies with VideoPlayer | 0.5 | none |
| 4 | How to integrate SpriteKit using SpriteView, How to load a remote image from a URL | 1 | none |
| 5 | How to get custom colors and transparency with SF Symbols, How to dynamically adjust the color of an SF Symbol, How to let users select pictures using PhotosPicker| 1 | none |

Total hours: 4

Reflection: 
* The last day of practice was very helpful for both the current and the final project: I am planning to design custom pictograms for the synthesizer (for the final), so learning how to adjust the SF Symbols was a good example of my upcoming work with the button symbols.
* PhotosPicker was directly relevant to this week's work, and we have already seen its functionality in the MoGallery application - it was interesting to explore how it actually works in detail.

**homework07 (23/10/2026)**

week 7 app -- [Film Development App](https://github.com/am13870/molab-2026-ima-amina/tree/main/week07/homework07)
* Idea for this app comes from my experience of developing film rolls over the summer - this is a very challenging process, and at least one shot gets ruined by light exposure every time. In this app you get to take four shots yourself, watch them develop, and then discover that a random one was overexposed.
* I used Instafilter.swift sample code from class as a reference, code structure and multiple functions come from there: e.g. ImageSaver.swift was left unchanged, and the Core Image logic comes from applyProcessing(). Four photos were used instead of one, this was the main change, together with the second layer of effects for the damaged shot.
* PHPickerViewController was replaced with UIPickerViewController to make sure that camera photos can be added, not the ones from the library. I learned about this from a Hacking with Swift lesson: https://www.hackingwithswift.com/example-code/uikit/how-to-use-uipickerview
* Working with UIKit in general was a new step for me - I had to assemble the picker object and set up a separate class to receive its callbacks, since the photo library calls a function on the delegate but does not return anything.

**final project brainstorming**
* Following Professor's advice, I started exploring Audiokit Cookbook and 100-lines-of-code-Audiokit-Examples. These resources are relevant to my final project idea, and I had an opportunity to dive deeper into learning how I can use microphone to record samples on the go in a convenient way.
* Most importantly, modifying the audio from those samples will be the most challenging step (as I expect) - the Tuner part of the Cookbook was the most insightful part explaining my opportunities with this feature.


# week 08

**practice08**

"SwiftUI by Example"

Chapters: Images, shapes, and media -> View layout

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 1 | How to let users import videos using PhotosPicker, How to animate SF Symbols | 1 | none |
| 2 | How to read the red, green, and blue values from a Color, How to combine shapes to create new shapes | 0.5 | none |
| 3 | How to load custom colors from an asset catalog, How to create a mesh gradient, How to make SF Symbols draw themselves | 1 | none |
| 4 | How to give a view a custom frame, How to control spacing around individual views using padding | 0.5 | none | 
| 5 | How to provide relative sizes using GeometryReader, How to place content outside the safe area | 1 | none |

Total hours: 4

Reflection: 
* Many of the things explained in these lessons were already covered in class - such as spacing, which I actually struggled with at first, as I used padding that was not responsive to different device sizes.
* Making SF Symbols draw themselves and animating SF Symbols was interesting, as I want to implement this functionality into my final project.

**homework08 (30/10/2026)**

week 8 app -- [Emotional Gallery](https://github.com/am13870/molab-2026-ima-amina/tree/main/week08/homework08/homework09)
* After testing the FaceMeshUI project in class, I decided to build on it for my homework, working with a face filter-like effect. I thought of adding photos to the view in a meaningful way, and came up with an idea of an "emotional gallery".
* The app tracks one of three emotions - happy, sad, and surprised. Depending on which emotion is detected, a different slideshow of 3 photos is shown, each associated with the displayed emotion. I chose photos from my own gallery, and the associations are rather personal, so they may not evoke the same emotions in every user: happy features artworks, sad - lonely pairs of objects, surprised - food dropped on the floor.
* I used FaceMeshUI code sample as the basis for this app. The most challenging part was to add the photo slideshow to the forehead, as I was struggling with making the pictures appear. Attaching it was easy - I made it as a child of the face node, so it moved with the head. But the rectangle was invisible at first, and then the photo never changed once it did show. The issue was that the image was set as an optional, and while the face node did not exist that line never read the tracker. Reading the emotion and image name into two constants fixed this, because now they are evaluated whether the node exists or no.

Resources used:
* Apple Developer - tracking and visualising faces https://developer.apple.com/documentation/arkit/tracking-and-visualizing-faces
* Apple Developer - ARSCNFaceGeometry https://developer.apple.com/documentation/arkit/arscnfacegeometry
* Apple Developer - SCNNode (deprecated) https://developer.apple.com/documentation/scenekit/scnnode
* WWDC Talk - Face Tracking https://developer.apple.com/videos/play/tech-talks/601/

**final project brainstorming**
* WWDC Audio and Music section https://developer.apple.com/documentation/samplecode/
* I explored several apps from this section, looking for something that can be implemented in my final project - such as custom audio effects, adding haptics to imitate synthesiser button tactile interaction, encoding and decoding audio files, and using voice processing. Below are links to the helpful projects:
* https://developer.apple.com/documentation/avfaudio/creating-custom-audio-effects
* https://developer.apple.com/documentation/audiotoolbox/encoding-and-decoding-audio
* https://developer.apple.com/documentation/corehaptics/playing-haptics-on-game-controllers
* https://developer.apple.com/documentation/avfaudio/using-voice-processing

# week 09

**practice09**

"Make It So: SwiftUI and Firebase"

Chapters: 1-6

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 1 | Building a Simple UI | 1 | none |
| 2 | Building Reusable UI Components | 1 | none |
| 3 | Connecting Your App to Firebase | 1 | none |
| 4 | Storing Data in the Cloud | 1 | none | 
| 5 | Dependency Injection, Authenticating Users | 2 | none |

Total hours: 6

Reflection: 
* This week I had been learning about the Firebase and Xcode link, which was challenging to set up. Connecting Your App to Firebase was very helpful for this.
* The last two chapters, Dependency Injection, Authenticating Users, took long to go through, but they were also the most helpful for this week's project.


**homework09 (06/11/2026)**

week 9 app -- [Song Wall](https://github.com/am13870/molab-2026-ima-amina/tree/main/week09/homework09)
* This app has two pages - sign in/sign up, for the users to authenticate themselves; and song wall itself, where users can type and add the song they last listened to and check what other people added. Each entry has a coloured music note symbol next to it.
* AnonLobbyCloud sample code from class was used as the main reference. SongsStore is UsersStore, but fields were renamed: computed collectionRef, removing the old listener before adding a new one, addSnapshotListener block written using compactMap.
* SongModel combines UserModel and ChipModel, timeAlgo was also copied from UserListView.
* Email and password accounts were added instead of anonymous users.
* The main challenge was to connect Firebase, as it involved a lot of research of step-by-step instructions on how to connect it to Xcode, and then troubleshooting in Xcode itself (I could not change bundle identifier from the default one, which led to difficulties with connecting to the proper Firebase project).

<img width="201" height="437" alt="IMG_1189" src="https://github.com/user-attachments/assets/f7dd2cb0-b403-4ab0-97eb-cc1fcb812b97" /> <img width="201" height="437" alt="IMG_1190" src="https://github.com/user-attachments/assets/6f786dd7-810d-48aa-b6ae-e30c54b1596a" />

Sign in / sign up form, starting screen

<img width="201" height="437" alt="IMG_1191" src="https://github.com/user-attachments/assets/b7b0c349-ef50-4d9c-b880-c5cb39e07924" />

Wall of songs added by different accounts


References:
* [MakeItSo tutorial](https://peterfriese.github.io/MakeItSo/tutorials/makeitso/)
* [Add Firebase to your Apple project](https://firebase.google.com/docs/ios/setup)
* class repo molab-itp/09-MakeItSo


**final project proposal**
* Concept: "Pocket DJ" mobile app that allows you to sample urban sounds on the go and mix them into musical compositions later.
* Problem: The city is full of sounds that get overlooked easily, but appear curious and melodic when you pay attention: crosswalk signals, turn signals in idling cars, escalators, train wheels on subway, revolving doors, reversing trucks... All of these can be recorded and collected, and then combined into an audio track that documents soundscape of your journey in the city. The issue is that there is no simple way to record, categorise, and modify them into a track - the standard voice note app is not made for sound mixing, and importing files into a separate app feels too complicated for beginners.
* Users: Beginner musicians curious about recording samples on the go. 
* How I will build this: I will build on the Good Night Notes and Sleep Timer pages from my previous homework apps. The audio recorder sample will save each sample as a file in the Documents folder, sorted by category with a Picker and shown in a list with playback and swipe-to-delete. For mixing I will be referring to WWDC Audio and Music projects and move to AVAudioEngine, which can layer samples into loops and add effects like pitch shift, reverb, and delay. I will build it in stages, with an OP-1 inspired interface: a few bold controls on one compact screen.
* Inspiration: OP-1 synthesiser by Teenage Engineering.
* Helpful resources: All links from previous "final project brainstorming" sections. The most important references would be the WWDC sample projects from Audio and Music section.


# week 10

**homework10 (13/11/2026)**

**final project proposal - updates**

* General idea of the app stays the same. After presenting it to the whole class last week and getting feedback from peers, I decided to emphasise that Pocket DJ's target audience are beginner musicians. Experienced sound mixers are not afraid of switching between platforms - in contrast, they have an established workflow for recording samples in one app and editing in another.
* Considering that this is an entry-level application, I will need to go through rounds of user testing on both experiences and amateur musicians. Two kinds of user groups will provide different feedback, which will let me approach potential issues and bugs from different sides.


**app research**
* Koala Sampler: a pocket sampler used to record anything with the phone’s mic, then use those samples to build beats, add effects, and make a track. It is a beat-making tool built around pads and a sequencer, not collecting sounds. Users have been asking for easier ways to tell samples apart, like colours, emojis, or pictures, because rows of waveforms are hard to read, especially for beginners - this is what I will implement into my app.
<img width="160" height="350" alt="image" src="https://github.com/user-attachments/assets/d40c8726-cc90-4c7f-a4bc-2900c2cad7f9" />

* Field Scaper: a field recorder with several ways to capture environmental sound and a sample editor for cutting and splitting recordings. Users can apply presets to turn recordings into looped textures. It is an older app aimed at experimental design, and it is not beginner-friendly - my goal is to develop a simplified version of this.
<img width="160" height="350" alt="image" src="https://github.com/user-attachments/assets/d90b0c3a-f01c-4d14-b4d7-db013efff0ce" />




**weekly work plan**

**week1: November 9-15; proposal and setup**
* Finish the proposal, collect references. I will go through the WWDC Audio and Music samples and the AudioKit Cookbook again to pick a mixing approach: plain AVAudioEngine, or AudioKit if it turns out simpler.
* Sketch the OP-1-style interface on paper: a record screen, a sample library, and a mixer, each with a few bold controls.
* Set up the Xcode project. Copy AudioRecorder, AudioPlayer, and the Recording struct over from Good Night Notes, and add the microphone permission in the target’s Info tab.
* Record 5–10 test sounds around the city to work with in the coming weeks.

**week2: November 16-22; recorder and sample library**
* Build the record screen: a big record button, a name field, a category Picker (Traffic, Transit, Buildings, Machines, Custom).
* Save the category in the file name (e.g. Transit_Q-train.m4a), the same principle as in Good Night Notes, so no separate database is needed.
* Build the library: a List filtered by category, with play/stop buttons and swipe-to-delete.
* Test using my phone outside, and fix the audio session so that playback is not quiet after recording.

**week3: November 23-29; mixer, effects, export**
* Set up AVAudioEngine with three track slots, each an AVAudioPlayerNode that loops a sample from the library. Give each track a volume slider and a mute button, plus one play/stop control for the whole mix.
* Add pitch shift, reverb, and delay to each track. If the engine gets stuck, fall back to the matching AudioKit Cookbook example.
* Export the finished mix as an audio file saved next to the samples, so it can be played back and shared.
* Design custom UI on Illustrator: bold colours, big round controls. Add haptic taps.

**week4: November 30 - December 4; test and present**
* Do user testing with other people, collect feedback, fix bugs.
* Record a new set of city sounds and make one demo track from them.
* Create a presentation deck.


# week 11

**homework11 (20/11/2026)**

**final project - progress**

[First prototype](https://github.com/am13870/molab-2026-ima-amina/tree/main/week11)
* This week I assembled three pages of the app: Home Screen, Record, and Library. All of them are based on my Music to Sleep app from previous weeks, which has similar functionality (at this stage of PocketDJ development).
* Home Screen features title of the app, count of samples recorded, a sound wave symbol, and two buttons - Record and Library, each with a relevant emoji.
* Record page allows you to choose a category, name the sample, and record it. There is a timer that shows how long the recording is. After brief user testing I realised that I should add some visual proof that the recording is saved after you stop. In this version the name field clears up, but a friend who tested the app was unsure if the recording was saved properly and not just deleted. Next update will include an animation or a text acknowledgement that the sample had been successfully added to the library.
* Each file name includes its category and a title that the user typed into the field. If no title was added, the recording time is used to make sure that there are no duplicate file names.
* Next version of the app will also include an opportunity to make a custom category, in case if none of the pre-determined ones (traffic, transit, buildings, machines) fit the user's intention.
* Library page hosts all recorded samples, displayed as a full list or sorted into categories, in chronological order (from the newest to the oldest). I believe this page will remain as it is now in terms of functionality, since it already does its job. Next update will be UI-focused.

# week 12

**homework12 (4/12/2026)**

**final project - progress**

[Second prototype](https://github.com/am13870/molab-2026-ima-amina/tree/main/week12)

* Over the past two weeks I have been actively working on the full functional prototype of the app. My goal was to finish building it to the point at which it can be tested by other students in class, after which I would refine UX and implement custom UI.
* I developed my own visual language for the app: for the whole semester I wanted to do something unconventional and less Apple-like, so for my final project I designed custom graphics. So far I have created the Home Screen illustration and wireframes for each page, designed using Adobe Illustrator.

<img width="180" height="390" alt="Screenshot 2026-12-03 at 22 38 51" src="https://github.com/user-attachments/assets/aaedc858-1a1e-4133-8c02-484422f28daf" />

* I completed the Record page and built the main new feature of the app - the Mixer. It is accessible via the Home Screen, there is a new button for it.
* Record page now has 3 built-in categories (vehicles, machines, nature) instead of the original four (vehicles, buildings, traffic, machines). They are shown as large coloured tiles in the middle of the screen. "Add yours" tile was added to the let the user create a custom category with any name and an icon from a preset list. Custom categories can be removed by pressing and holding the tile.
* Following last week's user testing, a green note now appears at the top of the Record page after you stop recording, confirming the sample was saved. It disappears after 2 seconds. The timer also now resets to zero as soon as the current recording stops instead of when the new one starts.
* Library page stayed the same in terms of functionality, but each sample now has an icon in its category's colour, matching the Record page and the Mixer.
* Mixer page has two tabs: pads and songs. On the first tab the user fills a grid with their samples, each pad showing its category icon and colour, which addresses a problem I found in reviews of Koala Sampler: samples shown as sound waves are hard to tell apart. A sample can only be added to the grid once, and only one sound plays at a time while setting up the pads.
* Each pad has four effects: volume, speed, radio ,and reverb. I first tried pitch and echo, but they sounded too similar to each other, so I replaced pitch with speed (which works like a record player). I then tried a muffle effect, which made the sound almost disappear, so I replaced it with radio, which makes a sample sound like it is coming from an old radio.
* On the Song tab the user chooses a song length, which is split into four parts. Tapping a cell decides which sounds play in which part. A wand button automatically creates a build-up structure, where sounds join one by one and drop out near the end, and an eraser button clears the grid. I first planned preset moods for this tab, but they sounded too similar, so I replaced them with this arrangement, which gives beginners a song structure to start from.
* The finished song can be saved as an audio file and shared from the phone. The mixer is built on Apple's AVAudioEngine and follows the Audio and Music sample code, as well as the AudioKit Cookbook drum pads for the grid.

**Questions for user testing in class**
1. Was there a moment when you did not know what to do next? If yes, where?
2. After you pressed save on the song, where do you think the file went and how would you get it off your phone?
3. Which of the four effects (volume, speed, radio, reverb) did you actually use? Could you tell how the sound was changed?
4. Did the wand button give you an arrangement you liked, or did you change it after? If you did, how?
5. What is one thing that would make you open this app again on your way home from class?


# week 13

**homework13 (11/12/2026)**

**final project**

[Pocket DJ](https://github.com/am13870/molab-2026-ima-amina/tree/main/week13)

<img width="634" height="604" alt="Screenshot 2026-12-11 at 09 37 00" src="https://github.com/user-attachments/assets/ea4050ad-48df-4f74-8b36-c8e37390e681" />

* This week I finished the app’s UI, so every page now matches the Home Screen I designed in Illustrator. The Home Screen uses my illustration as a background image that is zoomed to fill any iPhone screen. The record button in the pocket is a separate image that scales by the same amount as the background, so it always stays centered on the drawing. Library and Mixer are pill-shaped buttons at the bottom of the screen.
* All other pages share one style: light grey background, Helvetica Neue for all text, thin black outlines, pill and circle shapes for buttons and controls. The colours come from a limited palette of seven colours from the illustration (pink, denim, sky blue, red, yellow, grey and brown), saved in Assets so that every page uses exactly the same shades. The app is also locked to light mode to make the colours stay as designed.
* To keep consistent I created two reusable button styles: a pill and a circle, each with a black outline and a fill colour I can choose. They are used for every button in the app, and they shrink slightly when pressed. Apple’s segmented controls (the Pads/Song tabs, song length, and the library filter) cannot be restyled, so I replaced them with rows of pill buttons where the selected one is filled with colour.
* Each category now uses a colour from the palette, and text and icons are black on every colour, so everything stays readable. On the Record page, the chosen category tile is filled with its colour and has a thicker outline. The “saved” note is now a white pill with a black outline instead of a green one.
* On the Mixer page pads are always filled with their category colour. The selected pad gets a thicker outline, and a playing pad gets the thickest one, so you can see what is playing at a glance. The same idea is used on the Song tab, where the part of the song that is playing right now is outlined.
* Following professor’s comments from the in-class demonstration, I added a way to rename samples in the Library. Swiping a sample from the left shows a rename button, which opens a pop-up with the current name ready to edit, while swiping from the right still deletes. The name is part of the file name, so renaming a sample renames its file, keeping the category. Empty names, names containing “/”, and names already used in the same category are not accepted. If a renamed sample is already on a mixer pad, the pad is updated, too, so it shows the new name and the sample cannot be added to the grid twice.
* Before the final presentation from the phone I added the microphone permission and an app icon. I have been regularly using the app myself, extending the collection of samples and trying different soundscape combinations. A few of my friends shared that they had been thinking about purchasing a portable sound mixer, but did not want to spend their money on it, so they installed my app (built from my laptop for now) and are using it regularly, too. I am considering getting an Apple Developer account and publishing it on AppStore in the future.

<br>

**Code references**

_**Apple Developer: sample code and articles**_
* [Building an audio sequencer to arrange and play clips](https://developer.apple.com/documentation/avfaudio/building-an-audio-sequencer-to-arrange-and-play-clips)
* [AVAEMixerSample (README)](https://developer-mdn.apple.com/library/archive/samplecode/AVAEMixerSample/Listings/README_md.html)
* [Performing offline audio processing](https://developer.apple.com/documentation/avfaudio/performing-offline-audio-processing)

_**Apple Developer: audio documentation**_
* [AVAudioEngine](https://developer.apple.com/documentation/avfaudio/avaudioengine)
* [AVAudioPlayerNode](https://developer.apple.com/documentation/avfaudio/avaudioplayernode)
* [AVAudioUnitVarispeed](https://developer.apple.com/documentation/avfaudio/avaudiounitvarispeed)
* [AVAudioUnitDistortion](https://developer.apple.com/documentation/avfaudio/avaudiounitdistortion)
* [AVAudioUnitDistortion: wetDryMix](https://developer.apple.com/documentation/avfaudio/avaudiounitdistortion/wetdrymix)

_**Apple Developer: SwiftUI and system documentation**_
* [ButtonStyle](https://developer.apple.com/documentation/swiftui/buttonstyle)
* [contextMenu(menuItems:)](https://developer.apple.com/documentation/swiftui/view/contextmenu(menuitems:))
* [swipeActions(edge:allowsFullSwipe:content:)](https://developer.apple.com/documentation/swiftui/view/swipeactions(edge:allowsfullswipe:content:))
* [sheet(isPresented:onDismiss:content:)](https://developer.apple.com/documentation/swiftui/view/sheet(ispresented:ondismiss:content:))
* [presentationDetents(_:)](https://developer.apple.com/documentation/swiftui/view/presentationdetents(_:))
* [dismiss](https://developer.apple.com/documentation/swiftui/environmentvalues/dismiss)
* [ToolbarItemPlacement](https://developer.apple.com/documentation/swiftui/toolbaritemplacement)
* [trim(from:to:)](https://developer.apple.com/documentation/swiftui/shape/trim(from:to:))
* [ShareLink](https://developer.apple.com/documentation/swiftui/sharelink)
* [asyncAfter(deadline:execute:)](https://developer.apple.com/documentation/dispatch/dispatchqueue/asyncafter(deadline:execute:))

_**Apple Developer Forum**_
* [Renaming a UIDocument in iCloud](https://developer.apple.com/forums/thread/88695)

_**AudioKit Cookbook**_
* [Drums.swift](https://github.com/AudioKit/Cookbook/blob/main/Cookbook/CookbookCommon/Sources/CookbookCommon/Recipes/MiniApps/Drums.swift)
* [Reverb.swift](https://github.com/AudioKit/Cookbook/blob/main/Cookbook/CookbookCommon/Sources/CookbookCommon/Recipes/Reverbs/Reverb.swift)

_**Class materials**_
* VoiceRecorder sample
* The class audio sample

<br>

**Process screenshots**

<img width="193" height="385" alt="Screenshot 2026-12-02 at 10 38 29" src="https://github.com/user-attachments/assets/7d6cc881-d0b8-4cf6-ab86-1e8555dca557" />

_First version of the Home Screen_

<br>

<img width="193" height="385" alt="Screenshot 2026-12-02 at 10 38 40" src="https://github.com/user-attachments/assets/f3b735f0-cab2-4a30-a218-f33ef9407792" />

_First version of the Record page_

<br>

<img width="193" height="385" alt="Screenshot 2026-12-02 at 10 39 03" src="https://github.com/user-attachments/assets/d6207ad4-0ba5-402e-a394-1602150d8015" />

_First version of the Library page_

<br>

<img width="193" height="385" alt="Screenshot 2026-12-02 at 10 39 49" src="https://github.com/user-attachments/assets/c51dc02d-4118-4135-b879-601f69e4cfb8" />

_First version of the Pads_


<br>
<img width="193" height="385" alt="Screenshot 2026-12-02 at 11 05 08" src="https://github.com/user-attachments/assets/8330846e-102b-41f9-aca5-f1a7f80473ba" />

_First version of the Song_

<br>

<img width="193" height="385" alt="Screenshot 2026-12-02 at 11 05 25" src="https://github.com/user-attachments/assets/23a8464c-cea6-4083-8303-18ed4c8da545" />

_Song export_
<br>


<img width="193" height="385" alt="Screenshot 2026-12-02 at 10 38 52" src="https://github.com/user-attachments/assets/95cf1971-f228-482f-9c8e-180b3a3e4331" />

_Updated Record page - custom categories_

<br>

<img width="193" height="385" alt="Screenshot 2026-12-02 at 10 39 13" src="https://github.com/user-attachments/assets/3c80ceb5-94c3-46d7-855a-d195e0b14fb2" />

_Updated Pads (empty)_

<br>

<img width="193" height="385" alt="Screenshot 2026-12-02 at 10 39 21" src="https://github.com/user-attachments/assets/f362fc2f-0ffc-43a8-9190-904f76940d1f" />

_Filling Pads_

<br>

<img width="193" height="385" alt="Screenshot 2026-12-02 at 10 39 34" src="https://github.com/user-attachments/assets/bdf37922-0f71-4d8f-bfa2-e6012f43d20d" />

_Pads filled_

<br>

<img width="400" height="256" alt="Screenshot 2026-12-02 at 11 33 28" src="https://github.com/user-attachments/assets/0140bde3-f459-4274-806e-f6e22b10b2e3" />
<img width="400" height="256" alt="Screenshot 2026-12-02 at 12 03 19" src="https://github.com/user-attachments/assets/fa5bc88e-5dfe-49f0-ab3e-c124769e0b69" />

_Designing the Home Screen illustration_

<br>

<img width="193" height="385" alt="Screenshot 2026-12-02 at 12 05 20" src="https://github.com/user-attachments/assets/f187ff54-ef87-42b7-86ec-3697a693dae3" />
<img width="193" height="385" alt="Screenshot 2026-12-02 at 12 04 17" src="https://github.com/user-attachments/assets/bebe46bd-77ab-4bf2-b33e-ae437123618d" />
<img width="193" height="385" alt="Screenshot 2026-12-02 at 12 04 03" src="https://github.com/user-attachments/assets/473335c6-d6e3-4650-8b12-158c1908400f" />
<img width="193" height="385" alt="Screenshot 2026-12-02 at 12 24 42" src="https://github.com/user-attachments/assets/29cfc91c-7f50-4602-8ddb-9212bcaa2529" />

_Home Screen layout options_






