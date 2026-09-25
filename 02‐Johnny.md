# Week 01 — JohnnyC
I’ve coded before, but Swift is new to me. I’m using A Swift Tour, starting with values, loops, and functions. 

## Fruit Machine
I wanted to make a small game for the text-art assignment. This playground prints a slot machine and plays three rounds with random fruit symbols. A pair gets 3 points and three matching fruits get 10.
The code is split into functions for spinning, checking matches, and drawing the machine. A loop runs the rounds and keeps the total score. The machine is drawn with text, so the button is just part of the picture.

Playground: [link](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/Week01)

## Notes
- Time spent: 5hr
- What I covered: I focused on Simple Values, Control Flow, and basic functions. Haven’t covered closures yet.
- Swift syntax I’m focusing on: `let` and `var`, array types, ranges, and function argument labels.
- Changes I tried: 
- Problems or questions: 

One thing I’d like to try next is letting the player choose when to spin, instead of running all three rounds at once.
AI helped with the starter code and notes. 


# Week 02 — JohnnyC

I’m continuing to learn Swift, focusing on strings, arrays, loops, and functions.

## Fruit Table

For this week’s ASCII assignment, I made a picture of an apple, a banana, and cherries sitting on a table.

Each fruit is saved in a separate text file in the Resources folder. Following the class example, I used a `load` function to read the files. The code splits each picture into lines and uses loops to put the fruits next to each other. The table and its legs are also drawn with text.

Playground: [link](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/Week02)

## Notes

- Time spent: 4 hr
- What I covered: Reading resource files, splitting strings into arrays, and combining text with loops.
- Swift syntax I’m focusing on: `for`, `if`, `.count`, `.split(separator:)`, and `String(repeating:count:)`.
- Changes I tried: Displaying the fruits separately, then arranging them together on a table. I also used some sample ascii paint as reference [reference drawing](https://ascii.co.uk/art/banana).

One thing I’d like to try next is letting the user choose which fruits appear on the table.

# Week 03 — JohnnyC
This week I started working with SwiftUI, focusing on views, state, and drawing with Canvas.

## Stained Glass

I wanted to make a random pattern inspired by church stained-glass windows. The app draws colorful triangles inside a pointed arch, with dark outlines separating the pieces.
I used the class’s Canvas example as a reference. Each grid cell is divided into two triangles in a random direction, and the colors are chosen from an array of six colors.
The New Window button generates another pattern. There are two tabs: Window displays the artwork, and About explains the idea and shows the palette. The current pattern stays the same when switching tabs.
