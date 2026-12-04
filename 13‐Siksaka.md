Siksaka [week 1 playground](https://github.com/siksakas/molab-2026-ima-siksakas/tree/main/Week01.playground/Pages)
## WEEK 1:

repo: [Week01.playground](https://github.com/siksakas/molab-2026-ima-siksakas/tree/main/Week01.playground/Pages)

### Part 1 - study of swift fundamentals

I didn't encounter much issues during this part when I was moving through days 1-7

### Part 2 - text art playground

I ran into many errors while trying to figure out my text art.

`Expression implicitly coerced from 'Character?' to 'Any'`

This first one happened when I was picking a random element from an array to add to a string with .randomElement(). The value it returned was an optional so to fix it I had to unwrap the optional.

## WEEK 2-3

repos: [week 2 playground page](https://github.com/siksakas/molab-2026-ima-siksakas/tree/main/Week01.playground/Pages/HomeworkWeek2.xcplaygroundpage) · [Week3](https://github.com/siksakas/molab-2026-ima-siksakas/tree/main/Week3)

During this time I ended up following the [Develop in Swift](https://developer.apple.com/tutorials/develop-in-swift) tutorials created by Apple. Here they had me practice more of the basics of SwiftUI, and I also completed the Data Modeling chapter, so I learned to work with SwiftData models for persistent data between app launches.

## WEEK 4

repo: [Week4-5](https://github.com/siksakas/molab-2026-ima-siksakas/tree/main/Week4-5)

This week I created a flashcard review app. I used the knowledge I got from Develop in Swift, and also from this [WWDC2020](https://developer.apple.com/videos/play/wwdc2020/10022/?time=175) video. In the section below the video, you can view their example code directly.

I also utilized AVSpeechSynthesizer to read the flashcard content out loud. The problem I had was it had to be set to a specific language, so I used an if statement to switch it to the Thai language, which required this line: AVSpeechSynthesisVoice(language: "th-TH"). I also wanted to make the buttons look a bit more 3D, so I used two stacked RoundedRectangle backgrounds, the second with an offset to look like a shadow.

## WEEK 5

repo: [Week4-5](https://github.com/siksakas/molab-2026-ima-siksakas/tree/main/Week4-5)

I continued working on my Thai flashcard app. I tried to explore saving vocabulary and displaying words across different screens. I practiced using @State and bindings to manage interactive elements, and after completing the Apple Develop in Swift tutorials, I tried making my own data models to represent vocabulary. I also used @AppStorage so the app can remember if the definition or word shows first on any given card. For data models I created one called called SavedWords to store and used modelContext.insert to save words to it using the bookmark button. I also created TestingView which is a quiz where one random button gets assigned to a correct answer.

I want to explore JSON and SwiftData in more detail.

## WEEK 6

repo: [Week6](https://github.com/siksakas/molab-2026-ima-siksakas/tree/main/Week6)

I recreated my app from scratch attempting to have a more organized structure. I separated application data, models, and ui components. I also learned about mvvm architecture which I'd like to learn more about, but I haven't used yet. This time vocabulary is stored in JSON so we no longer hardcode everything into views. I tried using reusable styling components.

## WEEK 7

repo: [Week7](https://github.com/siksakas/molab-2026-ima-siksakas/tree/main/Week7)

For this week I made an app that converts an image into pixel art. I used PhotosPicker to let users select an image from their photo library. The original image is drawn onto a smaller canvas, and the size of the pixels is controlled by a slider.

## WEEK 8

repo: [Week8](https://github.com/siksakas/molab-2026-ima-siksakas/tree/main/Week8)

For this week I was a bit confused since I had been absent the previous class. I previously made something for my website that turned a 3D model into ascii art so for this week I did something similar in swift. For each frame of video, at each point it gets a brightness value and converts that to an ascii character.

## WEEK 9

repo: [Week9 - MakeItSo](https://github.com/siksakas/molab-2026-ima-siksakas/tree/main/Week9%20-%20MakeItSo) · [proposal page](https://github.com/siksakas/molab-2026-ima-siksakas/wiki/Week-9-HW---Proposal)

This week for homework I set up the MakeItSo app. It wasn't too hard, I just followed the instructions that they had in firebase. For my final, I want to build on my ideas from earlier in the semester for making a language learning app. I was inspired by a feature that Duolingo never seemed to flush out, duolingo adventures, where it would be closer to an experience of someone moving to a new country and learning the language throughout their day.

## WEEK 10

repo: [Week10](https://github.com/siksakas/molab-2026-ima-siksakas/tree/main/Week10)
Proposal:

The app will eventually have three main sections:

Players will explore a small world, interact with NPCs, and complete quests that require them to use Thai. For example, the first scenario takes place at a convenience store, where the player learns how to politely ask for items such as water, rice, or coffee. The player will first learn the necessary vocabulary and sentence structures through short lessons, then apply what they have learned when speaking to the cashier.

* Adventure: A top-down game where players explore environments, interact with NPCs, and learn conversational Thai.
* Word Review: A spaced repetition system (SRS) where players review vocabulary encountered during the adventure and gradually learn to recognize written Thai.
* Thai Script: A separate learning section that teaches Thai consonants, vowels, and reading fundamentals.

I will be developing the app using SwiftUI and SpriteKit. SpriteKit will handle the explorable world, player movement, and NPC interactions, while SwiftUI will be used for dialogue interfaces, language lessons, and navigation.

I also plan to experiment with Apple's speech recognition and text-to-speech frameworks to allow players to hear and practice Thai pronunciation. If time permits, I will use SwiftData or maybe Firebase to save lesson progress and vocabulary.



The plan for the next couple weeks is:
Week 10: 
* Basic lesson structures, spriteKit map and movement
* Design menus

Week 11: 
* Implement the first lesson introducing Thai polite particles, ครับ (khrap) and ค่ะ (kha).
* Implement a second lesson teaching players how to request items using ขอ ___ ครับ/ค่ะ.
* Add basic vocabulary such as water, rice, and coffee.
* Create reusable SwiftUI components for lesson activities.
* Connect the lesson system to the game.

Week 12:
* Implement interactive NPC dialogue.
* Connect lessons to NPC conversations and quest progression.
* Add Thai audio playback and experiment with speech recognition.
* Allow players to practice speaking the phrases they have learned.
* Complete the first playable convenience-store scenario.

Week 13
* Implement saving and loading player progress.
* Build a basic vocabulary review system using words learned during gameplay.
* Add a simple introductory Thai Script lesson if time permits.
* Improve the UI and transitions between the game and lessons.

# WEEK 11
This week I started by first building my own SRS flashcard system. I coded the FlashcardView by myself, and then I had Claude help me implement more advanced features of the SRS system. I also created a basic spritekit scene, and had Claude help me with player grid-based movement. I drew my own very basic sprites, and decided to lean into the hand-drawn look for now. The prompts I used are saved in each commit on the branch.

# WEEK 12
This week I started by adding more map assets and restyling the practice tabs so they match the hand-drawn look of the rest of the app. Then I had Claude redraw the game maps from a side-on perspective, like Stardew Valley, instead of top-down, while keeping my main character the same. I adjusted the line thicknesses so the maps matched my sprites, and turned my drawings of the bear and cashier dog into NPC sprites. Next I replaced the old speech bubbles with a proper dialogue box and added six new NPCs.

With Claude's help I built a conversation system where NPCs say lines, show short lesson cards, and ask you to answer out loud using a mic button with Thai speech recognition. I then wrote the lessons into the NPC conversations, connected them to new flashcard sets, and added Thai text-to-speech so you can hear every phrase. I also added a small script that checks that every NPC conversation's expected answers can actually be matched. The prompts I used are saved in the commit messages on the branch.