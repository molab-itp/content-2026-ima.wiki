## WEEK 1:

Documentations of learning and patterns generator

### PART ONE: Documentations of learning

On the first week, I spent approximately 25-30 minutes per day. I've learned all the way up to functions and return values. Since I already know how to program, this is just a review and a way of getting familiar with Swift. I've noticed some similarities between Swift and JavaScript; namely, that the declarations do not specify types, which is pretty convenient. Swift has a more unique way of declaring loops, specifically, for loops. I think Swift does a very good job communicating visually with the programmer.

### PART TWO: Patterns generator

link: https://github.com/jiruiryanhan/molab-2026-ima-jrhan/blob/main/week1/Week1-Playground.playground/Contents.swift

## WEEK 2:

Documentations of learning

this week i went through the day 8–14 swift tutorials, learning more about functions, closures, structs, classes and optionals. some parts feels similar to JavaScript, but protocols and optionals are still a bit confusing for me. i also made a random color grid in playground, it helped me practice loops and using random values.

## WEEK 3:

i practiced using foreach to create repeated views, @State to keep values used by the interface, and `Image(systemName:)` to display SF Symbols. i used these in my random symbol grid. foreach in a swiftui view is different from a regular for loop, which is something i want to understand better.

## WEEK 4:

Documentations of learning

concepts I worked with:
- button actions: running code when a button is tapped
- stacks: arranging the controls on screen
- images as button labels

i applied these to the four audio buttons. 
the playback itself came from the class example, rather than the SwiftUI tutorial.

## WEEK 6:
 practiced saving simple values with @AppStorage. unlike a temporary @State value, these counts stay saved between app launches. I used it for the generate count and each audio button count.

## WEEK 7:

Documentations of learning

this week i worked with photospicker and core image filters through the example. I connected four audio buttons to different filters and used a slider with a binding to adjust the effect. still trying to understand better: guard let, try? and await in the image-loading function. i kept that function from the template. 

## week 8
- progress: added four filters and sounds to the camera app. original resets both.
- problems/questions: how do i check if the sound and filter are in sync?
- plans: test them together.

## week 9
made a study status app with molobby. switching between working and on a break worked.
the next step is to test with two accounts and restart the app.

## final project proposal
- i want to make a realtime multiplayer tug-of-war game using phone tilt.
- two players tilt their phones to pull a rope on screen.
- first i'll test the tilt, then try sharing it between phones.
- im still figuring out sensitivity and delay. havent built it yet.

## week 10

project folder: [Week10](https://github.com/jiruiryanhan/molab-2026-ima-jrhan/tree/main/Week10)

### final project proposal: tilt tug-of-war

### idea

i want to make a realtime multiplayer tug-of-war game for two iphones. each player tilts their phone to pull a shared rope toward their side. the first player to pull the middle marker past their goal wins. i want it to feel like a small physical game people can play together, without shaking the phone hard.

### basic version

- two players join the same game and choose opposite sides.
- both players hold their phones comfortably and set a neutral position before starting.
- tilting away from neutral adds pulling strength, with a limit so extreme angles do not give an advantage.
- both screens show the same rope position, a start state and a winner.
- a restart button begins another round.

first i'll test the tilt on one phone, then connect two phones. i plan to start from the class molobby/firebase example for the shared session and use the phone's motion data for input. the exact syncing method still needs testing. no matchmaking, chat or more than two players for the first version.

### week by week plan

- week 11, nov 13: discuss the proposal with a classmate. make a simple local rope screen and test the tilt input on an iphone. check neutral position and sensitivity.
- week 12, nov 20: connect two phones to one game. share each player's input and check that both screens agree on the rope position. add start, win and restart states.
- nov 27, thanksgiving break: leave time for catching up and fixing delay or connection problems. no regular class is listed this week.
- week 13, dec 4: playtest with two people. tune the pulling strength, fix confusing controls, and check what happens if someone disconnects or restarts.
- week 14, dec 11: finish the small version, record a short demo, and prepare the final presentation and documentation.

### week 10 update

- progress: chose the two-player tilt tug-of-war idea, expanded the proposal, made this folder and added a weekly plan. in week 9 i worked with the molobby study-status example; the tug-of-war game itself is not built yet.
- problems: i still need to test phone tilt sensitivity, network delay and how to keep the rope position consistent on both phones.
- plans: start with local tilt and rope movement, then test the shared game on two phones.
- questions: should one phone calculate the rope position for both players? is the class firebase setup suitable for this kind of frequent input? how often should the phones send updates?

### peer feedback

pending. i will discuss the proposal with a classmate and add the actual feedback and any changes afterward.

### sources and assistance

- [week 10 requirements](https://github.com/molab-itp/content-2026-ima/blob/main/weeks/10_multi.md#homework-week10)
- [course schedule](https://github.com/molab-itp/content-2026-ima#time--location--dates)
- [class molobby example](https://github.com/molab-itp/98-MoGallery-Private/tree/main/MoLobby), planned starting point, not copied into this folder.
- ai assistance: Waldo helped organize my existing game idea into this proposal and weekly plan. no gameplay implementation or playtest results are claimed here.
