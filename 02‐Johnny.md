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

Project: [link](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/Week03)

## Notes

- What I covered: Drawing with `Canvas` and `Path`, keeping an array in `@State`, and separating the app into tab views.
- Swift syntax I’m focusing on: `@State`, `ForEach`, `struct`, and `Int.random(in:)`.
- Changes I tried: Dividing a grid into triangles, changing their colors and directions, and clipping the drawing to a pointed arch.
- Problems or questions: The simulator was slow when pressing buttons and switching tabs. I started trying my phone as another way to run the app.

UI source: The visual idea comes from church stained-glass windows. The window is drawn in code rather than loaded from a photo. The drawing reference was the class’s [03-Canvas-Explore](https://github.com/molab-itp/03-Canvas-Explore) example.

# Week 04 — JohnnyC

This week I started a new project and focused on sharing data between SwiftUI views.

## World Clock

I made a simple world clock with two tabs. Clocks shows the time and date in the selected cities. Cities lets me add or remove a city by tapping its name. There is also a switch for 12-hour or 24-hour time.

Both pages use the same ClockStore object. It keeps the selected city IDs, so changing the selection on one page updates the other page. Each City has a time-zone identifier, and the app formats the same Date for each time zone. TimelineView refreshes the clocks every second.

Project: [link](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/Week04)

## Notes

- What I covered: Sharing a model between views, displaying lists, and formatting dates for different time zones.
- Swift syntax I’m focusing on: `@Observable`, `@State`, `@Bindable`, and `Identifiable`.
- Changes I tried: Adding city selection and a time-format toggle while keeping the interface simple.
- Problems or questions: This version keeps selections in memory. I wanted the app to remember them after closing it.

Sources: [Week04 data-modeling examples](https://github.com/molab-itp/content-2026-ima/blob/main/weeks/04_swiftui.md) and [Apple: Managing model data in your app](https://developer.apple.com/documentation/swiftui/managing-model-data-in-your-app).

# Week 05 — JohnnyC

This week I continued the world clock and worked on saving small pieces of data.

## World Clock — Saved Settings

I added @AppStorage so the app remembers the time format and selected cities after it closes. The time-format setting is a Boolean. For the city list, I join the time-zone IDs into a single string separated by commas. When the app opens, it splits that string back into an array.

The city selection is saved when the array changes. An empty selection is saved too, so removing every city does not bring back the default cities on the next launch.

Project: [link](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/Week05)

## Notes

- What I covered: The difference between temporary view state and saved settings.
- Swift syntax I’m focusing on: `@AppStorage`, `.onAppear`, `.onChange`, `.joined(separator:)`, and `.components(separatedBy:)`.
- Changes I tried: Saving the time format first, then adding storage for the city selection.
- Problems or questions: The city list is an array, so this version converts it into text for storage. I wanted to learn how to save more structured data.

Source: The class’s [05-AppStorageDemo](https://github.com/molab-itp/05-AppStorageDemo) was the reference for saving settings. The clocks still use TimelineView to refresh.

# Week 06 — JohnnyC

This week I worked on saving JSON files and added an alarm to the world clock.

## World Clock — Alarm

The Alarm tab lets me choose a future date and time in my phone’s time zone. It then shows that same moment in every selected city, including the date. This helps show when an alarm falls on a different day in another time zone.

The selected cities are now stored in cities.json. An Alarm struct stores the alarm date and whether it is on, and the app saves it in alarm.json using Codable. The 12-hour or 24-hour preference still uses @AppStorage.

A timer checks the alarm every second while the app is active. When the time is reached, the app plays a sound and shows a Stop alarm button. This is a one-time alarm that requires the app to stay open; it does not send a background notification. If the alarm time passes while the app is inactive, the app marks it as missed when it becomes active again.

Project: [link](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/Week06)

## Notes

- What I covered: Reading and writing JSON, selecting a date, checking time, and playing an audio file.
- Swift syntax I’m focusing on: `Codable`, `JSONEncoder`, `JSONDecoder`, `do` / `try` / `catch`, and optional values.
- Changes I tried: Moving the city list from a stored string to a JSON file and displaying one alarm across several time zones.
- Problems or questions: The alarm should not trigger repeatedly on every timer tick. The code turns it off before starting the sound. It also rejects a time that has already passed.

Sources: [06-ImageEditDemoJSON](https://github.com/molab-itp/06-ImageEditDemoJSON) for saving files, [05-TimerDemo](https://github.com/molab-itp/05-TimerDemo) for checking time, and [04-Audio-State-Demo](https://github.com/molab-itp/04-Audio-State-Demo) for audio playback.

# Week 07 — JohnnyC

This week I started a photo project and explored moving pixels around an image.

## Pixel Shuffle

I wanted to make an app that scrambles a photo and can restore an image scrambled by the same app. It imports images from Photos or Files and has Shuffle, Restore, Export PNG, and Save to Photos buttons.

Shuffle moves pixels horizontally within each row, then vertically within each column. The shift amounts are calculated from the row and column coordinates. The remainder operator `%` wraps positions at the image edges. This process repeats three times. Restore reverses the column shifts first, then the row shifts, also three times.

The rule is fixed, so restoring an exported image does not require keeping the original photo. Shuffling twice requires restoring twice. The image must be saved as an unchanged PNG: JPEG conversion, cropping, or resizing can prevent correct restoration.

Project: [link](https://github.com/JohnnyChen535/molar-2026-IMA-JohnnyC/tree/main/Week07)

## Notes

- What I covered: Photo selection, image data, pixel arrays, PNG export, and permission to add photos to the library.
- Swift syntax I’m focusing on: `guard let`, `Task`, `try await`, nested loops, and `%`.
- Changes I tried: Adding file import and direct saving to Photos, and moving image processing away from the interface thread.
- Problems or questions: The photo picker did not open reliably inside the menu, so the menu button now opens a picker attached to the main view. Saving to Photos also needs permission and a message when access is denied.
- Testing: Simulator checks covered saving, reopening, importing the shuffled PNG, and restoring it. Pixel comparisons matched the normalized imported image. Both allowing and denying photo-saving permission were checked.

Source: The class’s [07-Instafilter](https://github.com/molab-itp/07-Instafilter) example was the reference for photo selection, loading, previews, and sharing. Pixel access and direct photo saving required supplementary study of [CGContext](https://developer.apple.com/documentation/coregraphics/cgcontext), [Image I/O](https://developer.apple.com/documentation/imageio), and [PHAssetCreationRequest](https://developer.apple.com/documentation/photos/phassetcreationrequest).

Related algorithm reference: [Arnold’s Cat Map example](https://github.com/zhanxw/cat/blob/master/cat.py) also uses coordinate formulas and modulo to rearrange pixels. It is a comparison for understanding the idea; this app uses custom row and column shift formulas rather than the standard cat map.


# Final Project Proposal

## Museum Passport

I want to make an iPhone app for discovering museums and collecting achievements through museum visits. The idea is to create a digital passport that records the museums, exhibition areas, and artworks a person has visited.

The app would show the museums included in its collection on a city map. Each museum would be marked as not visited, visited, or completed. Users could tap a museum to see its information and their progress.

After arriving, users would start a visit and open the museum’s floor map. The map would show exhibition areas and distinguish visited areas from those still unexplored. Tapping an area would open its introduction and featured artworks.

I would like to use NFC for check-ins. Users would hold their iPhone near a checkpoint to collect a stamp for that area. Location would help identify a nearby museum, while NFC would confirm visits to specific exhibition areas. A manual check-in could be available where NFC is unavailable, with those visits marked as self-recorded.

## Collection and Achievements

Users would collect several types of achievements:

- Museum Visit: Check in at a museum.
- Exhibition Stamp: Visit a specific exhibition area.
- Museum Explorer: Complete all required permanent exhibition areas.
- City Explorer: Visit every museum in a defined city collection.
- Artwork Discovery: Visit a featured painting or artwork.
- Limited Exhibition: Visit a temporary exhibition during its run.

Progress could continue across multiple visits. Temporary exhibitions would have separate achievements, so an exhibition closing would not remove an achievement the user had already earned.

Artwork cards would include the title, artist, date, a short introduction, and a detail to look for in person. I want collecting a card to encourage users to spend time looking at the artwork.

## Visit History and Rankings

The app would record the date and duration of each visit, along with newly collected stamps. Users would start and end a visit themselves. If they forgot to end it, the app would ask them to confirm the ending time.

Possible rankings include museums visited, exhibition areas completed, unique artworks collected, and progress in a city challenge. Visit duration would mainly be a personal record. Public rankings would be optional and distinguish verified check-ins from self-recorded visits.

## First Version

For the final project, I plan to start with:

- One city map containing three museums.
- One museum with an interactive floor map.
- Five exhibition checkpoints.
- Three collectible artworks.
- NFC check-ins and locally saved progress.
- Basic achievements and visit history.

For the classroom demonstration, I could place NFC tags on cards representing exhibition areas. Scanning each card would update the museum map and collection.

Additional cities, online rankings, and updates for temporary exhibitions would be future extensions.

## Notes

- Main interaction: Find a museum, start a visit, explore exhibition areas, and collect stamps.
- iPhone features: Location services, maps, and NFC.
- New topics to study: Reading NFC tags and connecting checkpoints to exhibition information.
- Design questions: How can achievements encourage exploration without making museum visits feel rushed?
- Practical challenges: Indoor location accuracy, museum floor maps, changing exhibitions, and permission to install NFC checkpoints.
- Data questions: Which museums provide usable artwork information and current exhibition details?

## References

- [Apple — Building an NFC Tag-Reader App](https://developer.apple.com/documentation/corenfc/building-an-nfc-tag-reader-app)
- [Apple — MapKit for SwiftUI](https://developer.apple.com/documentation/mapkit/mapkit-for-swiftui)
- [Apple — Location Accuracy](https://developer.apple.com/documentation/corelocation/cllocation/horizontalaccuracy)
- [The Metropolitan Museum of Art Collection API](https://metmuseum.github.io/)
```
