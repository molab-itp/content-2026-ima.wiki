## Week 01 Progress
* Resource: [W3Schools Swift Strings](https://www.w3schools.com/swift/swift_strings.asp)](https://www.w3schools.com/swift/swift_strings.asp)
* Progress: Went over the Swift Basics section and parts of Swift Types and Functions, approximately equivalent to the topics from Days 1–7 of 100 Days of SwiftUI.
* Time spent: 4 hours
* Project:  [week 01 playground](https://github.com/Joyful-coder-x/molab-2026-ima-joyce/tree/main/Week01)
* Testing: Tested using Swift Playground on iPad and the Swift compiler in Mac Terminal.
* Issues:
  1. I copy the set up for playground from the example code, I will come back the try to set up folder from scratch when I have computer set up.
  2. I did not take into account the different sizes of the symbols used, and I think it may require a more advanced function.


## Week 02 Progress

* Resource: [W3Schools Swift Strings](https://www.w3schools.com/swift/swift_strings.asp)](https://www.w3schools.com/swift/swift_strings.asp)
* Progress: scan through the rest of 8-14 topic, but didn't get time to practice any. finally figured out mac and have it fully setup.
* Time spent: 10 hours (mostly computer setup)
* Project: [week 02](https://github.com/Joyful-coder-x/molab-2026-ima-joyce/tree/main/Week%2002%20UIRender)
* Testing: running simulation on playground, seeing if the vision word 
* Issues:
I think the way I'm going git repo is wrong? I used AI + terminal commend to redirect the folder to right repo, and I will need to go back and practice the right way. 

## Week 03 Progress

* Resource: [W3Schools Swift Strings](https://www.w3schools.com/swift/swift_strings.asp)](https://www.w3schools.com/swift/swift_strings.asp)
* Progress: used almost like dictionary for things I'm not sure. Also I used AI for suggesting better coding option aften I code my self.
* Time spent: 5 hours
* Project: [week 03 multi View ](https://github.com/Joyful-coder-x/molab-2026-ima-joyce/tree/main/Week%2003%20multi%20View/ima-week03-HW)
* Testing: running simulation on simulator, seeing if the vision work
* Issues:
my folder seems to have some extra layer/unnessary files I need to look into. 

## Week 04 Progress

* Resource: [W3Schools Swift Strings](https://www.w3schools.com/swift/swift_strings.asp)](https://www.w3schools.com/swift/swift_strings.asp)
* Progress: just play around with things I learned to get more fluent 
* Time spent: 6 hours
* Project: [week 04 sound and time ](https://github.com/Joyful-coder-x/molab-2026-ima-joyce/tree/main/Week%2004%20time%2Bsound/ima-week04-HW/ima-week04-HW)
* Testing: running simulation on simulator, seeing if the vision work
* Issues:
I didn't realize simulator can added stop point, and throught my code was breaking for an hour...

## Week 05 Progress

* Resource: [Creating an Interactive Gravity Ball Animation in SwiftUI with CoreMotion](https://suryadevsingh24032000.medium.com/creating-an-interactive-gravity-ball-animation-in-swiftui-with-coremotion-f918cfe1eb09) and abit from [05-BubbleLevel](https://github.com/molab-itp/05-BubbleLevel)
* Progress: Used an online tutorial to learn how to move a ball using the phone's motion sensors.
* Time spent: 3hr
* Project: [week 05 Fall game](https://github.com/Joyful-coder-x/molab-2026-ima-joyce/tree/main/Week%2005%20paint%20game)
* Testing: run game on my phone
* Issues:
  went pretty smooth 

### Week 06 Progress

- **Resource:** [[06-ImageEditDemoJSON](https://github.com/molab-itp/06-ImageEditDemoJSON)](https://github.com/molab-itp/06-ImageEditDemoJSON), W3Schools Swift, and [Core Animation Basics](https://www.youtube.com/watch?v=93bfh3GK79s)
- **Progress:** Worked on saving game results with Codable and JSON. Adapted my Week 02 light artwork into an app by separating point generation from drawing. Used AI to look at week 05 and try to use it to suggest other way I can write similar feature. 
- **Time spent:** 6hr 
- **Project:** Week 06 data storage and light artwork
- **Testing:** running in simulator 
- **Issues:** during class, professor's simulator have an seem to have an extra clicking feature that I don't remember writing about and I don't have this feature on my end, I may want to look into this.


## Week 07 Progress

* Resource: [07-Instafilter](https://github.com/molab-itp/07-Instafilter), [What’s new in the Photos picker — WWDC22](https://developer.apple.com/videos/play/wwdc2022/10023/), and Apple documentation for CGContext and reading pixel data.
* Progress: Adapted the teacher’s Instafilter example to import photos. Watched WWDC22 to understand how PhotosPicker selects and loads photos. Added Original, Sepia, and Black & White options, followed by pixelation with a slider to control the number of columns. Used my Week 02 drawing skills to draw colored blocks. Used AI to help write and explain the code, especially reading pixel colors.
* Time spent: 5hr + 2hr exploring for final project 
* Project: [Week 07 Photo Editor game](https://github.com/Joyful-coder-x/molab-2026-ima-joyce/tree/main/week%2007%20photo%20edit)
* Testing: test on simulator
* Issues: I understood how to calculate the grid and draw rectangles, but did not know how to read the color at each cell’s center. used AI (chat 6.1 sol) to suggest for finding Apple documentation I should looked at for my need. 


## Week 08 Progress

**Resources:**

- [[Teacher: 07-FaceMeshUI]](https://github.com/molab-itp/07-FaceMeshUI)
- [[Teacher: 08-CameraRecorder]](https://github.com/molab-itp/08-CameraRecorder)
- [[Apple: Tracking and visualizing faces]](https://developer.apple.com/documentation/arkit/tracking-and-visualizing-faces)

**Project:** Emoji Face Mask + Camera Recorder Practice

### Progress

My goal is to create an emoji mask that follows my face, changes with my expression, and can be recorded as a video. I divided this into two separate exercises in my Game Room app.

For the emoji mask, I based the code on the teacher’s FaceMeshUI example. I kept the face tracking and smile/blink detection. I referenced Apple’s sample to understand how virtual content follows a face anchor. The changes replace the blue wireframe with an emoji image on a plane:
- Neutral → 😐
- Smiling → 😄
- Both eyes closed → 😴
I reused `UIGraphicsImageRenderer` from my earlier projects to create the emoji images.
For recording, I adapted the teacher’s CameraRecorder example. I focused on the parts related to my goal: opening the camera, starting and stopping recording, writing video frames, and saving the finished video to Photos. The recording exercise currently records ordinary camera video separately from the AR mask.
### Time: 5hr +2hr fighting with AI
### Problems

The two examples do not connect directly. FaceMeshUI uses an ARKit session, while CameraRecorder uses an AVFoundation capture session. Replacing the recorder’s preview with the AR view would not automatically change the video frames being saved.
I added a commented-out connection sketch explaining this problem. It records my proposed approach and expected issues, rather than a tested integration. I do not yet understand how to send the rendered camera-and-emoji image into the video writer.

### Testing
checked it's proformence on my phone

**Week 09 - use AI to translate android app to swift**

Progress: I used AI to help convert my Android English-learning game from Kotlin to Swift and SwiftUI. I ran and tested the iOS version to check its main features. My goal was to keep the original game structure while adapting the interface for iPhone.

Problems: The migration required changes to the interface, navigation, and data handling. These parts could not be translated directly between platforms.



**Week 10 — Final Project Progress Report**

This week, I developed two possible directions for my Swift final project: **Curio** and **Exercising Companion**. I created separate GitHub repositories, organized their proposals, and wrote individual work plans. I also documented my AI-assisted design discussions, preserving my original inputs and summarizing the feedback.

**Progress**

- **[[Curio](https://github.com/Joyful-coder-x/Curio_2026_swift_moblie)](https://github.com/Joyful-coder-x/Curio_2026_swift_moblie)** is a photo-sharing app about noticing small things in everyday life. Users send photo invitations, receive photo replies as letters, and keep a shared journal. I explored names and created a visual mockup of the main flow. It is currently a static mockup, not a working app.
- **[[Exercising Companion](https://github.com/Joyful-coder-x/exercise_companion_2026_swift_moblie)](https://github.com/Joyful-coder-x/exercise_companion_2026_swift_moblie)** is a mobile companion that suggests short movement breaks based on the user’s setting and available time. I completed English and Chinese proposals and researched how the character could appear outside the app.
- For Exercising Companion, I narrowed the first technical test to a small ball with two eyes, random movement, Picture in Picture, and Live Activity presentations in Dynamic Island and on the Lock Screen.

**Problems**

The main technical limitation is cross-app display on iOS. Public APIs do not support a transparent character freely moving over other apps. Picture in Picture provides a system-managed video window, while Dynamic Island and Lock Screen presentations have animation and lifecycle restrictions. I still need to test these approaches on a physical device.

Neither project has a runnable iOS prototype yet.

**Plans**

Before Friday, **November 20**, I will build and test two small feasibility prototypes in parallel:

- **Curio:** test the photo invitation → reply → shared journal flow.
- **Exercising Companion:** test character animation, Picture in Picture, and Live Activities.

I will ask classmates and the professor for feedback and select one project on Friday. For the selected project, I aim to complete a usable prototype before November 27, then spend two weeks testing and refining it. Final presentation materials should be ready before December 18, with completion around December 20.

**Questions**

- Does Curio’s shared journal make people want to participate and revisit their exchanges?
- Does the exercise companion feel encouraging or distracting?
- Do PiP or Dynamic Island provide enough presence to support the companion idea?
- Which project offers the strongest experience within the remaining time?


## Week 11 — Final Project Progress Report

This week, I chose **Curio** as my final project. I tested real-time Picture in Picture for Exercising Companion, but the floating window got in the way when I used other apps. I decided to focus on Curio and turned last week’s static mockup into a working SwiftUI simulator prototype. [[Curio on GitHub](https://github.com/Joyful-coder-x/Curio_2026_swift_moblie)](https://github.com/Joyful-coder-x/Curio_2026_swift_moblie)

### Progress

- I built a two-column Discover feed where each photo invitation looks like one Polaroid. For example, “Find something yellow” starts with one photo. As people reply, their photos form a collage inside the same frame, with the original prompt underneath.
- I added photo selection, square cropping, and a preview before posting. A thread has room for nine people, including its creator. For testing, I shortened its lifetime from 12 hours to 10 minutes so I can see it become a journal during one class demo.
- I set up ten local test accounts with different roles. In the simulator, I verified that Rea could join a thread and read a message Eli had posted before she joined. Switching to Jun let me see how the same app feels to someone returning to a saved journal. [[Simulator screenshots and test notes](https://github.com/Joyful-coder-x/Curio_2026_swift_moblie/blob/87bb41f/prototype/round1/cuiro%20round1/docs/ai-dialogue/Curio_Progress_Dialogue.md)](https://github.com/Joyful-coder-x/Curio_2026_swift_moblie/blob/87bb41f/prototype/round1/cuiro%20round1/docs/ai-dialogue/Curio_Progress_Dialogue.md)

### Problems

The accounts share data inside one running simulator. Two classmates on separate phones still cannot exchange photos, and restarting the app loses new posts. Private invitations also need access checks. In the thread view, photos and messages appear in separate sections, which makes it hard to tell which photo someone is responding to.

### Plans

Before Friday, November 27, my goal is to connect one complete exchange to Firebase: Maya posts an invitation on one device, Rea replies with a photo on another, and both can reopen the thread after restarting the app. I also plan to put photo arrivals and messages into one timeline, then ask two classmates to try the flow without instructions.

### Questions

- When a four-photo collage looks complete but says **4/9**, do people realize they can still join?
- When someone opens a saved journal, what do they look for first—their own photo, the other contributors, or the conversation?