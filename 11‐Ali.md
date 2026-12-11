
# Week-1
## Title : ASCII Art
### Introduction : 
Homework 1 for week 1 wasn't difficult at all. Since I arrived late, I was a bit uncoordinated but managed to catch up with class no.1
For this homework, we were tasked with using variables, functions, and loops - basic Swift onboarding, and generating ASCII art inside of the console.
### Progress :
 Completed
### Problems :
 Basic syntax errors since I am new to Swift language
### Plans : 
Look into Swift vs React Native
### Questions : 
None so far, professor helped with the questions after class. What I was curious about was the Xcode environment, and how it works with preview and project creation template.
### Learning Sources: 
Stanford's iOS dev course.

# Week-2
## Title : 
ASCII Art2
### Introduction :
Inspired by Ascii-play demo provided by professor, I decided to merge my homework 1 with this homework. The varied checker box and hollow rectangle frames the ASCII image of my favourite soccer player - Cristiano Ronaldo (best player of all time).
### Progress :
Done
### Problems : 
None
### Plans : 
None
### Questions : 
None
### Learning Sources:
Class notes and Stanford's iOS dev course.

# Week-3
## Title : MultiView app
### Introduction :
Assignment asks us to create a multi-view app that has image composed of different images. I mistook the directions and ended up creating an assignment that had multiple images stack onto a screen, and different screens being re-routed
I did however add counter and professor allowed it! By now my fascination with soccer may seem unnecessary, but what can I do - I live this sport!
### Progress :
Done
### Problems : 
None
### Plans : 
None
### Questions : 
None
### Learning Sources:
Standford iOS development course - much better than 100 days of Swift!

# Week-4
## Title : Audio Playback
### Introduction :
We were tasked with creating an app that incorporates Audio-playback. Part of me wanted to through in funny sounds, but then realized it wasn't so worth it. Therefore, playing it safe, I ended up adding the typical animal sounds. I started with cat's meow because I have a gut feeling that Professor is a cat person!
### Progress :
Completed
### Problems : 
Dog and Frog sounds won't work.
### Plans : 
Discuss it with the professor in class.
### Questions : 
How to make the sound work for the frog and the dog, despite the file working on my laptop
### Fix:
Professor responded by email with an explanation. Turns out the audio files were note the right format!
Made the fix! 

# Week-5
## Title : Magic 8 ball
### Introduction :
I have a bad habit of overthinking. Since we had a bit of a freedom with this homework, I decided to go with a magic 8 ball app which incorporated device sensors and buttons both to mimic a magic 8 ball toy.
It stores the previous choice and upon frequent shake gives the same answer (i.e persistence), and shaking the ball demonstrates the integration of device sensors. I imported UI kit and made sure that motion detection code was written inside of an helper file. 
### Progress :
Done
### Problems : 
None
### Plans : 
Increase the list of outputs the ball can show.
### Questions : 
NA
### Learning Sources:
London App Brewery's github repo.

# Week-6
## Title : Saving data on the phone - persistence storage
### Introduction :
For this assignment we were tasked with storing information locally on the phone, triggered by the app. I decided to go forward with the typical photo-editing example.
I set the top, bottom, left, and right as float variables, and adjusted their values using their respective sliders. The corresponding values reduce loaded image size in all 4 directions, and then saves it.
### Progress :
Done
### Problems : 
None
### Plans : 
None
### Questions : 
None
### Learning Sources:
None

# Week-7
## Title : Image Manipulation
### Introduction :
For this assignment we were tasked with manipulating the pictures loaded into the app. The examples shows in class were quite interesting!
For me, I wanted to start simple and apply filters. So I picked up my previous work (homework 6), and then incorporated the CoreImage library to add filter capability. As a whole the app is now a complete photo-editing package with minor features missing.
### Progress :
Done
### Problems : 
None
### Plans : 
None
### Questions : 
None
### Learning Sources:
Apple Documentations

# Week-8
## Title : Video Manipulation
### Introduction :
I am someone who hasn't done a lot of video editing. When professor discussed it, I expected color grading, and professor video manipulation. FaceMeshUI and FilterTheWorld were both helpful examples shared in class.
Because it is a learning experience, I decided to carry on with the CoreImage library that I imported for homework 7 to fit into this assignment. However, after cross checking with the documentations on Apple and a quick ChatGPT, I realized I was missing the AVKIT player as well.
AVFoundation from within AVKit applies the filters to each frame. This is how the filters are embedded into each frame, and the code utilized this technique. Towards the end, the user can preview, and save the video into the phone - locally!
### Progress : 
Done
### Problems : 
A lot! Ran into a lot of deprecated libraries. The current ones worked out well!
### Plans : 
None
### Questions : 
None
### Learning Sources:
Apple Documentation and ChatGPT

# Week-9
## Title : Drafting my final project and Customizing MOlobby app
### Introduction :
**Part1:**
For my final project, I wanted to do something relevant. Something that incorporates the recent trends in the tech world, but has a different flavor to it. Since I have been struggling to keep up with cramped spaces in New York, be it my class room or dorm, I have a gut feeling that somewhere therein, furniture can be sorted in a manner which relieves more space to the room.
Therefore, I have decided to settle in with my app called "NotIkea" (I am terrible with names!)
The following digram illustrates the timeline:

<img width="434" height="598" alt="Screenshot 2026-11-11 at 11 37 02 PM" src="https://github.com/user-attachments/assets/44e16d76-27cd-4b48-b383-b8d6af95a364" />


While the idea maybe not 100% confirmed, in theory a mix or AR and AI will help the person test furniture in their augmented reality before buying or selling it!

**Part2:**
MoLobby is an amazing template for us students to experiment with Swift code and dependencies. For starters, I forked Professor Thompson's repo right into my GitHub. From there I cloned it on my laptop. Wrote my changes, and then after committing, I pushed it into another branch upstream called 'Ali Noor'.
The simple philosophy behind this was to keep other aware of your state of 'availability'. If lets say you have to be gaming, then other can know and maybe ping you to join an online gameplay. Hence, I decided to implement this!
### Progress :
Working on it
### Problems : 
Data collection for machine learning model
### Plans : 
1. start with .obj files of the furniture
2. sort AR out
3. work on an LLM that runs on the phone
4. set up the database and backend
5. work with reinforcement learning
### Questions : 
none
### Learning Sources:
none

# Week-11
# NotIkea

**A marketplace for refurbished furniture, with AR and AI to help you place it.**

## Project Update

### Progress
- Trained Machine Learning Model ☑️
- Made couple of .obj models of furniture pieces ☑️
- Developed business plan ☑️

### Problems
- ** Time Management

### Plans
- Finish the A.R scanning feature into the app.
- Finish the server!

### Questions
None!

# Week12
# NotIkea

**A marketplace for refurbished furniture, with AR and AI to help you place it.**

## Project Update

### Progress
- Drop image classifier and instead settled for the LLM ☑️
- Finished scanning functionality for A.R ☑️
- Backend Server Complete ☑️
- Tunneling added via CloudFlare to make up for non-static ip ☑️

### Detail
NotIKEA is almost there! 
The following screenshots show different stages into the app:

<img width="300" height="600" alt="IMG_6913" src="https://github.com/user-attachments/assets/bd7bb517-454e-4bde-a364-14f3297871fc" />

<img width="300" height="600" alt="IMG_6914" src="https://github.com/user-attachments/assets/4c88ab27-f5f5-4695-8f9c-a6179792653d" />

<img width="300" height="600" alt="IMG_6915" src="https://github.com/user-attachments/assets/d0fd9d25-587c-43e8-89f2-6d82bd37b03d" />

<img width="300" height="600" alt="IMG_6916" src="https://github.com/user-attachments/assets/c2193fee-415c-4d1f-ab70-7b4fc0d677fb" />

<img width="300" height="600" alt="IMG_6917" src="https://github.com/user-attachments/assets/83db7f98-a10c-4fbe-9155-4edb37697a73" />

<img width="300" height="600" alt="IMG_6918" src="https://github.com/user-attachments/assets/0b0f7405-845e-4052-aaa8-89aae6a4ec9a" />

<img width="300" height="600" alt="IMG_6919" src="https://github.com/user-attachments/assets/18ecaa07-37e9-461c-b8e0-fa4095fe876f" />


### Problems
- ** As of now, the only thing that doesn't work is scanning the furniture. I tried scanning my classmate Ryan into the app but it didn't work. Most importantly, the app froze! It is a problem to fix. Will do so!

### Plans
- Fix the A.R scanning bug which causes the app to crash.

# Week13
# NotIKEA

Kindly find the documentation and details in the following slides : 
https://canva.link/26ckdr9xhwxb9z9

### Progress:

As of now the app works as intended, including the backend server which performs CRUD operations as intended. I am happy with the progress and how far I have managed to come. The idea is purpose driven and was inspired by struggling individuals we see around us. This app is not a direct solution to most of the problems out there, but an attempt to somewhat make a difference!

### Problems:

There were many issues at the start, but the only known issue left is the stability and reliability of the LIDAR scan. It has been improved significantly, and doesn't crash anymore, however in a rare occurrence tends to go haywire!

### Questions:
NA
### Plan:
Improve reliability and take it to the app store!