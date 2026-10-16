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

Chapters: 

| Day | Topic | Hours | Issues / errors |
| --- | --- | --- | --- |
| 1 |  |  | none |
| 2 |  |  | none |
| 3 |  |  | none |
| 4 |  |  | none |
| 5 |  |  | none |

Total hours: 4

Reflection: 

**homework06 (16/10/2026)**

week 6 app -- [Jukebox App]()

**final project brainstorming**



**Midterm checklist**
  - [] weekly description of homework progress/challenges in your wiki page
  - [] added jht9629-nyu as collab on your repo
  - [] uploaded at least one photo in MoGallery TestFlight App
  - [] able to build and run example apps own iPhone
  - [] installed Xcode 27
  - [] watched at least one WWDC video

