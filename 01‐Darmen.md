# Week 1

https://docs.swift.org/swift-book/documentation/the-swift-programming-language/stringsandcharacters/ - on this website did everything till Strings and Characters. No issues since I have background in Javascript and Python. (around 2h)

playground with emojis and different forms like triangle, rhombus, and a box - https://github.com/darveloff/mobile-app-class/blob/main/MyPlayground.playground/Contents.swift (around 1h)

encountered issues. emojis are two characters wide, spaces are one - my shapes came out leaning, so every indent had to be " " instead of " ".

# Week 2

https://docs.swift.org/swift-book/documentation/the-swift-programming-language/functions - on this website did everything till "Functions". It is a bit different from Python, but kind of similar still. (around 2h)

ascii art using an eagle and the sun https://github.com/darveloff/mobile-app-class/blob/main/week02/MyPlayground.playground/Contents.swift (around 1h)

# Week 3
https://docs.swift.org/latest/documentation/the-swift-programming-language/methods - on this website revised everything until 'Methods'. I didn't encounter any issues. (around 2h)

random pattern using / and \ slashes. https://github.com/darveloff/mobile-app-class/tree/main/week03/week3app (around 2h)

# Week 4
https://docs.swift.org/latest/documentation/the-swift-programming-language/optionalchaining - on this website revised everything until 'optional chaining'. I didn't encounter any issues. (around 2h)

current time and 10 sec timer as my homework assignment to work on my own SwiftUI App

# Week 5

**practice05**

"The Swift Programming Language"

Chapters: Error Handling -> Extensions

| Day | Topic | Hours | Issues / errors |
|-----|-------|-------|-----------------|
| 1 | Error Handling | 1 | none |
| 2 | Concurrency | 2 | hard to understand async / await at first |
| 3 | Macros | 1 | none |
| 4 | Type Casting | 1 | none |
| 5 | Nested Types | 1 | none |
| 6 | Extensions | 1 | none |

Total hours: 7

Reflection: Most topics were easy to follow and I tried small examples for each one. Concurrency was the hardest part, because the code does not always run in the order it is written. After trying a few `async` / `await` examples it made more sense. Extensions were the most useful for me, because I can add new features to types that already exist.

**homework05 (09/10/2026)**

week 5 app -- a SwiftUI app with 4 pages (tabs)

- **Clock** – shows the current time and updates every second using a `Timer`.
- **Timer** – a 10 second countdown with Start, Stop and Reset buttons.
- **Fonts** – shows different fonts: a built-in iOS font (Telugu MN), the system font, and a font I downloaded from Google Fonts (Pacifico). I loaded the font in code, so I did not need to change the Info.plist.
- **Score** – you log in with your name and change a score with + and − buttons. The page shows your best score and an emoji that changes with the score. I used `@AppStorage`, so the name and score are saved after the app is closed.

- The most challenging part was getting the custom font to work, because you have to use the font's exact PostScript name.
- Next I want to add more pages and try connecting them, for example using the score from one page in another page.