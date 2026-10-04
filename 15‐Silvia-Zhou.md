## Silvia Week05 HW Documentation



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